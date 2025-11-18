# Amazon EC2 (Elastic Compute Cloud)

EC2 provides scalable, on-demand virtual machines (VMs) in the AWS cloud.

---

## Key Features
- **Resizable:** Adjust CPU, RAM, and storage easily.
- **Connected:** Integrates with S3, EBS, and network services.
- **Elastic:** Add/remove instances automatically (Auto Scaling).

---

## EC2 Components
- **Instances:** Virtual servers.
- **EBS (Elastic Block Storage):** Persistent virtual hard drives.
- **AMI (Amazon Machine Image):** Blueprint to launch instances.
- **ELB (Elastic Load Balancer):** Distributes traffic.
- **ASG (Auto Scaling Group):** Adjusts instance count based on demand.

---

## Instance Categories

| Type | Description | Best For |
|------|--------------|----------|
| General Purpose | Balanced CPU, memory, and network | Web apps, dev/test |
| Compute Optimized | High CPU power | Scientific modeling, gaming |
| Memory Optimized | Large RAM needs | Big data, real-time analytics |
| Storage Optimized | High read/write access | Data warehouses, logging |
| HPC | High-performance workloads | Weather simulation |
| Accelerated Computing | GPU/AI workloads | ML, graphics rendering |

---

### EC2 Pricing
- **Pay-as-you-go:** Billed per hour or per second.
- **Free Tier:** 750 hours/month (1 t2.micro instance).
- Example: 2 instances × 3 days = 72 hours → $0.038/hour.
