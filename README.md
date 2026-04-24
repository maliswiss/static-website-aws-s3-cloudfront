# 🐱 Static Website — AWS S3 + CloudFront (and EC2 variant)

> **A static website deployed two ways on AWS: (1) the simple way on an EC2 + Apache instance, and (2) the production way on S3 + CloudFront with HTTPS and global CDN — both via CloudFormation.**

[![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![CloudFront](https://img.shields.io/badge/CloudFront-CDN-8C4FFF?style=flat-square&logo=amazoncloudfront&logoColor=white)](https://aws.amazon.com/cloudfront/)
[![EC2](https://img.shields.io/badge/AWS_EC2-Apache-FF9900?style=flat-square&logo=amazonec2&logoColor=white)](https://aws.amazon.com/ec2/)
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-FF4F8B?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📖 Engineering Notes — MALI GIBB Informatik HF

This project deploys the **same static website two different ways** to
illustrate the trade-offs:

1. **EC2 + Apache** — the "lift and shift" approach. A virtual server running a
   web server. Simple to understand, but you pay for a running instance 24/7
   and you manage the OS.

2. **S3 + CloudFront** — the cloud-native approach. No servers. Files live in
   S3, served globally through CloudFront's CDN with free HTTPS. Cheaper,
   faster, and zero server maintenance.

Building both made the advantages of serverless static hosting obvious.

### 🎯 Project Goals

- Deploy a static website (HTML + images) on AWS
- **Variant A:** EC2 instance running Apache, provisioned by CloudFormation
- **Variant B:** S3 bucket + CloudFront distribution with HTTPS
- Keep the S3 bucket **private** — only CloudFront can read it (Origin Access Control)
- Compare cost, performance, and operational overhead

### 🛠️ What I Built

| Variant | Components | Best for |
|---------|-----------|----------|
| **A: EC2 + Apache** | EC2 instance, Security Group, Apache, UserData | Learning, dynamic content later |
| **B: S3 + CloudFront** | S3 bucket, CloudFront, OAC, bucket policy | Production static sites |

### 🧠 Key Technical Learnings

- **S3 static hosting** — an S3 bucket can serve a website directly, but it's HTTP-only and exposes the bucket
- **CloudFront in front of S3** — adds HTTPS, global edge caching, and lets the bucket stay **private**
- **Origin Access Control (OAC)** — the modern way (replaces the older OAI) to let *only* CloudFront read a private bucket
- **Cache behaviors** — CloudFront caches at edge locations worldwide; `PriceClass_100` limits to NA+EU edges to save money
- **Cache invalidation** — after updating files, you must invalidate the CloudFront cache or users see stale content
- **EC2 is overkill for static content** — you're paying for and managing a whole Linux box to serve files that S3 serves for pennies

### 🧩 Problems I Solved

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| S3 website worked but HTTP only | S3 static hosting doesn't do HTTPS | Put CloudFront in front (free TLS) |
| Bucket had to be public for S3 hosting | Direct S3 website needs public read | Used CloudFront + OAC → bucket stays private |
| Updated a file but old version showed | CloudFront cached the old object | Created a cache invalidation |
| `AccessDenied` from CloudFront | Bucket policy didn't allow the OAC | Added bucket policy with `AWS:SourceArn` condition |
| EC2 site slow for distant users | Single region, no CDN | This is exactly why variant B (CloudFront) exists |

---

## 🗂️ Repository Structure

```
static-website-aws-s3-cloudfront/
│
├── 📁 static-web/                       ← The website itself
│   ├── index.html
│   ├── cat0.jpg
│   ├── cat1.jpg
│   └── cat2.jpg
│
├── 📁 cloudformation/
│   ├── ec2-apache-stack.yaml            ← Variant A: EC2 + Apache
│   └── s3-cloudfront-stack.yaml         ← Variant B: S3 + CloudFront
│
├── 📁 architecture/
│   ├── ec2-vs-s3-cloudfront.md          ← Comparison of both approaches
│   └── cloudfront-flow.md               ← How CDN caching works
│
├── 📁 docs/
│   ├── deployment-guide.md
│   └── lessons-learned.md
│
├── 📁 screenshots/
│   └── README.md
│
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

---

## 🏗️ Architecture Comparison

### Variant A: EC2 + Apache
```mermaid
graph LR
    U[User] -->|HTTP :80| SG[Security Group]
    SG --> EC2[EC2 Instance<br/>Apache + files]
```
One server, one region. Pay 24/7. You manage the OS.

### Variant B: S3 + CloudFront
```mermaid
graph LR
    U[User] -->|HTTPS| CF[CloudFront<br/>global edge cache]
    CF -->|OAC| S3[(S3 Bucket<br/>private)]
```
No servers. Global CDN. HTTPS free. Pay per request (pennies).

See [`architecture/ec2-vs-s3-cloudfront.md`](./architecture/ec2-vs-s3-cloudfront.md) for the full comparison.

---

## ⚡ Quick Start

### Variant A: EC2 + Apache

```bash
aws cloudformation create-stack \
  --stack-name kittens-ec2 \
  --template-body file://cloudformation/ec2-apache-stack.yaml \
  --parameters ParameterKey=keyPair,ParameterValue=YOUR_KEYPAIR
```

### Variant B: S3 + CloudFront

```bash
# 1. Create the stack
aws cloudformation create-stack \
  --stack-name kittens-s3 \
  --template-body file://cloudformation/s3-cloudfront-stack.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-unique-kittens-bucket

# 2. Upload the website files
aws s3 sync static-web/ s3://my-unique-kittens-bucket/

# 3. Get the CloudFront URL
aws cloudformation describe-stacks --stack-name kittens-s3 \
  --query "Stacks[0].Outputs[?OutputKey=='CloudFrontURL'].OutputValue" --output text
```

See [`docs/deployment-guide.md`](./docs/deployment-guide.md) for full details.

---

## 💰 Cost Comparison

| | EC2 + Apache | S3 + CloudFront |
|--|-------------|-----------------|
| **Compute** | t2.micro ~$8.50/mo | $0 (no server) |
| **Storage** | EBS volume ~$1/mo | S3 ~$0.02/GB/mo |
| **Traffic** | Data transfer out | CloudFront ~$0.085/GB |
| **HTTPS** | Manual setup | Free (built in) |
| **Global speed** | Single region | Edge locations worldwide |
| **Maintenance** | OS patching, monitoring | Zero |
| **Typical monthly** | **~$10** | **~$0.50** for a small site |

For static content, **S3 + CloudFront wins decisively**.

---

## 🔄 Updating the Site (Variant B)

```bash
# Upload changed files
aws s3 sync static-web/ s3://my-unique-kittens-bucket/

# Invalidate the CloudFront cache (so users see the update)
aws cloudfront create-invalidation \
  --distribution-id YOUR_DIST_ID \
  --paths "/*"
```

Without the invalidation, CloudFront keeps serving the cached old version
until the TTL expires.

---

## 📜 Course Context

- **Topic:** Static web hosting on AWS — EC2 vs serverless
- **Programme:** HF Informatik (Plattformentwicklung) @ GIBB Bern
- **Workshop:** AWS + DevOps practical training

---

## 👤 Author

**MALI GIBB Informatik HF**
HF Informatik (Plattformentwicklung) @ GIBB Bern

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

> **Important note:** AI tools were used to support parts of the documentation and boilerplate, as is common in modern development workflows. All content has been reviewed, verified, and any unclear sections were worked through for full understanding.