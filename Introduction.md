# Scaling & Building Reliable Systems  
**A Practical 10-Point Checklist**  
From "works on my laptop" to handling millions of users

This guide follows a natural progression:  
**Optimize what you have → Become reliable → Scale out → Stay maintainable at scale**

## The Roadmap Overview

Start with vertical improvements and reliability, then move to distributed patterns, and finish with observability and future-proofing.

![System scaling roadmap infographic showing steps from optimization to distributed architecture](attachment not needed - conceptual process flow)

*(Image: Typical scaling progression infographic – vertical → horizontal → distributed)*

## 1. Vertical Scaling  
**Optimize precision and increase throughput with the same resources**

Upgrade a single machine: more CPU, RAM, faster disk, better network, code optimizations, profiling, efficient algorithms.

- **Pros**: Simple, no architecture changes, lowest latency  
- **Cons**: Hardware ceiling, expensive, single point of failure

![Vertical vs Horizontal Scaling comparison diagram](https://images.ctfassets.net/00voh0j35590/6wtOJjoIPbeqctg7dzjGS4/ca386d6416546a8ba6957e7b6407c5e4/vertical-versus-horizontal-scaling-compared-diagram.jfif)  
![Horizontal and Vertical Scaling illustrated side-by-side](https://media.geeksforgeeks.org/wp-content/uploads/20240208100939/hvs-v.webp)  
![Vertical scaling up one server vs horizontal adding many](https://miro.medium.com/v2/resize:fit:1200/1*DXkzz1F1JVrT8zDYMlVKRQ.png)

## 2. Preprocessing (e.g. cron jobs)  
**Prepare heavy work beforehand during non-peak hours**

Run batch jobs, aggregations, reports, cache warming, ETL, ML retraining off the critical path.

- Keeps real-time requests fast  
- Uses cheap/off-peak compute

## 3. Backups & Avoid Single Point of Failure  
**Survive disasters and hardware failures**

- Automated backups (full + incremental)  
- Replication (multi-AZ, multi-region)  
- Failover mechanisms, auto-scaling groups  
- Regular restore testing

Goal: Low RPO (Recovery Point Objective) and RTO (Recovery Time Objective)

## 4. Horizontal Scaling  
**Get more resources — add more machines**

The dominant strategy at scale: add identical instances and distribute load.

- **Pros**: Commodity hardware, near-unlimited, better fault tolerance  
- **Cons**: Introduces distribution complexity

![Horizontal scaling by adding servers vs vertical by upgrading one](https://miro.medium.com/v2/resize:fit:1200/1*DXkzz1F1JVrT8zDYMlVKRQ.png)

## 5. Microservices Architecture  
**Break the monolith into independently scalable services**

Each service has its own codebase, database, deployment cycle, scaling needs.

- Independent scaling & tech choices  
- Trade-off: Distributed complexity, network overhead

![Monolithic vs Microservices architecture comparison](https://assets.icepanel.io/blog/monolithic-vs-microservices-architectures/cover.png)  
![Monolith tightly coupled vs microservices loosely coupled](https://sterling.com/wp-content/uploads/2020/08/figure-1-2-1024x581.png)  
![Microservices independent deployment diagram](https://blog.sparkfabrik.com/hubfs/Blog/monolothic-microservices-image-articles.png)

## 6. Distributed Systems (Partitioning / Sharding)  
**Split data or workload across many nodes**

- Database sharding (by key, range, hash)  
- Cache partitioning (consistent hashing)  
- Message/topic partitioning (Kafka)

Goal: Linear scalability by handling subsets per node

![Range-based sharding example](https://substackcdn.com/image/fetch/$s_!vgjJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3ebb255b-ce48-40e4-8bfc-66e542e507a5_2066x1298.png)  
![Partitioning vs Sharding diagram](https://substackcdn.com/image/fetch/$s_!TkHD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff725fe65-d580-4029-bd22-4b7ea239a228_1546x1090.png)  
![Key-based hashing sharding illustration](https://substackcdn.com/image/fetch/$s_!G-CT!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc02e1bdd-1b04-4f97-9e3b-b4d8371d9bdd_2140x1298.png)

## 7. Load Distribution  
**Spread incoming traffic evenly or intelligently**

- L4/L7 load balancers (NGINX, HAProxy, AWS ALB, Envoy)  
- Algorithms: round-robin, least connections, consistent hash  
- CDN for static content & edge caching

![Load balancer distributing traffic to multiple backend servers](https://severalnines.com/sites/default/files/blog/node_6056/image1.png)  
![Simple load balancer with multiple nodes](https://tideways.com/wp-content/uploads/import/blog/load-balancer-diagram.jpg)  
![Round-robin load balancing visualization](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F54114fcc-cce5-4f0d-a678-47f8f0339fd4_1304x1076.png)

## 8. Decoupling  
**Loose coupling enables independent scaling & failure isolation**

Key patterns:  
- Message queues (RabbitMQ, SQS)  
- Event streams (Kafka)  
- Pub/sub, async processing

Benefit: One slow/failing component doesn't cascade

![Event-driven decoupling with queues (RabbitMQ vs Kafka)](https://cdn.prod.website-files.com/64ce90cd4c67e60fcdbba299/67d426efbf49df744e724e1a_AD_4nXddskP3-aR22kjW9ybo8Ij2hscyug_47a8Zkk2US2CripGA3uhsynC1PCFGkzi1kKLFSW_OG8VCy2d2_p6Ql6rZUPF4A4MpF4SpSBofcVp1Z1LNLgkSsj8J6fdqzQMp8-IB9aT-.png)  
![RabbitMQ exchange to queues decoupling example](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Ff6twp5yd9mwwmoq15hwx.png)

## 9. Logging (→ Full Observability)  
**You can't fix what you can't see**

Three pillars:  
- **Logs** — detailed events  
- **Metrics** — numeric trends  
- **Traces** — end-to-end request flow

Use centralized systems (ELK, Loki, Prometheus + Grafana, OpenTelemetry)

![Observability pillars: Logs, Metrics, Traces Venn diagram](https://www.atatus.com/blog/content/images/2023/02/observability.png)  
![Three pillars icons and explanations](https://miro.medium.com/v2/resize:fit:1400/1*wHRGKTH9EpSMaa7L_bzIxg.png)

## 10. Extensible  
**Design for tomorrow — avoid painful rewrites**

- Feature flags  
- Plugin/hooks architecture  
- Backward-compatible APIs & schemas (Protobuf/Avro evolution)  
- Configuration-driven behavior

Goal: Add features, teams, or scale without big-bang changes

## TL;DR Mnemonic  
**V → P → B → H → M → D → L → D → L → E**

Vertical → Preprocess → Backup → Horizontal → Microservices → Distributed (partition) → Load balance → Decouple → Logging → Extensible

Use this checklist whenever scaling questions come up!

*(End of document)*
