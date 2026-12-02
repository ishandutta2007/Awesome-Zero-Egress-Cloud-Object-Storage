<div align="center">

![Awesome Zero-Egress Cloud Object Storage](./assets/banner.svg)

# ☁️ Awesome Zero-Egress Cloud Object Storage

### 🚀 Top Zero-Egress Cloud Object Storage Ecosystem

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/S3--Compatible-Storage-0ea5e9?style=flat-square&logo=amazonaws&logoColor=white" alt="S3-Compatible Storage" />
  <img src="https://img.shields.io/badge/Zero%20Egress-%240%2FGB-10b981?style=flat-square" alt="Zero Egress" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Zero-Egress SaaS Object Storage Platforms & Open-Source S3-Compatible GitHub Projects**  
*Focused on S3-Compatible Storage, Zero Egress Fees, Cost-Predictable Cloud Storage & Self-Hosted Object Storage*  
📅 **Last updated: March 2026**

</div>

---

## 🌐 Overview

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero-Egress Cloud Object Storage**. These services store unstructured data—backups, media, logs, and AI/ML datasets—without charging for outbound data transfer to the internet, eliminating the "egress trap" that makes hyperscaler storage expensive at scale.

**Featured Platforms & Projects** include **Cloudflare R2**, **Backblaze B2**, **Wasabi**, **Tigris**, **Amazon S3**, **Google Cloud Storage**, **Azure Blob Storage**, **DigitalOcean Spaces**, **MinIO**, **Garage**, **SeaweedFS**, **Ceph**, and **OpenStack Swift**.

**🔓 Open-source emphasis**: This list highlights major active projects for **self-hosted S3-compatible storage**, transparent erasure coding, and privacy-respecting **data sovereignty**—ideal for homelab operators, developers, and organizations building vendor-neutral object storage without per-GB egress penalties or proprietary lock-in.

🤝 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [☁️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [✨ Additional Strong Open-Source Options](#-additional-strong-open-source-options)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## ☁️ SaaS / Hosted Platforms

- ⚡ **[Cloudflare R2](https://developers.cloudflare.com/r2/)**  
  S3-compatible object storage with zero egress fees for all storage classes; Standard storage at $0.015/GB-month, 10 GB free tier, and no charges for data transfer to the internet.

- 💾 **[Backblaze B2](https://www.backblaze.com/cloud-storage/pricing)**  
  Low-cost object storage at $6.95/TB-month with free egress up to 3× average monthly stored data; overage at $0.01/GB, and unlimited free egress through partner CDNs including Cloudflare and Fastly.

- 🔥 **[Wasabi Hot Cloud Storage](https://wasabi.com/pricing)**  
  Flat-rate hot storage starting at $7.99/TB/month with no egress or API request fees; 90-day minimum storage duration and 1 TB minimum monthly charge apply.

- 🌍 **[Tigris](https://www.tigrisdata.com/)**  
  Globally distributed S3-compatible storage with zero egress fees for regional, cross-region, and internet transfers; automatic multi-region replication with a single global endpoint.

- 📦 **[Amazon S3](https://aws.amazon.com/s3/pricing/)**  
  The industry-standard object storage service; egress to internet starts at ~$0.09/GB after 100 GB free tier, with tiered pricing and additional costs for Transfer Acceleration.

- 🌩️ **[Google Cloud Storage](https://cloud.google.com/storage)**  
  Pay-as-you-go object storage with metered egress pricing; intercontinental transfer ranges from $0.08 to $0.23/GB depending on destination and class.

- 🔷 **[Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs)**  
  Microsoft's object storage platform; data transfer out of Azure regions incurs bandwidth charges, with pricing varying by redundancy tier and access tier.

- 🌊 **[DigitalOcean Spaces](https://www.digitalocean.com/products/spaces)**  
  S3-compatible storage with 1,024 GiB of outbound transfer included per subscription; additional egress at $0.01/GiB, with free transfer to Droplets in the same region.

- 🟢 **[Linode Object Storage (Akamai)](https://www.linode.com/products/object-storage/)**  
  S3-compatible storage from Akamai/Linode with predictable pricing and bundled transfer allowances; suitable for backups, media hosting, and static site assets.

---

## 🛠️ Open-Source GitHub Projects

- 🗄️ **[MinIO](https://github.com/minio/minio)**  
  High-performance, S3-compatible object storage server written in Go under AGPLv3; implements the full Amazon S3 API with erasure coding and a built-in web console. *Note: the community edition is now source-only distribution, and the repository is no longer actively maintained as of 2026.*

- 🦀 **[Garage](https://github.com/deuxfleurs-org/garage)**  
  Distributed, S3-compatible object storage designed for self-hosted geo-redundancy; lightweight, Rust-based, and optimized for multi-site deployments with CRDT-based consistency. A Kubernetes operator is available for managing Garage clusters as Kubernetes resources.

- 🌿 **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)**  
  Distributed storage system with an S3-compatible gateway, optimized for blobs, objects, and files; implements 73 S3 bucket and object operations including versioning, Object Lock, lifecycle rules, IAM, and STS, with a single binary `weed mini` for quick starts.

- 🐙 **[Ceph (RADOS Gateway)](https://github.com/ceph/ceph)**  
  Unified distributed storage system providing object, block, and file storage; the RADOS Gateway (RGW) offers S3 and Swift-compatible APIs, widely deployed in production OpenStack and Kubernetes environments. Supports cloud transition of objects to remote S3-compatible services.

- 🕊️ **[OpenStack Swift](https://github.com/openstack/swift)**  
  Distributed object storage system designed to scale from a single machine to thousands of servers; optimized for multi-tenancy and high concurrency, with a REST-based API. Originally developed as the basis for Rackspace Cloud Files.

### ✨ Additional Strong Open-Source Options

- 🐘 **Apache Ozone** — Scalable, redundant, and distributed object store for Hadoop and cloud-native environments, with S3 gateway support.
- ☸️ **Rook** — Kubernetes operator that deploys and manages Ceph storage, including RADOS Gateway for S3-compatible object storage.
- 🧩 **Zenko CloudServer (Scality S3 Server)** — Open-source S3-compatible server for development, testing, and multi-cloud workflows.

> 💡 **Frameworks for building custom systems**: Combine **Garage** or **SeaweedFS** for distributed S3-compatible storage with active maintenance, **Ceph RGW** if you need unified block/file/object storage at scale, and **Rook** for Kubernetes-native orchestration. MinIO remains functional but should be evaluated with awareness of its maintenance status and AGPLv3 obligations. Pair with **Cloudflare R2** or **Backblaze B2** as a zero-egress offsite backup target if full self-hosting is not required.

---

## 🤝 How to Contribute

1. 🍴 Fork the repo.
2. ✏️ Add/edit entries in `README.md` (follow existing format).
3. 📝 Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. 🚀 Submit a PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- "Zero egress" claims vary by provider: Cloudflare R2 and Tigris charge no egress fees; Backblaze B2 offers 3× free egress with overage charges; Wasabi requires minimum storage commitments and has fair-use terms. Verify current terms before committing.
- Self-hosted object storage requires you to manage hardware, replication, durability, and disaster recovery; MinIO's AGPLv3 license has implications for commercial redistribution, and its community edition is no longer actively maintained.
- Hyperscaler pricing (AWS, GCP, Azure) changes frequently and varies by region; the figures cited are starting rates and may not reflect your specific workload.

---

## 💖 Support

Thank you for visiting **Awesome Zero-Egress Cloud Object Storage**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository on GitHub
- 🍴 **Forking** and contributing new zero-egress storage tools or updates
- 📢 **Sharing** it with your team, homelab community, or fellow developers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing curation and open-source work!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Egress-Cloud-Object-Storage&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Egress-Cloud-Object-Storage&type=date&legend=top-left)

---

<div align="center">

**Made for developers, homelab operators, data engineers, and organizations building cost-predictable, vendor-neutral object storage.**  
🚀 *Let's make cloud storage more open, egress-free, and self-hostable.*

</div>
