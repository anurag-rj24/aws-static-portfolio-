# AWS Static Portfolio Website (S3 + CloudFront + OAC)

A responsive personal portfolio website built with pure **HTML5** and **CSS3**, stored in a **private Amazon S3 bucket**, and delivered globally over **HTTPS** using **Amazon CloudFront** with **Origin Access Control (OAC)**.

---

## Architecture

```text
Visitor Browser (HTTPS)
        │
        ▼
Amazon CloudFront (CDN + TLS + HTTP→HTTPS Redirect)
        │  Signed requests (SigV4 via OAC)
        ▼
Private Amazon S3 Bucket (Block All Public Access: ON)
        ├── index.html
        └── style.css
```

### Security & Cloud Design Highlights
- **Private S3 Origin:** `Block all public access` remains enabled; direct S3 object access is disabled.
- **Origin Access Control (OAC):** CloudFront authenticates to S3 using SigV4 and a scoped S3 bucket policy (`cloudfront.amazonaws.com` service principal).
- **HTTPS Enforced:** CloudFront serves content over TLS (`GET`, `HEAD`).
- **Root Object Routing:** CloudFront `Default root object` is configured to `index.html` without enabling S3 static website hosting.
- **Zero-Framework Frontend:** Built with semantic HTML5 and modern CSS3 (`@layer`, CSS custom properties, Flexbox, and responsive CSS Grid).

---

## Project Structure

```text
aws-static-portfolio/
├── index.html
├── style.css
├── .gitignore
├── README.md
└── screenshots/
    ├── website.png
    ├── website-projects.png
    ├── website-footer.png
    ├── s3-buckets.png
    ├── s3-bucket.png
    ├── s3-security.png
    ├── cloudfront.png
    ├── cloudfront-origin.png
    └── cloudfront-settings.png
```

---

## Implementation Steps

1. **Frontend Development:** Built a responsive resume-backed portfolio (`index.html`, `style.css`) and verified locally.
2. **Amazon S3 Setup:** Created a general-purpose bucket (`anurag-rj24-portfolio` in `ap-south-1`) with ACLs disabled, SSE-S3 encryption, and **Block all public access** enabled, then uploaded `index.html` and `style.css`.
3. **Amazon CloudFront Setup:** Configured a CloudFront distribution pointing to the S3 REST endpoint with **OAC (SigV4)**, updated the S3 bucket policy, and set `Default root object` to `index.html`.
4. **Verification:** Confirmed live HTTPS delivery via the CloudFront domain (`d3bsr4350ofd8q.cloudfront.net`) and verified S3 public access blocking remained active.

---

## Screenshots

### 1. Live Portfolio Website (CloudFront HTTPS)
![Live Portfolio Website](screenshots/website.png)
![Portfolio Projects](screenshots/website-projects.png)
![Portfolio Achievements, Education & Contact](screenshots/website-footer.png)

### 2. Amazon S3 Bucket & Objects
![S3 Buckets List](screenshots/s3-buckets.png)
![S3 Bucket Objects](screenshots/s3-bucket.png)

### 3. S3 Security (Block Public Access Enabled)
![S3 Block Public Access](screenshots/s3-security.png)

### 4. CloudFront Distribution Details
![CloudFront Distribution](screenshots/cloudfront.png)

### 5. CloudFront Origin & Origin Access Control (OAC)
![CloudFront Origin and OAC](screenshots/cloudfront-origin.png)

### 6. CloudFront Settings (`Default root object: index.html`)
![CloudFront Default Root Object](screenshots/cloudfront-settings.png)

---

## Author

**Anurag Ranjan**  
- GitHub: [Anurag-rj24](https://github.com/Anurag-rj24)  
- LinkedIn: [anurag-ranjan-9021302b4](https://www.linkedin.com/in/anurag-ranjan-9021302b4)
