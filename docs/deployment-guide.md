# Deployment Guide

## Variant A: EC2 + Apache

### Deploy
```bash
aws cloudformation create-stack \
  --stack-name kittens-ec2 \
  --template-body file://cloudformation/ec2-apache-stack.yaml \
  --parameters ParameterKey=keyPair,ParameterValue=YOUR_KEYPAIR \
  --region eu-central-1
```

### Get the URL
```bash
aws cloudformation describe-stacks --stack-name kittens-ec2 \
  --query "Stacks[0].Outputs"
```

The EC2 instance pulls the website files from this GitHub repo at boot (via
the UserData script).

### Clean up
```bash
aws cloudformation delete-stack --stack-name kittens-ec2
```

---

## Variant B: S3 + CloudFront

### Step 1: Create the stack
```bash
aws cloudformation create-stack \
  --stack-name kittens-s3 \
  --template-body file://cloudformation/s3-cloudfront-stack.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-unique-kittens-2026
```

> The bucket name must be **globally unique** across all AWS accounts.

### Step 2: Wait for CloudFront

CloudFront distributions take **10-20 minutes** to deploy to all edge
locations. Check status:

```bash
aws cloudformation describe-stacks --stack-name kittens-s3 \
  --query "Stacks[0].StackStatus"
```

### Step 3: Upload the website
```bash
aws s3 sync static-web/ s3://my-unique-kittens-2026/
```

### Step 4: Get the CloudFront URL
```bash
aws cloudformation describe-stacks --stack-name kittens-s3 \
  --query "Stacks[0].Outputs[?OutputKey=='CloudFrontURL'].OutputValue" \
  --output text
```

Open the `https://...cloudfront.net` URL. Note it's **HTTPS** automatically.

### Updating content later
```bash
# Upload changes
aws s3 sync static-web/ s3://my-unique-kittens-2026/

# Get the distribution ID
DIST_ID=$(aws cloudformation describe-stacks --stack-name kittens-s3 \
  --query "Stacks[0].Outputs[?OutputKey=='CloudFrontDistributionId'].OutputValue" \
  --output text)

# Invalidate the cache
aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/*"
```

### Clean up
```bash
# Empty the bucket first (CloudFormation can't delete a non-empty bucket)
aws s3 rm s3://my-unique-kittens-2026/ --recursive

# Delete the stack
aws cloudformation delete-stack --stack-name kittens-s3
```

---

## Troubleshooting

### Variant A: site not loading
- Wait ~1 min after CREATE_COMPLETE for UserData to finish
- SSH in: `sudo cat /var/log/cloud-init-output.log`
- Check Apache: `sudo systemctl status httpd`

### Variant B: AccessDenied from CloudFront
- The bucket policy must reference the correct distribution ARN
- Check that the OAC is attached to the origin
- Verify files were actually uploaded: `aws s3 ls s3://bucket-name/`

### Variant B: old content still showing
- CloudFront cached it — create an invalidation (see above)
- Or wait for the TTL to expire (default 24h)

### Variant B: CloudFront URL returns 403 for everything
- DefaultRootObject might not be set → add `index.html`
- Files might not be uploaded yet → `aws s3 sync`
