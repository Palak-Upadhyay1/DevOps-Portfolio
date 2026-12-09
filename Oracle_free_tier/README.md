# Oracle Cloud Free Tier 

---

## 1. Oracle Cloud Free Tier: What It Gives & How It Works

When you create a free Oracle Cloud (OCI) account, you get **two parts together on Day 1**:

1. **30-Day Free Trial (`$300` Credits):** Valid for **30 days** to test paid services (extra CPUs, Kubernetes, etc.).
2. **Always Free Tier (Lifetime Free):** Stays free forever (no expiry) as long as you stay within free limits.

### Exact Always Free Offerings (Current Limits)

| Category | What Oracle Gives Free | Important Rule / Detail |
| :--- | :--- | :--- |
| **ARM Server (`A1.Flex`)** | **2 OCPUs + 12 GB RAM** (24×7) *(Quota: 1,500 OCPU-hrs & 9,000 GB-hrs/month)* | **Updated June 2026** (halved from 4 OCPU / 24 GB); Linux ARM64 only; can split into 2 VMs |
| **AMD Servers (`E2.1.Micro`)** | **2 VMs** (`1/8 OCPU` + **1 GB RAM** each) | Standard `x86_64` Linux; `50 Mbps` speed per VM |
| **Hard Disk (Block Volume)** | **200 GB** total pool (Boot + Data, up to 5 backups) | Reusable lifetime capacity (not monthly); min **47 GB** (~50 GB) per VM |
| **Object Storage** | **10–20 GB** Standard Storage | Similar to AWS S3 |
| **Internet Bandwidth (Out)** | **10 TB / month** FREE | Resets every month |
| **Public IPv4** | **FREE** | Included with Always Free VMs and Load Balancer |
| **Load Balancers & Network** | **1 Flexible LB (`10 Mbps`)** + **1 Network LB** + **2 VCNs** | No extra hourly LB charge |
| **Databases** | **2 Autonomous DBs** (20 GB each) + **1 MySQL HeatWave** (50 GB) + **NoSQL** (3 tables × 25 GB) | Managed free databases |

### How to Get & Keep It Running (4 Simple Rules)
1. **Home Region Only:** Always Free VMs and DBs work only in the **Home Region** chosen at signup (e.g., Mumbai or Hyderabad).
2. **Card Verification:** Requires an international **Visa/Mastercard Credit or eligible Debit Card** (`~₹50–₹100` temporary refundable hold). **UPI is not accepted.**
3. **Capacity Limit (`Out of Host Capacity`):** Free ARM (`A1.Flex`) seats often fill up in Mumbai/Hyderabad; AMD VMs (`1 GB`) or Pay-As-You-Go upgrade (still `$0` within Always Free limits) bypasses this.
4. **7-Day Idle Rule:** If an Always Free ARM VM stays **under 20% CPU, RAM, and Network for 7 continuous days**, Oracle may stop/reclaim it.

---

## 2. Simple Comparison: Oracle Cloud vs AWS 

| Feature | **Oracle Cloud (Always Free)** | **AWS (Free Plan / Free Tier)** |
| :--- | :--- | :--- |
| **Free Duration** | **Lifetime** (Always Free) + 30-day `$300` trial | **Time-limited** (6–12 months / `$100` Free Plan credits) |
| **Free Server Size** | **2 OCPU + 12 GB RAM (ARM)** + **2× 1 GB (AMD)** | `t2.micro` / `t3.micro` (**1 GB RAM**) or limited Free Plan |
| **Free Disk (SSD)** | **200 GB** (lifetime pool) | **30 GB** (12 months only) |
| **Free Bandwidth (Out)** | **10 TB / month** | **100 GB / month** |
| **Public IPv4 Cost** | **FREE ($0)** | **PAID (`$3.65/month`)** after Free Tier |
| **Load Balancer** | **FREE (10 Mbps)** | **PAID (`~$16+/month`)** |
| **Signup in India** | Strict (Credit/Intl Debit card; no UPI) | Card or UPI AutoPay (though Free Plan limits EC2/S3 until upgraded) |
| **Server Availability** | ARM `Out of capacity` common in Mumbai/Hyd | Easy availability (no capacity wait) |
| **Idle Server Deletion** | Yes — reclaims idle VMs (<20% for 7 days) | No — keeps running (until free quota ends) |
| **Market & Job Demand** | Low (good for personal/learning use) | **#1 Industry Leader** (90%+ DevOps jobs) |

---

### Quick Conclusion
- **Oracle Cloud Free Tier** is unbeatable for **free resources** (`12 GB RAM`, `200 GB` disk, `10 TB` bandwidth, `$0` Public IPv4 for life) — ideal for personal projects, Docker/K8s practice, and zero-cost hosting.
- **AWS** is better for **client production apps** (high reliability, Auto Scaling, no idle reclamation, fast capacity) and **DevOps career/interviews**.
