# EC2 + Apache vs S3 + CloudFront

A side-by-side comparison of two ways to host the same static website.

## Architecture diagrams

### EC2 + Apache (Variant A)
```mermaid
graph TB
    U[Users worldwide] -->|HTTP| EC2[EC2 Instance<br/>single region<br/>Apache web server]
    EC2 --> DISK[(EBS volume<br/>website files)]

    classDef aws fill:#FF9900,stroke:#fff,color:#000
    class EC2,DISK aws
```

### S3 + CloudFront (Variant B)
```mermaid
graph TB
    U1[User in Europe] -->|HTTPS| E1[CloudFront Edge<br/>Frankfurt]
    U2[User in US] -->|HTTPS| E2[CloudFront Edge<br/>Virginia]
    U3[User in Asia] -->|HTTPS| E3[CloudFront Edge<br/>Singapore]
    E1 -->|cache miss| S3[(S3 Bucket<br/>private, single region)]
    E2 -->|cache miss| S3
    E3 -->|cache miss| S3

    classDef aws fill:#FF9900,stroke:#fff,color:#000
    class E1,E2,E3,S3 aws
```

## Detailed comparison

| Dimension | EC2 + Apache | S3 + CloudFront |
|-----------|-------------|-----------------|
| **Servers to manage** | 1 (patch, monitor, secure) | 0 |
| **HTTPS** | Manual (certbot/ACM + config) | Built-in, free |
| **Global performance** | Slow for distant users | Fast everywhere (edge cache) |
| **Scaling** | Manual / Auto Scaling Group | Automatic, unlimited |
| **Availability** | Single instance = SPOF | 99.99% SLA |
| **Cost (small site)** | ~$10/month | ~$0.50/month |
| **Cost (traffic spike)** | Instance may fall over | Scales seamlessly |
| **Deploy speed** | Boot instance (~3 min) | Upload to S3 (seconds) |
| **OS vulnerabilities** | Your responsibility | None (no OS) |
| **Dynamic content** | ✅ Can run PHP/Python | ❌ Static only |

## When to use which?

### Use EC2 + Apache when:
- You need **server-side processing** (PHP, Python, Node backend)
- You're migrating an existing server-based app ("lift and shift")
- You need full control over the web server configuration

### Use S3 + CloudFront when:
- Content is **static** (HTML, CSS, JS, images)
- You want **global low latency**
- You want **minimal cost and zero maintenance**
- It's a SPA (React/Vue/Angular build output)
- It's a documentation site, landing page, or marketing site

## The hybrid pattern (most common in production)

Real apps often combine both:

```mermaid
graph TB
    U[User] --> CF[CloudFront]
    CF -->|/static/*| S3[(S3<br/>static assets)]
    CF -->|/api/*| ALB[Load Balancer]
    ALB --> EC2[EC2 / containers<br/>dynamic backend]

    classDef aws fill:#FF9900,stroke:#fff,color:#000
    class CF,S3,ALB,EC2 aws
```

- Static assets (JS, CSS, images) → S3 + CloudFront (fast, cheap)
- Dynamic API calls → ALB → backend compute
- One CloudFront distribution routes both based on path

This gives you the best of both worlds: cheap fast static content AND dynamic
backend capability.

## What I learned from building both

Seeing the same website on both architectures made the trade-offs concrete:

- The EC2 version felt "heavy" — a whole Linux box to serve 4 files
- The S3 version felt "right" — files in object storage, CDN does the rest
- For **anything static**, S3 + CloudFront is the obvious choice
- EC2 only earns its place when you need a **running process** (a backend)
