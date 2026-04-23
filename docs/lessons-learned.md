# Lessons Learned

## What worked well

### Building both variants
Deploying the same site on EC2 and on S3+CloudFront made the difference
visceral. The EC2 version is a whole Linux server for 4 files; the S3 version
is just object storage + CDN. For static content, the choice is obvious.

### Origin Access Control (OAC)
Keeping the S3 bucket fully private and letting only CloudFront read it (via
OAC) is the modern best practice. No public bucket, no accidental data
exposure.

### PriceClass_100 for a European audience
Since this is a Switzerland-based portfolio, limiting CloudFront to NA+EU edge
locations saves money without hurting performance for the actual audience.

### `aws s3 sync` for deploys
`sync` only uploads changed files, making redeploys fast. Combined with cache
invalidation, updating the site is two commands.

---

## What didn't work the first time

### S3 static hosting is HTTP-only
My first instinct was to use S3's built-in static website hosting. It works,
but only over HTTP, and it requires making the bucket public.

**Fix:** Put CloudFront in front. Now it's HTTPS, and the bucket stays private.

### AccessDenied from CloudFront
After setting up CloudFront + OAC, every request returned AccessDenied. The
bucket policy didn't grant the distribution permission.

**Fix:** Added a bucket policy allowing `cloudfront.amazonaws.com` with an
`AWS:SourceArn` condition matching the distribution.

### Updated a file, old version kept showing
Uploaded a new `index.html`, but the browser kept showing the old one.
CloudFront had cached it.

**Fix:** `aws cloudfront create-invalidation --paths "/*"`.

### Bucket name already taken
S3 bucket names are **globally unique** across all AWS accounts. `kittens`
was obviously taken.

**Fix:** Used a unique name like `my-unique-kittens-2026`.

### Couldn't delete the stack
CloudFormation refused to delete the bucket because it wasn't empty.

**Fix:** `aws s3 rm s3://bucket --recursive` first, then delete the stack.

---

## What I'd do differently

### Custom domain + ACM certificate
Right now the site is at `https://xxxx.cloudfront.net`. For a real site:
- Register a domain (Route 53 or external)
- Request a free ACM certificate
- Add the domain as a CloudFront alternate domain name (CNAME)
- Point Route 53 at the distribution

### Versioned asset filenames
Instead of invalidating the cache on every deploy, name assets with a hash:
`app.a1b2c3.js`. When the content changes, the filename changes, so the URL
changes, so CloudFront fetches the new one — no invalidation needed.

### CI/CD for deploys
A GitHub Actions workflow could `aws s3 sync` + invalidate on every push to
main. Right now it's manual.

### Security headers
Add a CloudFront response headers policy for `Strict-Transport-Security`,
`X-Content-Type-Options`, `Content-Security-Policy`, etc.

### Logging
Enable CloudFront access logs to an S3 bucket for traffic analysis.

---

## Surprises

### CloudFront deployment is slow
10-20 minutes to propagate to all edge locations. The first deploy feels like
forever. Subsequent config changes are also slow to propagate.

### S3 is eventually consistent for overwrites (historically)
S3 now has strong read-after-write consistency, but caching at CloudFront adds
its own delay. "I uploaded it but don't see it" is almost always CloudFront
caching, not S3.

### The cost difference is dramatic
EC2: ~$10/month minimum (running 24/7). S3+CloudFront: cents for a low-traffic
site. For static content, serverless is 20× cheaper.

### Edge caching makes geography invisible
A user in Tokyo and a user in Zurich both get fast responses, even though the
bucket is in one region. The CDN does the heavy lifting.

---

## Skills practiced

- [x] S3 bucket creation and configuration
- [x] S3 static website hosting
- [x] CloudFront distribution setup
- [x] Origin Access Control (OAC)
- [x] Bucket policies with conditions
- [x] EC2 + Apache via CloudFormation
- [x] UserData bootstrap scripts
- [x] CloudFront cache invalidation
- [x] PriceClass cost optimization
- [x] aws s3 sync deployments
- [x] CloudFormation outputs
- [x] Comparing architectures by cost/performance
