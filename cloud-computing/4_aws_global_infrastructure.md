# AWS Global Infrastructure

AWS has a globally distributed infrastructure designed for speed, reliability, and scalability.

---

## Components

### Region
- Physical location containing multiple data centers.
- Example: Mumbai Region, US-East (Virginia).
- AWS has 37+ regions.

**Region selection depends on:**
- Legal/data governance rules,
- Latency (user proximity),
- Pricing,
- Availability of new services.

---

### Availability Zone (AZ)
- Independent data centers within a Region.
- Designed for fault tolerance.
- Each region has 3–6 AZs; globally 117+ AZs.

---

### Edge Location
- Small data centers close to users for low latency.
- Used in CDN services like CloudFront.
- 400+ edge locations worldwide.

---

### Regional Edge Cache (REC)
- Larger caching centers that store data longer.
- Reduces load on the main servers.

---

### Final Overview
| Component | Purpose | Count |
|-----------|----------|-------|
| Region | Main data center location | 37+ |
| Availability Zone | High availability & redundancy | 117+ |
| Edge Location | Fast content delivery | 400+ |
| REC | Long-term caching | 13 |
