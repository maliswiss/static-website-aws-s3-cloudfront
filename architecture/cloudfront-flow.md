# How CloudFront CDN Caching Works

## The edge cache concept

CloudFront has ~450 **edge locations** worldwide. When a user requests your
site, they hit the nearest edge — not your S3 bucket in (say) Frankfurt.

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Tokyo)
    participant E as Edge (Tokyo)
    participant S3 as S3 Bucket (Frankfurt)

    U->>E: GET /index.html
    alt Cache HIT (someone already requested it)
        E->>U: Cached file (fast, ~10ms)
    else Cache MISS (first request)
        E->>S3: Fetch /index.html
        S3->>E: File + cache headers
        E->>E: Store in edge cache
        E->>U: File (slower this once, ~150ms)
    end

    Note over E: Next Tokyo user gets the cached copy instantly
```

The first user in each region pays the "cache miss" latency. Everyone after
gets the fast cached version.

## Origin Access Control (OAC)

The S3 bucket is **private** — nobody can read it directly. Only CloudFront,
authenticated via OAC, can fetch objects.

```mermaid
graph LR
    HACKER[Random person] -->|"GET bucket directly"| S3
    S3 -->|"403 Access Denied"| HACKER

    CF[CloudFront + OAC] -->|"signed request"| S3
    S3 -->|"200 OK"| CF

    classDef bad fill:#f8d7da,stroke:#c00
    classDef good fill:#d4edda,stroke:#363
    class HACKER bad
    class CF good
```

The bucket policy enforces this:
```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT:distribution/DIST_ID"
    }
  }
}
```

Translation: "Allow `s3:GetObject`, but only if the request comes from *this
specific* CloudFront distribution."

## Cache invalidation

CloudFront caches objects based on their TTL (time to live). If you update a
file in S3, the edge caches keep serving the OLD version until the TTL expires.

To force an immediate update:

```bash
aws cloudfront create-invalidation \
  --distribution-id E1ABCDEFGHIJKL \
  --paths "/*"
```

This tells all edge locations to drop their cache and re-fetch from S3.

### Invalidation cost
- First 1,000 paths/month: free
- After that: $0.005 per path

Tip: invalidate `/*` (everything) sparingly. For frequent deploys, use
**versioned filenames** (`app.v2.js`) instead — then you never need to
invalidate because the URL itself changes.

## PriceClass — controlling cost

CloudFront edge locations cost different amounts in different regions.
`PriceClass` lets you limit which edges are used:

| PriceClass | Edges used | Cost | Use when |
|------------|-----------|------|----------|
| `PriceClass_All` | All worldwide | Highest | Global audience, latency-critical |
| `PriceClass_200` | NA, EU, Asia, ME, Africa | Medium | Mostly global, skip South America/Oceania |
| `PriceClass_100` | NA + EU only | Lowest | Audience mostly in US/Europe |

This project uses `PriceClass_100` — appropriate for a Switzerland-based
portfolio where most viewers are in Europe.

## Cache behaviors and policies

CloudFront uses **cache policies** to decide what to cache and for how long.
This project uses the AWS-managed `CachingOptimized` policy:

- Caches based on the URL path
- Respects S3's cache-control headers
- Compresses with gzip/brotli automatically

For dynamic content you'd use `CachingDisabled` or a custom policy that varies
the cache by query string, cookies, or headers.
