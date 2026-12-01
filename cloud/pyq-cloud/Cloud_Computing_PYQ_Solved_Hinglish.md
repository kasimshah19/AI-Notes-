# ☁️ Cloud Computing (Sem VII) — Complete PYQ Solutions in Hinglish
> **University:** Dr. Babasaheb Ambedkar Technological University (DBATU), Lonere  
> **Papers Covered:**  
> 1. **Paper 1:** Regular/Supplementary Winter Examination – 2024 (`BTCOC702` | Date: `07/02/2025` | 60 Marks)  
> 2. **Paper 2:** Supplementary Summer Examination – 2025 (`BTCOE703A_Y20` | Date: `23/07/2025` | 60 Marks)  
> **Study Strategy:** Kal exam hai — isliye har question (including **ANY TWO** ke saare 3 options!) ko **easy Hinglish + exam-scoring English keywords + pen-paper drawable diagrams** ke saath solve kiya gaya hai.

---

## 📑 Quick Navigation & High-Yield Revision Map

| Section | Jump To | Most Repeated / Sure-Shot Topics |
| :--- | :--- | :--- |
| **Paper 1 (Winter 2024 - BTCOC702)** | [Q.1 MCQs](#-q1-objective-type-questions-12-marks) • [Q.2](#-q2-solve-the-following-12-marks) • [Q.3](#-q3-solve-the-following-12-marks) • [Q.4](#-q4-solve-any-two-all-3-solved) • [Q.5](#-q5-solve-any-two-all-3-solved) • [Q.6](#-q6-solve-any-two-all-3-solved) | Cloud Service Models, Hypervisors, SDN & SDS, Cloud Storage & S3, DBaaS & MongoDB, OpenStack |
| **Paper 2 (Summer 2025 - BTCOE703A_Y20)** | [Q.1 MCQs](#-q1-objective-type-questions-12-marks-1) • [Q.2](#-q2-solve-the-following-12-marks-1) • [Q.3](#-q3-solve-the-following-12-marks-1) • [Q.4](#-q4-solve-any-two-all-3-solved-1) • [Q.5](#-q5-solve-any-two-all-3-solved-1) • [Q.6](#-q6-solve-any-two-all-3-solved-1) | Characteristics & Virtualization Taxonomy, Reference Model, Scalability & FT, DR & Capacity Planning, Aneka, Healthcare/Geo, GAE, Azure |

> 💡 **Exam Writing Formula (6 Marks ke liye):**  
> **1. Simple Definition (2 lines)** → **2. Neat Block Diagram** → **3. 4–5 Bullet Points / Comparison Table** → **4. Real-World Example (AWS/Azure/Google)**. Itna likh doge toh 5–6/6 pakka!

---
---

# 📄 PAPER 1: Winter Examination – 2024 (`BTCOC702`)
**Date:** 07/02/2025 | **Max Marks:** 60 | **Duration:** 3 Hr.

---

## ✅ Q.1 Objective Type Questions (12 Marks)

| Q.No | Question Summary | Correct Answer | Hinglish Quick Logic |
| :---: | :--- | :--- | :--- |
| **1** | Disadvantage of cloud computing? | **a. It requires constant internet connection.** | Bina internet cloud access nahi hota. Cloud collaboration support karta hai aur virtually unlimited storage deta hai. |
| **2** | Cloud computing is a distributed computing model. | **a. True** | Multiple networked servers/data centers milkar kaam karte hain, isliye yeh distributed model hai. |
| **3** | Which is/are true regarding cloud computing? | **b. It provides on-demand network access** | NIST definition ke hisab se cloud ubiquitous **on-demand network access** deta hai. (*Note: Option c mein "no management effort" likha hai, jabki actual term "minimal management effort" hai.*) |
| **4** | Program on host system letting one computer support multiple identical execution environments? | **c. Hypervisor** | Standard textbook definition: **Hypervisor** (VMM) ek host hardware par multiple isolated VMs chalata hai. |
| **5** | Which is NOT the task performed by virtualization? | **d. To share medium** | Virtualization storage, software environment, aur network share karta hai; "share medium" uska task nahi hai. |
| **6** | Requires OS support to provide virtualization services (managed by OS)? | **b. Type II hypervisor** | **Type II (Hosted)** hypervisor (e.g., VirtualBox) Host OS ke upar ek application ki tarah chalta hai. Type I bare-metal hota hai. |
| **7** | Applications accessible anytime and from anywhere come under? | **a. SaaS** | Software as a Service (e.g., Gmail, Google Docs) direct browser se anytime-anywhere use hoti hai. |
| **8** | Which is NOT a virtual machine technology? | **d. Aneka** | KVM, Xen, VMware hypervisors/VM tech hain. **Aneka** ek .NET-based PaaS middleware platform hai. |
| **9** | Virtual machines are example of | **c. IaaS** | Infrastructure as a Service (AWS EC2, Azure VMs) humein virtualized compute/VMs rent par deta hai. |
| **10** | Pricing models introduced by Cloud computing — which is NOT the strategy? | **d. Subscription-based pricing** | Subscription model purane/traditional software aur services mein pehle se tha (cloud ne introduce nahi kiya); cloud ne utility/pay-as-you-go, tiered aur per-unit metering popular kiya. *(Note: SaaS billing mein subscription bhi use hota hai, par "introduced by cloud" context mein **d** best fit hai.)* |
| **11** | Cloud Bursting for load balancing between clouds is an example of | **d. Hybrid cloud** | Jab Private cloud overload hone par Public cloud mein extra workload bhejta hai = **Hybrid Cloud**. |
| **12** | SaaS is useful where extremely fast processing of real-time data is needed. | **b. False** | SaaS internet ke through chalta hai, toh network latency hoti hai; ultra-low-latency real-time processing ke liye suitable nahi hota. |

---

## 📝 Q.2 Solve the following (12 Marks)

### Q.2 A) How web applications can be designed using cloud environment? Explain with an example. (6 Marks)

#### 1. Concept (Asaan Bhasha Mein)
Traditional server par agar tum ek website host karte ho aur achanak 10x traffic aa jaye (jaise Flipkart Big Billion Days), toh server crash ho jata hai. **Cloud environment mein web app design** karne ka matlab hai app ko aise chote-chote **loosely coupled, stateless, aur scalable tiers** mein todna jo traffic ke hisab se khud scale up/down ho sakein.

#### 2. Key Design Principles (Exam mein yeh keywords likhna)
1. **Stateless Web/App Tier:** User ka session data server ki local RAM mein save nahi karte, balki external cache (Redis/Memcache) ya DB mein rakhte hain — taaki koi bhi server request handle kar sake.
2. **Auto-Scaling & Load Balancing:** Traffic badhne par naye servers automatically add ho jaate hain aur Load Balancer traffic sab par equally baant deta hai.
3. **Managed Storage & DBaaS:** Media files (images/videos) **Object Storage (S3)** mein aur structured data **Managed DB (RDS/DynamoDB)** mein rakhte hain.
4. **CDN & Caching:** Static content users ke paas ke edge location par cache karte hain taaki site fast khule.
5. **Asynchronous Processing (Queues):** Heavy tasks (email bhejna, invoice PDF banana) Message Queue (SQS) se background workers ko dete hain.

#### 3. Cloud Web Application Architecture Diagram
```text
 [Users / Browser]
        |
        v
 [DNS + CDN (e.g., Route53 + CloudFront)] ---> Static files (Images/CSS/JS) from [Object Storage (S3)]
        |
        v
 [Load Balancer (ALB / ELB)]
        |
   +----+----+----+
   |         |    |
   v         v    v
 [Web/App Server 1] [Server 2] [Server N]  <-- Auto-Scaling Group (Stateless VMs/Containers)
   |              |
   +------+-------+-------------------+
          |                           |
          v                           v
 [In-Memory Cache (Redis)]     [Message Queue (SQS)] ---> [Background Worker]
          |
          v
 [Managed Database (DBaaS - e.g., AWS RDS Multi-AZ)]
```

#### 4. Real-World Example: **E-Commerce Website (e.g., Mini Amazon/Flipkart on AWS)**
- **Frontend & Static Media:** Product images aur videos **Amazon S3** mein store hote hain aur **CloudFront CDN** ke through fast load hote hain.
- **Compute Layer:** Checkout aur product catalog APIs **EC2 instances** (Auto-Scaling Group) par chalti hain behind an **Elastic Load Balancer (ELB)**. Sale ke din jab traffic 1,000 se 50,000 users ho jaye, Auto-Scaling naye instances khud add kar deta hai.
- **Database & Cache:** Product catalog aur orders **AWS RDS (Primary + Standby replica)** mein save hote hain, aur user shopping cart **ElastiCache (Redis)** mein rehta hai.
- **Async Notifications:** Order confirm hone par order-confirmation email aur PDF bill **SQS Queue** ke through background mein generate hota hai taaki user ko wait na karna pade.

---

### Q.2 B) What are the main cloud service models you can choose from when using a cloud service provider? Explain any two. (6 Marks)

#### 1. Overview (SPI Model)
Cloud service providers main **3 service models** dete hain (jise **SPI Model** kehte hain):
1. **IaaS** (Infrastructure as a Service)
2. **PaaS** (Platform as a Service)
3. **SaaS** (Software as a Service)

```text
+-------------------+-----------------------------------+------------------------------------+
|       Layer       |     IaaS (e.g., AWS EC2)          |  PaaS (e.g., Google App Engine)    |  SaaS (e.g., Gmail)
+-------------------+-----------------------------------+------------------------------------+
| Applications      | [Customer]                        | [Customer]                         | [Provider]
| Data              | [Customer]                        | [Customer]                         | [Provider]
| Runtime / OS      | [Customer]                        | [Provider]                         | [Provider]
| Virtualization    | [Provider]                        | [Provider]                         | [Provider]
| Servers/Storage   | [Provider]                        | [Provider]                         | [Provider]
+-------------------+-----------------------------------+------------------------------------+
```
*(Tip: Exam mein "Explain any two" bola hai, toh neeche diye gaye **IaaS** aur **PaaS** detail mein likhna — aur SaaS ke 2 lines extra de dena ya koi bhi do choose kar lena!)*

#### 2. Detailed Explanation of Any Two Models

##### (i) Infrastructure as a Service (IaaS)
- **Kya hai?** Isme cloud provider tumhe **raw computing infrastructure** rent par deta hai — jaise Virtual Machines (CPU, RAM), Virtual Storage, Networks, aur Firewalls — over the internet.
- **Kaun kya manage karta hai?** Provider physical hardware, data center, aur hypervisor manage karta hai. Customer apna **OS install karta hai, security patches lagata hai, runtime aur app deploy karta hai**.
- **Best For:** Jab tumhe system par full control chahiye ya custom server setup karna ho.
- **Examples:** Amazon Web Services (**AWS EC2**), Microsoft **Azure VMs**, Google Compute Engine (**GCE**).

##### (ii) Platform as a Service (PaaS)
- **Kya hai?** Isme provider tumhe ek **ready-made development & deployment platform** deta hai (OS, runtime environment, web server, database tools sab pre-configured hote hain).
- **Kaun kya manage karta hai?** Developer ko sirf apna **Application Code aur Data** likhna aur upload karna hota hai. Server, OS updates, scaling, aur load balancing sab provider handle karta hai.
- **Best For:** Developers jo bina server management ki tension ke fast apps banana aur deploy karna chahte hain.
- **Examples:** **Google App Engine (GAE)**, **AWS Elastic Beanstalk**, **Heroku**, **Aneka**.

##### *(Bonus — SaaS Short Note, agar IaaS+SaaS likhna ho)*
- **SaaS (Software as a Service):** Ready-to-use complete software jo direct web browser se chalta hai (zero installation, zero coding). Provider sab kuch manage karta hai. **Examples:** Gmail, Google Workspace, Microsoft 365, Salesforce.

---

## 📝 Q.3 Solve the following (12 Marks)

### Q.3 A) Why are data centers important? What are the standards in data center design? State the types of data center services. (6 Marks)

#### 1. Why are Data Centers Important?
Data center cloud computing ka **"dil aur dimaag" (physical backbone)** hai — ek specialized building jahan hazaaron high-power servers, storage systems, aur network switches rakhe hote hain.
- **24x7 High Availability:** Business apps aur websites bina ruke (99.99% uptime) chalte hain kyunki yahan redundant power (UPS + Generators) aur internet links hote hain.
- **Data Security & Compliance:** Physical security (biometrics, CCTV, guards) aur cyber firewalls se sensitive data safe rehta hai.
- **Centralized Scalability:** Companies ko apne office mein server room nahi banana padta; ek hi jagah cooling aur space optimize hoti hai.
- **Disaster Protection:** Fire suppression, seismic protection, aur multi-location backups data loss rokhte hain.

#### 2. Standards in Data Center Design
1. **Uptime Institute Tier Standard (Tier I to Tier IV):**
   - **Tier I (Basic):** Single path for power/cooling, no redundancy (~99.671% uptime).
   - **Tier II (Redundant Capacity):** Extra backup power/cooling components (~99.741% uptime).
   - **Tier III (Concurrently Maintainable):** Bina server band kiye maintenance ho sakti hai; N+1 redundancy (~99.982% uptime).
   - **Tier IV (Fault Tolerant):** Fully redundant (2N+1), har component independent; sabse high uptime (~99.995% uptime).
2. **ANSI/TIA-942:** Telecommunications infrastructure standard (cabling, topology, security, environmental design).
3. **ASHRAE Standards:** Temperature aur humidity control guidelines (efficient cooling aur PUE — Power Usage Effectiveness improve karne ke liye).
4. **ISO/IEC 27001 & SOC 2:** Information security aur operational compliance standards.

#### 3. Types of Data Center Services
1. **Colocation Services:** Customer apna khud ka server kharid kar data center ke rack mein rakhta hai; data center sirf space, power, cooling, aur internet deta hai.
2. **Managed Hosting:** Data center servers ka owner hota hai aur hardware/OS maintenance, patching, monitoring sab khud karta hai.
3. **Cloud Services (IaaS/PaaS/SaaS):** Virtualized servers, storage, aur apps on-demand pay-as-you-go basis par milte hain.
4. **Backup & Disaster Recovery Services:** Data replication aur emergency failover sites provide karna.
5. **Network & Security Services:** DDoS protection, managed firewalls, load balancing, aur dedicated fiber links.

---

### Q.3 B) By using cloud computing, how vast amount of computing power is achieved from relatively low-cost PCs and servers? Explain with the help of architecture. (6 Marks)

#### 1. Core Idea (Hinglish Logic)
Pehle supercomputing ke liye ek bohot mehenga mainframe/supercomputer kharidna padta tha (**Scale-Up**). Cloud computing ne game badal diya: **"Ek mehenge computer ke bajaye, hazaaron saste commodity PCs/servers ko high-speed network se jodo aur unhe ek single giant supercomputer ki tarah chalao!"**

Yeh vast computing power **4 pillars** se milti hai:
1. **Commodity Hardware Clustering:** Low-cost x86 servers ko racks mein connect karke massive server pools banaye jaate hain.
2. **Virtualization & Resource Pooling:** Hypervisors saare servers ke CPU aur RAM ko combine karke virtual pools bana dete hain aur workload distribute karte hain.
3. **Distributed & Parallel Processing (e.g., MapReduce / Master-Worker):** Ek bade task ko hazaaron chote pieces mein tod kar alag-alag saste PCs/nodes par parallel chalaya jata hai.
4. **Fault-Tolerant Software Layer:** Kyunki saste PCs fail ho sakte hain, software layer (jaise GFS/HDFS, Aneka, Kubernetes) automatically failed node ka kaam doosre healthy node par shift kar deta hai.

#### 2. Architecture Diagram (Commodity Cluster / Master-Worker Cloud Architecture)
```text
                +------------------------------------------+
                |       Client / User Job Submission       |
                +------------------------------------------+
                                     |
                                     v
                +------------------------------------------+
                |   Cloud Middleware / Master Controller   |
                |  (Task Scheduler, Load Balancer, Monitor)|
                +------------------------------------------+
                      /              |              \
                     /               |               \   (High-Speed LAN / Switch)
                    v                v                v
          +--------------+   +--------------+   +--------------+
          | Commodity PC |   | Commodity PC |   | Commodity PC |
          |  / Server 1  |   |  / Server 2  |   |  / Server N  |
          | [Hypervisor] |   | [Hypervisor] |   | [Hypervisor] |
          | [VM/Worker]  |   | [VM/Worker]  |   | [VM/Worker]  |
          +--------------+   +--------------+   +--------------+
                    \                |                /
                     +---------------+---------------+
                                     |
                                     v
                +------------------------------------------+
                |  Distributed Storage (e.g., HDFS / Ceph) |
                +------------------------------------------+
```

#### 3. Step-by-Step Working
- **Step 1 (Job Splitting):** User ek bada task (jaise 10 TB data analysis ya scientific simulation) Master Controller ko bhejta hai.
- **Step 2 (Scheduling):** Master/Scheduler available idle commodity servers check karta hai aur task ko chote sub-tasks mein divide karta hai.
- **Step 3 (Parallel Execution):** Saare low-cost servers ek saath apna-apna piece process karte hain (e.g., Map phase).
- **Step 4 (Aggregation & Fault Handling):** Agar koi sasta PC crash ho jaye, Master uska sub-task doosre PC ko de deta hai. End mein results combine hokar user ko mil jaate hain.
- **Example:** **Google Search Engine**, **Hadoop MapReduce**, aur **Aneka** (jo office/college lab ke idle desktop PCs ko jod kar virtual supercomputer bana deta hai!).

---

## 📝 Q.4 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.4 A) What is Software-Defined Networking? Explain with its architecture. State its advantages. (6 Marks)

#### 1. Concept
Traditional networks mein har router/switch ke andar uska khud ka "brain" (Control logic) aur "hands" (Packet forwarding) dono chipke hote the — toh network change karne ke liye har device par manually CLI commands chalane padte the.
**Software-Defined Networking (SDN)** network ke **Control Plane (Brain)** ko **Data/Forwarding Plane (Hardware)** se alag (**decouple**) kar deta hai, aur pure network ko ek centralized software controller se programmatically control karta hai.

#### 2. SDN Three-Layer Architecture Diagram
```text
+-----------------------------------------------------------------------+
|  1. APPLICATION LAYER (Business Apps: Firewall, Load Balancer, QoS)   |
+-----------------------------------------------------------------------+
                   ^                                 |
                   |         Northbound APIs         |  (RESTful APIs)
                   v                                 v
+-----------------------------------------------------------------------+
|  2. CONTROL PLANE (Centralized SDN Controller / Network OS)           |
|     - Global Network Topology View   - Routing & Flow Calculation     |
|     (Examples: OpenDaylight, ONOS, Floodlight)                        |
+-----------------------------------------------------------------------+
                   ^                                 |
                   |     Southbound Interface        |  (OpenFlow Protocol)
                   v                                 v
+-----------------------------------------------------------------------+
|  3. DATA / INFRASTRUCTURE PLANE (Physical & Virtual Switches)         |
|     [Switch 1] <-----> [Switch 2] <-----> [Open vSwitch]              |
|     (Sirf Flow Tables ke hisab se fast packet forward karte hain)     |
+-----------------------------------------------------------------------+
```

- **Application Layer:** Yahan network policies (security rules, load balancing, traffic monitoring) software apps ke roop mein likhi hoti hain.
- **Northbound APIs:** Applications aur SDN Controller ke beech baat karne ka REST API bridge.
- **Control Plane (SDN Controller):** Network ka centralized dimaag jo pure network ka map rakhta hai aur optimal packet paths decide karta hai.
- **Southbound APIs (OpenFlow):** Controller aur hardware switches ke beech ka standard protocol jisse controller switches mein flow-rules push karta hai.
- **Data Plane:** Dumb but ultra-fast switches jo bas flow table dekh kar packets forward karte hain.

#### 3. Advantages of SDN
1. **Centralized Management:** Ek single dashboard se poore data center ka network configure kar sakte hain.
2. **Programmability & Automation:** Python/REST APIs se network rules automate ho jaate hain (no manual box-by-box CLI).
3. **Hardware Independence (No Vendor Lock-in):** Saste generic white-box switches bhi use kiye ja sakte hain.
4. **Dynamic Load Balancing & Security:** Traffic spike par route turant change ho sakta hai aur suspicious traffic ko centrally block kiya ja sakta hai.

---

### Q.4 B) Explain the concept of hypervisor in details with their types and example systems. List the benefits of virtualization. (6 Marks)

#### 1. Concept of Hypervisor (Virtual Machine Monitor - VMM)
**Hypervisor** ek lightweight software/firmware layer hai jo ek physical host machine par **multiple isolated Virtual Machines (VMs)** create, run, aur manage karne ki capability deti hai. Yeh physical CPU, RAM, disk, aur network ko virtualize karke har Guest OS ko aisa feel karati hai jaise uske paas apna dedicated hardware ho.

#### 2. Types of Hypervisors

| Feature | Type-1 Hypervisor (Bare-Metal) | Type-2 Hypervisor (Hosted) |
| :--- | :--- | :--- |
| **Architecture** | Direct physical hardware par install hota hai (no Host OS). | Pehle Host OS (Windows/Linux) hota hai, uske upar as an app chalta hai. |
| **Performance** | Very High (near-native speed, <2% overhead). | Moderate (Host OS layer ki wajah se extra latency). |
| **Security & Isolation** | Enterprise-grade, highly secure. | Host OS agar crash/hack hua toh VMs bhi affect hoti hain. |
| **Use Case** | Production Data Centers & Public Clouds. | Personal use, Students, Testing & Development. |
| **Examples** | **VMware ESXi, Microsoft Hyper-V, Xen, KVM** | **Oracle VirtualBox, VMware Workstation, Parallels** |

```text
   TYPE-1 (Bare-Metal)                     TYPE-2 (Hosted)
+----------+ +----------+             +----------+ +----------+
| Guest OS | | Guest OS |             | Guest OS | | Guest OS |
|  (VM 1)  | |  (VM 2)  |             |  (VM 1)  | |  (VM 2)  |
+----------+ +----------+             +----------+ +----------+
+-----------------------+             +-----------------------+
|   Type-1 Hypervisor   |             |   Type-2 Hypervisor   |
+-----------------------+             +-----------------------+
|   Physical Hardware   |             | Host OS (Win / Linux) |
+-----------------------+             +-----------------------+
                                      |   Physical Hardware   |
                                      +-----------------------+
```

#### 3. Benefits of Virtualization
1. **Higher Server Utilization:** Server utilization 10–15% se badhkar **70–80%+** ho jati hai (ek hi server par 10 VMs).
2. **Cost & Energy Savings:** Kam physical servers chahiye → kam bijli, kam cooling, kam space.
3. **Fault Isolation:** Ek VM crash ya virus-infected ho jaye toh doosri VMs safe rehti hain.
4. **Rapid Provisioning & Snapshots:** Minutes mein naya VM clone ho jata hai aur live migration/backup aasan hota hai.
5. **OS Flexibility:** Ek hi machine par Linux aur Windows saath-saath chal sakte hain.

---

### Q.4 C) What is software defined storage? What are some examples of it? How does it work as compared to regular storage? (6 Marks)

#### 1. What is Software-Defined Storage (SDS)?
**Software-Defined Storage (SDS)** ek storage architecture hai jo **storage management software (control logic)** ko **physical storage hardware** se alag (**decouple**) kar deta hai. Isme mehenge proprietary storage boxes (SAN/NAS appliances) ki jagah ordinary commodity disks/servers ko software ke through jod kar ek single, flexible, scalable storage pool bana diya jata hai.

#### 2. Examples of SDS
- **Ceph** (Open-source unified Object, Block, aur File SDS — OpenStack mein bohot use hota hai)
- **VMware vSAN**
- **Red Hat GlusterFS**
- **MinIO** (High-performance S3-compatible object storage)
- **OpenStack Swift / Cinder**

#### 3. How SDS Works vs Regular (Traditional) Storage

| Parameter | Regular / Traditional Storage (SAN / NAS) | Software-Defined Storage (SDS) |
| :--- | :--- | :--- |
| **Hardware Dependency** | Tightly coupled — sirf usi vendor ke proprietary hardware par chalta hai. | Hardware-agnostic — kisi bhi standard commodity server/disk (HDD/SSD) par chalta hai. |
| **Scalability** | Fixed capacity; full hone par naya mehenga controller box kharidna padta hai. | Horizontally scalable; bas saste servers/disks add karte jao, pool badhta jayega. |
| **Intelligence / Control** | Storage controller hardware ke andar fixed hoti hai. | Software layer mein hoti hai (automated tiering, deduplication, snapshots, replication). |
| **Cost** | High CapEx aur vendor lock-in. | Low cost (commodity hardware) aur zero vendor lock-in. |
| **Automation** | Manual LUN/volume setup. | Policy-driven & API-automated (cloud & Kubernetes ke saath easy integration). |

---

## 📝 Q.5 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.5 A) Explain the concept of a cloud storage service level agreement (SLA). State the primary types of cloud storage. How do cloud storage providers ensure data durability? (6 Marks)

#### 1. Cloud Storage Service Level Agreement (SLA)
**SLA** cloud provider aur customer ke beech ek **legal contract** hota hai jo storage service ki guaranteed quality define karta hai. Agar provider yeh guarantee todta hai toh customer ko **service credits/refund** milta hai.
- **Key SLA Metrics:**
  - **Availability / Uptime:** Service kitne percent time online rahegi (e.g., **99.9% ya 99.99%**).
  - **Durability:** Data permanently lose na hone ki guarantee (e.g., AWS S3 deta hai **99.999999999% — 11 9s** durability).
  - **Latency & Throughput:** Data read/write karne ki speed.
  - **Security & Compliance:** Encryption, access control, aur breach penalty terms.

#### 2. Primary Types of Cloud Storage
1. **Object Storage:** Data ko objects (Data + Metadata + Unique Key) ke form mein flat namespace mein store karta hai; HTTP REST APIs se access hota hai. *(Best for: images, videos, backups — e.g., AWS S3, Azure Blob)*
2. **Block Storage:** Storage ko fixed-size blocks mein tod kar virtual hard disk ki tarah VM se attach karta hai; ultra-low latency hoti hai. *(Best for: OS boot disks, databases — e.g., AWS EBS)*
3. **File Storage:** Traditional hierarchical folders/directories (NFS/SMB) deta hai jise multiple VMs ek saath share kar sakein. *(Best for: shared home directories, content management — e.g., AWS EFS, Azure Files)*

#### 3. How Providers Ensure Data Durability
1. **Multi-AZ Replication:** Ek hi data ki multiple copies kam se kam **3 geographically separated Availability Zones (AZs)** mein rakhi jaati hain — ek data center mein aag lagne par bhi data safe rehta hai.
2. **Erasure Coding:** Data ko chote fragments + parity bits mein tod kar alag-alag disks/nodes par rakhte hain; agar kuch disks kharab ho jayein toh data mathematically reconstruct ho jata hai.
3. **Checksums & Self-Healing (Bit-rot Protection):** Continuous background CRC/MD5 checksum checks chalte rehte hain; agar koi block corrupt mile toh healthy copy se turant repair kar diya jata hai.
4. **Versioning & Object Lock (WORM):** Accidental delete ya ransomware se bachne ke liye purane versions aur immutable locks rakhe jaate hain.

---

### Q.5 B) What are the main types of cloud databases? What does a consumer gain when opting to utilize a virtual machine and set up a database on it? (6 Marks)

#### 1. Main Types of Cloud Databases
1. **Relational / SQL Databases (RDBMS):** Structured tables (rows & columns), ACID transactions aur SQL queries support karte hain. *(Examples: AWS RDS, Azure SQL Database, Google Cloud SQL)*
2. **NoSQL Databases:** Unstructured/semi-structured data aur massive horizontal scaling ke liye:
   - *Document DB:* MongoDB Atlas, Firestore
   - *Key-Value DB:* Amazon DynamoDB, Redis
   - *Columnar / Wide-Column:* Apache Cassandra, Google Bigtable
3. **Cloud Data Warehouses (OLAP):** Massive analytics aur BI queries ke liye. *(Examples: Google BigQuery, Amazon Redshift, Snowflake)*
4. **In-Memory Databases:** Microsecond caching aur session storage ke liye. *(Examples: AWS ElastiCache, Redis Cloud)*

#### 2. What Does a Consumer Gain by Setting Up a Database on a Virtual Machine (Self-Hosted on IaaS)?
Managed DBaaS ki jagah agar user ek **VM (e.g., EC2)** lekar khud DB install kare, toh use yeh **5 fayde** milte hain:
1. **Full OS & Root-Level Control:** User ko OS, filesystem, kernel parameters, aur DB config par 100% control milta hai (DBaaS mein superuser/OS access nahi milta).
2. **Custom Versions, Plugins & Extensions:** Koi bhi specific ya legacy DB version, custom third-party extensions, ya modified database engine run kar sakte hain jo managed DBaaS support nahi karta.
3. **Performance & Storage Tuning:** RAID configurations, custom disk IOPS, memory allocation, aur buffer sizes ko apni workload ke hisab se fine-tune kar sakte hain.
4. **No Vendor Lock-In & Easy Portability:** Same VM image/DB backup kisi doosre cloud ya on-premise server par aasani se migrate ho sakta hai.
5. **Custom Compliance & Cost Control (Predictable workloads):** Strict regulatory auditing agents OS par install kar sakte hain, aur heavy workloads par reserved VMs ke saath license cost optimize kar sakte hain. *(Trade-off: Patching, backups, aur failover khud manage karna padta hai.)*

---

### Q.5 C) Describe the concept of MongoDB. What are the benefits of using MongoDB? Also list the advantages of MongoDB. (6 Marks)

#### 1. Concept of MongoDB
**MongoDB** ek popular **open-source, NoSQL, Document-Oriented Database** hai jo data ko traditional SQL tables (rows/columns) ke bajaye **flexible JSON-like documents** (specifically **BSON — Binary JSON**) ke form mein store karta hai.
- **SQL vs MongoDB Mapping:**
  - Table → **Collection**
  - Row / Record → **Document** (`{ "name": "Ali", "sem": 7, "skills": ["AWS", "Docker"] }`)
  - Column → **Field** (Key-Value pair)
- **Core Architecture Features:**
  - **Schema-less / Dynamic Schema:** Ek hi collection ke alag-alag documents mein alag fields ho sakte hain.
  - **Replica Sets:** High availability ke liye 1 Primary + multiple Secondary nodes; Primary fail hone par auto-election se Secondary turant Primary ban jata hai.
  - **Sharding:** Data ko multiple servers (shards) par distribute karke horizontal scaling deta hai.

#### 2. Benefits of Using MongoDB
1. **Agile & Fast Development:** App ke data format change hone par SQL ki tarah `ALTER TABLE` schema migrations nahi karni padti.
2. **Natural Fit for Modern Apps:** JavaScript, Python, Java, REST APIs JSON use karte hain, toh data seedha object se DB mein map ho jata hai (no complex ORM/JOINs).
3. **Handles Unstructured & Semi-Structured Data:** E-commerce catalogs, IoT telemetry, logs, aur user profiles ke liye best hai.
4. **Cloud-Ready (MongoDB Atlas):** Fully managed DBaaS ke roop mein AWS/Azure/GCP par chalta hai.

#### 3. Advantages of MongoDB (Key Technical Strengths)
1. **High Performance:** Embedded documents ki wajah se complex SQL JOINs kam hote hain → fast read/write.
2. **Horizontal Scalability (Sharding):** Tera/Petabytes data ko saste servers mein split karke scale kar sakte hain.
3. **High Availability (Replica Sets):** Built-in automatic failover aur data redundancy.
4. **Rich Query Language & Indexing:** Aggregation pipelines, geospatial queries, aur secondary indexes sab support karta hai.
5. **Cross-Platform & Open-Source:** Linux, Windows, macOS aur sabhi clouds par free community edition available hai.

---

## 📝 Q.6 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.6 A) Explain the concept of Cloud object storage with its architecture and examples. How to avoid losing the Metadata from the data? (6 Marks)

#### 1. Concept of Cloud Object Storage
**Cloud Object Storage** ek storage architecture hai jo unstructured data (images, videos, logs, backups) ko folders/files ke bajaye discrete units called **Objects** ke roop mein ek **flat address space (flat namespace)** mein store karta hai.
- Har **Object** ke 3 parts hote hain:
  1. **Data (Payload):** Actual binary bytes (e.g., `photo.jpg`).
  2. **Unique Identifier (Key):** Globally unique ID/URL jisse object fetch hota hai.
  3. **Metadata:** Data ke baare mein info — size, content-type, creation date, aur custom tags (`author: "kasim"`).
- Access sirf **RESTful HTTP/HTTPS APIs** (`GET`, `PUT`, `DELETE`, `HEAD`) se hota hai.

#### 2. Architecture & Examples
```text
[Client App] --(HTTP PUT/GET + Key)--> [API Gateway / Load Balancer]
                                              |
                         +--------------------+--------------------+
                         |                                         |
                         v                                         v
             [Distributed Metadata Store]              [Storage Nodes Pool]
             (Maps Key -> Object Location              (Actual Data Blocks +
              + Custom/System Metadata)                 Replication across AZs)
```
- **Examples:** **Amazon S3 (Simple Storage Service)**, **Microsoft Azure Blob Storage**, **Google Cloud Storage (GCS)**, **OpenStack Swift**, **Ceph**.

#### 3. How to Avoid Losing Metadata from the Data?
Agar metadata kho jaye toh data meaningless binary bytes ban jata hai (pata hi nahi chalega file kya hai ya kisne banayi!). Metadata loss se bachne ke methods:
1. **Atomic Bundling & Co-Replication:** Metadata ko object ke saath hi bind karke multiple Availability Zones mein replicate karna (taaki ek node fail hone par metadata bhi recover ho).
2. **Dedicated Fault-Tolerant Metadata Store:** Distributed, consensus-backed metadata databases (e.g., Paxos/Raft) use karna with continuous backups.
3. **Versioning & Immutable Metadata (Object Lock):** Purane metadata versions preserve karna aur WORM (Write-Once-Read-Many) policies lagana taaki koi galti se overwrite ya delete na kare.
4. **Embedded Metadata + Checksums:** Critical metadata ko file headers ke andar embed rakhna (e.g., EXIF/ID3/Parquet headers) aur CRC checksums se integrity verify karna.
5. **Strict IAM Access Control & Cross-Region Replication (CRR):** Sirf authorized users ko `PUT/DELETE` permissions dena aur metadata+objects ko doosre region mein sync rakhna.

---

### Q.6 B) What do you know about AWS S3? Explain the architecture of Amazon S3. (6 Marks)

#### 1. What is AWS S3?
**Amazon S3 (Simple Storage Service)** AWS ki sabse foundational aur famous **Cloud Object Storage** service hai jo internet ke through anytime, anywhere virtually unlimited data store aur retrieve karne ke liye use hoti hai.
- **Core Concepts:**
  - **Bucket:** Top-level container jiska naam globally unique hota hai (jaise ek root folder).
  - **Object:** Bucket ke andar store ki gayi file (0 bytes se **5 TB** tak) = Data + Key + Metadata.
  - **Key:** Bucket ke andar object ka unique identifier/path (e.g., `notes/cloud/unit1.pdf`).
- **Key Features:** **99.999999999% (11 9s) durability**, HTTP/REST access, Static Website Hosting, Versioning, Lifecycle rules, aur multiple storage classes (**S3 Standard**, **Intelligent-Tiering**, **Standard-IA**, **S3 Glacier**).

#### 2. Architecture of Amazon S3
```text
+-----------------------------------------------------------------------+
|  CLIENT / APPLICATIONS (Browser, SDK, CLI)                            |
|  Requests via HTTPS REST APIs (PUT, GET, DELETE, LIST)                |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  1. S3 FRONTEND / API & SECURITY LAYER                                |
|     - Authentication & Authorization (IAM Policies, Bucket Policies)  |
|     - Request Routing & SSL Termination                               |
+-----------------------------------------------------------------------+
                                   |
          +------------------------+------------------------+
          v                                                 v
+-----------------------------------+   +-------------------------------+
| 2. INDEX & METADATA TIER          |   | 3. STORAGE ENGINE & DATA TIER |
| - Maps Bucket + Key -> Physical   |   | - Erasure Coding & Chunking   |
|   Location & Custom Metadata      |   | - Auto-Replication across     |
+-----------------------------------+   |   >= 3 Availability Zones     |
                                        +-------------------------------+
                                           /            |            \
                                          v             v             v
                                     [AZ - 1]       [AZ - 2]       [AZ - 3]
                                     (Disks +       (Disks +       (Disks +
                                      CRC Check)     CRC Check)     CRC Check)
```

#### 3. Architectural Working (Short Exam Points)
1. **API & Security Layer:** Jab user object upload/download karta hai, pehle IAM credentials aur Bucket Policy check hoti hai.
2. **Metadata & Index Layer:** Object ka Key, size, aur storage class index tier mein record hota hai.
3. **Multi-AZ Storage Layer:** Data ko chunks mein tod kar aur erasure coding/replication laga kar **kam se kam 3 physical Availability Zones** ke servers par write kiya jata hai — tabhi user ko `200 OK` milta hai!
4. **Durability Verification:** Background mein continuous checksum audits hote rehte hain jo corrupted data ko automatically heal karte hain.

---

### Q.6 C) What is OpenStack? What are the three main components of OpenStack? State the benefits of using the OpenStack? (6 Marks)

#### 1. What is OpenStack?
**OpenStack** ek **open-source Cloud Operating System (IaaS platform)** hai jo data centers mein compute, storage, aur networking hardware ke bade pools ko control aur manage karta hai — taaki organizations apna khud ka **Private Cloud ya Public Cloud** bana sakein (AWS ka open-source alternative!).

#### 2. Three Main Components of OpenStack
OpenStack modular microservices se bana hai, jisme **3 core pillars** (Compute, Networking, Storage) sabse main hain:
1. **Nova (Compute Service):** OpenStack ka brain — VMs (instances) create, schedule, scale, aur terminate karta hai (Hypervisors jaise KVM, Xen, VMware ke saath kaam karta hai).
2. **Neutron (Networking Service):** Virtual networks, subnets, routers, IP addresses, aur security groups (Software-Defined Networking) manage karta hai taaki VMs aapas mein aur internet se connect ho sakein.
3. **Swift & Cinder (Storage Services):**
   - **Swift (Object Storage):** Unstructured data (backups, media) ko redundant clusters mein store karta hai (AWS S3 jaisa).
   - **Cinder (Block Storage):** VMs ko persistent virtual hard disks attach karta hai (AWS EBS jaisa).
   *(Supporting core components yaad rakhne ke liye: **Keystone** = Identity/Auth, **Glance** = VM Images, **Horizon** = Web Dashboard.)*

```text
               +-----------------------------------+
               |    Horizon (Web Dashboard / CLI)  |
               +-----------------------------------+
                                 |
      +--------------------------+--------------------------+
      |                          |                          |
      v                          v                          v
+-----------+             +-------------+            +--------------+
|   NOVA    |             |   NEUTRON   |            | SWIFT/CINDER |
| (Compute) |             | (Networking)|            |  (Storage)   |
+-----------+             +-------------+            +--------------+
      \                          |                          /
       +-------------------------+-------------------------+
                                 |
                    +-------------------------+
                    |  KEYSTONE (Identity) &  |
                    |  GLANCE (Image Service) |
                    +-------------------------+
```

#### 3. Benefits of Using OpenStack
1. **Open-Source & Zero Licensing Cost:** Free software hai; expensive proprietary cloud licenses se bachat hoti hai.
2. **No Vendor Lock-In:** Kisi ek cloud vendor par dependent nahi rehna padta; kisi bhi standard x86 hardware par chal jata hai.
3. **Full Data Control & Security:** On-premise Private Cloud banne se sensitive banking/govt data company ke andar hi rehta hai.
4. **Modular & Extensible:** Sirf jo components chahiye wahi deploy karo, aur huge open-source community support milta hai.
5. **Hybrid Cloud Ready:** OpenStack APIs AWS/public clouds ke saath integrate hokar hybrid workloads chala sakti hain.

---
---

# 📄 PAPER 2: Supplementary Summer Examination – 2025 (`BTCOE703A_Y20`)
**Date:** 23/07/2025 | **Max Marks:** 60 | **Duration:** 3 Hr.

---

## ✅ Q.1 Objective Type Questions (12 Marks)

| Q.No | Question Summary | Correct Answer | Hinglish Quick Logic |
| :---: | :--- | :--- | :--- |
| **1** | Which is NOT a characteristic of cloud computing? | **c) Localized processing** | NIST ki 5 characteristics hain: On-demand self-service, Broad network access, Resource pooling, Rapid elasticity, Measured service. Localized processing nahi hai. |
| **2** | VMware and Microsoft Hyper-V are examples of which technology? | **b) Virtualization** | Dono leading virtualization / hypervisor platforms hain. |
| **3** | Before moving applications to the cloud, it is essential to: | **b) Understand cloud cost models and software licenses** | Migration se pehle cost analysis aur licensing check karna zaroori hota hai taaki bill shock aur legal issues na aayein. |
| **4** | Which cloud service model provides a complete application or software solution? | **c) SaaS** | Software as a Service complete end-user application provide karta hai. |
| **5** | Which type of cloud deployment is owned and operated by a single organization exclusively? | **d) Private Cloud** | Single organization ke liye dedicated cloud = Private Cloud. |
| **6** | Capability to dynamically handle increased load by adding resources? | **b) Scalability** | Load badhne par resources add karke handle karne ki capacity = Scalability. |
| **7** | Disaster Recovery Planning in cloud computing primarily addresses: | **b) Cloud service downtimes and data losses** | DR ka main goal disaster ke baad service downtime kam karna (RTO) aur data loss rokna (RPO) hai. |
| **8** | Which service involves providing cloud users with complete business logic or business process? | **c) Process as a Service** | Process as a Service (BPaaS) complete business workflow/logic provide karta hai. |
| **9** | The Aneka platform primarily provides which functionalities? | **a) Cloud programming and management tools** | Aneka ek PaaS platform hai jo distributed apps banane ke liye SDK programming models aur cloud management tools deta hai. |
| **10** | Layer responsible for managing resources in Aneka platform? | **c) Fabric Services Layer** | Fabric Services (Profiling, Dynamic Provisioning, Resource Reservation) Aneka mein infrastructure resources manage karti hain. |
| **11** | Amazon EC2 primarily falls under which category of cloud services? | **b) Compute services** | EC2 = Elastic Compute Cloud (virtual compute servers provide karta hai). |
| **12** | Which cloud platform uses SQL Azure for cloud-based database management? | **c) Microsoft Azure** | SQL Azure Microsoft Azure ka cloud relational database service hai. |

---

## 📝 Q.2 Solve the following (12 Marks)

### Q.2 A) Explain the characteristics and benefits of cloud computing. How does cloud computing differ from traditional computing paradigms? (6 Marks)

#### 1. Five Essential Characteristics of Cloud Computing (NIST)
1. **On-Demand Self-Service:** User bina kisi human admin ko call kiye web portal se khud VMs/storage turant le sakta hai.
2. **Broad Network Access:** Services internet par laptop, mobile, tablet kisi bhi device se access ho sakti hain.
3. **Resource Pooling (Multi-Tenancy):** Provider ke compute/storage resources ek pool mein rehte hain aur multiple customers (tenants) dynamically share karte hain.
4. **Rapid Elasticity:** Traffic aane par resources seconds mein scale up aur traffic kam hone par scale down ho jaate hain (unlimited lagta hai).
5. **Measured Service (Pay-per-use):** Bijli ke meter ki tarah har GB storage aur CPU-hour track hota hai aur utne ka hi bill aata hai.

#### 2. Key Benefits of Cloud Computing
- **Cost Savings (CapEx → OpEx):** Hardware kharidne ka bada upfront kharcha nahi; sirf monthly usage pay karo.
- **High Speed & Agility:** Naye servers 6 weeks ke bajaye 2 minutes mein ready ho jaate hain.
- **Global Reach & Reliability:** Duniya ke kisi bhi region mein deploy karo + built-in backups aur high availability.
- **Zero Maintenance Overhead:** Hardware repair, cooling, aur OS/security patching provider dekhta hai.

#### 3. Cloud Computing vs Traditional Computing Paradigms

| Feature | Traditional Computing (On-Premise) | Cloud Computing |
| :--- | :--- | :--- |
| **Cost Model** | **CapEx** (Upfront servers, software, AC, space kharidna). | **OpEx** (Pay-as-you-go; sirf jitna use kiya utna bill). |
| **Scalability** | Slow & Manual (naya hardware order aur setup karne mein weeks lagte hain). | Rapid & Automatic (minutes/seconds mein auto-scaling). |
| **Resource Utilization** | Low (~15–20%; peak load ke liye extra servers idle pade rehte hain). | High (~70–85%; multi-tenant resource pooling). |
| **Maintenance** | Customer ki IT team hardware, OS, power sab manage karti hai. | Cloud Provider hardware & infra manage karta hai. |
| **Accessibility** | Mostly office LAN / VPN tak limited. | Ubiquitous — anywhere over the Internet. |

---

### Q.2 B) Describe virtualization and its characteristics. Discuss the taxonomy of virtualization techniques. (6 Marks)

#### 1. Concept & Characteristics of Virtualization
**Virtualization** woh core technology hai jo physical hardware (CPU, RAM, Storage, Network) par ek abstraction layer (Hypervisor) bana kar ek single machine par multiple isolated virtual environments (**VMs / Containers**) chalati hai.
- **4 Key Characteristics:**
  1. **Partitioning:** Ek physical server ko multiple VMs mein divide karke alag-alag OS chalana.
  2. **Isolation:** Ek VM mein crash ya virus aaye toh doosri VMs completely safe aur isolated rehti hain.
  3. **Encapsulation:** Puri VM (OS + Apps + Config) kuch files ke roop mein save hoti hai — ek file ki tarah copy, clone, aur move kar sakte hain.
  4. **Hardware Independence:** VM kisi bhi physical server par bina change kiye run ho sakti hai.

#### 2. Taxonomy of Virtualization Techniques
```text
                         VIRTUALIZATION TAXONOMY
                                    |
       +----------------------------+----------------------------+
       |                                                         |
[1. Execution / Server Virtualization]              [2. Other Resource Virtualization]
       |                                             |- Storage Virtualization (SAN, SDS, RAID)
       |-- Full Virtualization (VMware ESXi)         |- Network Virtualization (VLAN, SDN, NFV)
       |-- Para-Virtualization (Xen)                 |- Application Virtualization (JVM, Wine)
       |-- Hardware-Assisted (Intel VT-x / AMD-V)    |- Desktop Virtualization (VDI - Citrix)
       |-- OS-Level / Containers (Docker, LXC)
```

1. **Full Virtualization:** Hypervisor poore hardware ko simulate karta hai (binary translation); Guest OS ko pata bhi nahi chalta ki woh VM hai (no OS modification needed). *Examples: VMware ESXi, VirtualBox.*
2. **Para-Virtualization:** Guest OS ko thoda modify kiya jata hai taaki woh direct **hypercalls** ke through hypervisor se fast baat kar sake. *Example: Xen.*
3. **Hardware-Assisted Virtualization:** CPU khud virtualization instructions deta hai (**Intel VT-x, AMD-V**), jisse binary translation ki slowness khatam ho jati hai. *Example: KVM, Hyper-V.*
4. **OS-Level Virtualization (Containers):** Yahan har container apna alag OS nahi chalata, balki **Host OS ka kernel share karta hai** (using Linux namespaces & cgroups). Startup <1 second! *Examples: Docker, LXC.*
5. **Storage, Network, Desktop & Application Virtualization:**
   - *Storage:* Multiple physical disks ko ek logical pool banana (vSAN, Ceph).
   - *Network:* Physical cables ke upar virtual networks/VLANs banana (SDN, Open vSwitch).
   - *Desktop (VDI):* Server par chal raha desktop remote screen par stream karna.
   - *Application:* App ko OS se isolate karke chalana (JVM, Dockerized apps).

---

## 📝 Q.3 Solve the following (12 Marks)

### Q.3 A) Illustrate and describe the cloud computing reference model with suitable diagrams. (6 Marks)

> 💡 **Exam Tip:** DBATU syllabus mein **NIST Cloud Computing Reference Architecture** (5 Actors) aur **Layered Cloud Reference Model (Buyya)** dono padhaye jaate hain. Dono ka crisp summary + diagram neeche hai — NIST wala main diagram bana kar Buyya ka 4-layer stack bhi likh doge toh full marks milenge!

#### 1. NIST Cloud Computing Reference Model (5 Major Actors)
```text
+--------------------+          +------------------------------------------------+
|   CLOUD AUDITOR    |          |                 CLOUD PROVIDER                 |
| (Security, Privacy,|          |  +------------------------------------------+  |
|  Performance Audit)|          |  | Service Orchestration: SaaS | PaaS | IaaS |  |
+--------------------+          |  +------------------------------------------+  |
          |                     |  | Cloud Service Mgmt (Provisioning, Billing) |  |
          v                     |  +------------------------------------------+  |
+--------------------+   SLAs   |  | Security & Privacy                        |  |
|   CLOUD CONSUMER   |<-------->|  +------------------------------------------+  |
+--------------------+          +------------------------------------------------+
          ^                                     ^                        ^
          |                                     |                        |
          +--------> [ CLOUD BROKER ] ----------+                        |
          |          (Intermediation, Aggregation, Arbitrage)            |
          +----------------> [ CLOUD CARRIER ] <-------------------------+
                             (Network Connectivity / Telecom / Fiber)
```

- **1. Cloud Consumer:** Woh person ya company jo Cloud Provider ki services (IaaS/PaaS/SaaS) use aur pay karti hai.
- **2. Cloud Provider:** Woh organization jo services deliver karti hai (AWS, Azure, GCP). Iske andar:
  - *Service Orchestration:* Physical resources → Virtualization → IaaS/PaaS/SaaS stack.
  - *Cloud Service Management:* Business support (billing, contracts), provisioning, portability.
  - *Security & Privacy:* Access control, encryption, compliance.
- **3. Cloud Auditor:** Independent third-party jo cloud ke security controls, privacy, aur SLA performance ka audit karti hai.
- **4. Cloud Broker:** Consumer aur Provider ke beech middleman jo multiple clouds se best deal laata hai (Service Intermediation, Aggregation, Arbitrage).
- **5. Cloud Carrier:** Network connectivity dene wala mediator (ISPs, Telecom companies) jo data ko consumer aur provider ke beech transport karta hai.

#### 2. Quick Layered Reference Stack (Buyya's Model)
- **SaaS Layer:** End-user apps (CRM, Email, ERP)
- **PaaS Layer:** Development platforms & runtimes (GAE, Aneka)
- **IaaS Layer:** Virtualized compute, storage, network (EC2, S3)
- **Physical / Infrastructure Layer:** Data center hardware, servers, switches

---

### Q.3 B) Explain the importance of scalability and fault tolerance in cloud computing. How do these aspects enhance cloud reliability? (6 Marks)

#### 1. Importance of Scalability
**Scalability** ka matlab hai system ki capability ki jab workload (users/traffic) badhe ya ghate, toh system apne resources (CPU, RAM, servers) ko dynamically adjust karke performance maintain rakhe.
- **Horizontal Scaling (Scale-Out):** Load badhne par naye servers/VMs add karna behind a Load Balancer (infinite scale, zero downtime).
- **Vertical Scaling (Scale-Up):** Existing server ki CPU/RAM badhana (hardware limit hoti hai, reboot lag sakta hai).
- **Importance:**
  - Peak traffic (e.g., exam result day ya festive sale) par website slow ya crash nahi hoti.
  - Off-peak hours mein extra servers band karke paisa bachta hai (**Elasticity**).

#### 2. Importance of Fault Tolerance
**Fault Tolerance** ka matlab hai ki agar system ka koi hardware component, server, ya pura data center fail bhi ho jaye, tab bhi application **bina data loss aur bina rukawat ke chalti rahe**.
- **Key Mechanisms:**
  - **Redundancy (N+1):** Har critical component ki backup copy active rakhna.
  - **Replication & Multi-AZ Deployment:** Data aur app instances multiple Availability Zones mein chalana.
  - **Health Checks & Auto-Failover:** Load balancer continuous heartbeat check karta hai; failed server ko turant traffic se hata kar healthy server par bhej deta hai.

#### 3. How Both Enhance Cloud Reliability
**Reliability** = System ka har haal mein promised SLA ke hisab se sahi aur continuous kaam karna.
- **Scalability prevents Overload Failures:** Traffic spike aane par queues full nahi hoti, timeouts nahi hote, aur response time stable rehta hai.
- **Fault Tolerance eliminates Single Points of Failure (SPOF):** Server crash, disk failure, ya network cut hone par bhi user ko downtime feel nahi hota.
- **Combined Impact:** Jab **Auto-Scaling + Fault Tolerance** saath kaam karte hain (jaise failed VM ko auto-replace karna + load badhne par naye VMs add karna), tab **High Availability (99.99%+)** aur **Zero Data Loss** achieve hota hai — yahi true cloud reliability hai!

---

## 📝 Q.4 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.4 A) Discuss the following cloud services with suitable examples: a) Storage as a Service  b) Database as a Service. (6 Marks)

#### a) Storage as a Service (STaaS)
- **Concept:** STaaS ek cloud model hai jahan provider users/companies ko internet ke through **scalable disk space aur data storage** rent par deta hai on a pay-per-GB basis — bina khud ke expensive SAN/NAS servers kharide.
- **Features:** Virtually unlimited capacity, high durability (multi-AZ replication), anywhere access via REST APIs/sync apps, automated backups & archival tiers.
- **Use Cases:** File backups, disaster recovery, video/image hosting, big data lakes.
- **Examples:** **Amazon S3**, **Google Cloud Storage**, **Microsoft Azure Blob Storage**, **Google Drive / Dropbox** (consumer STaaS).

#### b) Database as a Service (DBaaS)
- **Concept:** DBaaS ek managed cloud service hai jahan provider **ready-to-use database infrastructure** deta hai aur saari heavy DBA tasks — jaise installation, OS/DB patching, automated backups, replication, aur scaling — khud handle karta hai.
- **Features:** API/Console se minutes mein DB launch, Multi-AZ automatic failover, point-in-time recovery, built-in monitoring, aur encryption.
- **Use Cases:** Web & mobile app backends, e-commerce transactions, real-time analytics.
- **Examples:** **Amazon RDS** (MySQL/PostgreSQL), **Amazon DynamoDB** (NoSQL), **Microsoft Azure SQL Database**, **MongoDB Atlas**, **Google Cloud Firestore**.

---

### Q.4 B) What is Disaster Recovery in cloud computing? Explain the disaster recovery planning process and disaster management strategies. (6 Marks)

#### 1. What is Cloud Disaster Recovery (DR)?
**Disaster Recovery (DR)** un architectural policies, automated backups, aur failover procedures ka set hai jo kisi major disaster — jaise natural calamity, power outage, hardware crash, ya ransomware attack — ke baad IT systems aur data ko **jaldi se jaldi normal state mein wapas laata hai**.
- **2 Golden DR Metrics:**
  - **RPO (Recovery Point Objective):** Disaster ke baad max kitna purana data lose karna acceptable hai (e.g., last 15 mins ka data).
  - **RTO (Recovery Time Objective):** Disaster ke baad max kitni der mein system wapas online aana chahiye (e.g., 10 mins).

#### 2. Disaster Recovery Planning Process (6 Steps)
1. **Business Impact Analysis (BIA):** Kaunse apps sabse critical hain aur unke band hone se kitna nuksaan hoga, yeh identify karna.
2. **Risk Assessment:** Potential threats (flood, cyberattack, region outage) analyze karna.
3. **Define RPO & RTO Targets:** Har application ke liye RPO aur RTO fix karna.
4. **Select DR Strategy & Cloud Architecture:** Budget aur RPO/RTO ke hisab se recovery tier choose karna.
5. **Implement & Automate Failover:** Backups, cross-region replication, aur DNS auto-routing configure karna.
6. **Regular Testing & Drills:** Time-to-time mock disaster drills karke verify karna ki recovery sach mein kaam karti hai ya nahi.

#### 3. Cloud Disaster Management Strategies (Low Cost → Zero Downtime)
```text
Cost ($)   :  [$] Backup & Restore --> [$$] Pilot Light --> [$$$] Warm Standby --> [$$$$] Multi-Site Active-Active
RTO / RPO  :  Hours to Days            Tens of Minutes      Minutes                Near-Zero (Seconds)
```
1. **Backup & Restore:** Data aur VM snapshots regularly cloud object storage (S3/Glacier) mein backup hote hain; disaster aane par servers scratch se rebuild hote hain. *(Sabse sasta, par high RTO/RPO.)*
2. **Pilot Light:** Sirf core database live replicate hota rehta hai; compute servers band (dormant) rehte hain aur disaster ke time turant boot kar diye jaate hain. *(Cost-effective balance.)*
3. **Warm Standby:** Doosre region mein production ka ek chota (scaled-down) version hamesha running rehta hai; disaster par bas use scale-up karke traffic shift kar dete hain. *(Fast recovery: minutes.)*
4. **Multi-Site Active-Active:** Do ya zyada regions mein full production systems ek saath live traffic handle karte hain; ek region down ho toh DNS traffic turant doosre par bhej deta hai. *(Near-zero downtime, par highest cost.)*

---

### Q.4 C) Define "Cloud Capacity Planning" and discuss how organizations can effectively scale their cloud infrastructure. (6 Marks)

#### 1. Definition of Cloud Capacity Planning
**Cloud Capacity Planning** woh systematic process hai jisme ek organization apni applications ke future workload ko **forecast, estimate, aur calculate** karti hai taaki **sahi time par sahi amount of compute, storage, aur network resources** available rahein — minimum cost mein aur bina SLA tode.
- **Goal:** Na **Over-provisioning** ho (extra idle resources par paisa barbaad), aur na **Under-provisioning** ho (resources kam padne se app crash aur customer loss).
- **Load-Performance Curve (Knee Point):** Jaise load badhta hai, response time pehle normal rehta hai, phir ek **Knee Point** ke baad resource contention shuru hoti hai aur latency exponentially shoot up kar jaati hai (thrashing/timeouts). Capacity planning system ko is knee point se pehle hi scale kar deti hai.

#### 2. How Organizations Can Effectively Scale Cloud Infrastructure
1. **Baseline Monitoring & Demand Forecasting:** CPU, memory, disk I/O, aur request latency metrics (CloudWatch/Azure Monitor) track karke seasonal spikes (sales, exams) predict karna.
2. **Automated Scaling (Auto-Scaling Groups):** Threshold rules set karna (e.g., *"Agar average CPU > 70% for 3 mins, toh 2 naye instances add karo; < 30% par remove karo"*).
3. **Choose Right Scaling Type:**
   - Web/Stateless apps ke liye **Horizontal Scaling (Scale-Out)** + **Load Balancers** use karo.
   - Monolithic DBs ke liye **Vertical Scaling (Scale-Up)** ya Read-Replicas use karo.
4. **Use Caching & CDNs:** Redis/Memcache aur CloudFront use karne se database aur backend servers par load 60–80% kam ho jata hai.
5. **Right-Sizing & Cost Optimization:** Over-sized VMs ko smaller types par shift karna, steady workloads ke liye **Reserved Instances**, aur batch jobs ke liye saste **Spot Instances** use karna.

---

## 📝 Q.5 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.5 A) Describe the Aneka framework, mentioning its primary components and their roles. (6 Marks)

#### 1. Overview of Aneka Framework
**Aneka** (developed by Manjrasoft / Prof. Rajkumar Buyya) ek **.NET-based Cloud Application Platform (PaaS)** hai jo developers ko distributed cloud applications banane, deploy karne, aur heterogeneous resources (office PCs, clusters, aur public clouds jaise AWS/Azure) par manage karne ki suvidha deta hai.

#### 2. Aneka Three-Tier Framework Architecture Diagram
```text
+-----------------------------------------------------------------------+
|  1. APPLICATION LAYER                                                 |
|     - User Apps (Scientific, Financial, Engineering)                  |
|     - SDK Programming Models: Task Model | Thread Model | MapReduce   |
|     - Management Tools (Aneka Design Explorer / Monitoring Console)   |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  2. MIDDLEWARE LAYER: ANEKA CONTAINER (Master & Worker Nodes)         |
|  +-----------------------------------------------------------------+  |
|  | Execution Services : Task, Thread, MapReduce Engines, Scheduler |  |
|  | Foundation Services: Storage, Accounting/Billing, Security      |  |
|  | Fabric Services    : Hardware Profiling, Dynamic Provisioning,  |  |
|  |                      Resource Reservation                       |  |
|  +-----------------------------------------------------------------+  |
|  | Platform Abstraction Layer (PAL) [Windows .NET / Linux Mono]    |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  3. INFRASTRUCTURE LAYER                                              |
|     [Desktop PCs]    [Private Server Clusters]    [AWS EC2 / Azure]   |
+-----------------------------------------------------------------------+
```

#### 3. Primary Components & Their Roles
1. **Aneka Container:** Har node par chalne wala modular runtime host jo XML (`aneka.config`) ke through services manage karta hai (Master node scheduling/billing sambhalta hai; Worker nodes tasks execute karte hain).
2. **Platform Abstraction Layer (PAL):** Container aur host OS ke beech ka bridge. Yeh Aneka ko OS-independent banata hai (Windows `.NET` aur Linux/macOS `Mono` dono par same chalta hai) aur CPU/RAM usage metrics collect karta hai.
3. **Fabric Services (Resource Management):**
   - *Profiling Service:* Node ka CPU, RAM, network load monitor karta hai.
   - *Dynamic Provisioning:* Load badhne par AWS EC2/hypervisors se naye VMs automatically launch/stop karta hai.
   - *Resource Reservation:* Important deadlines wale jobs ke liye slots pehle se reserve karta hai.
4. **Foundation Services (Core System Services):**
   - *Storage Management:* Input/output data files nodes par transfer aur manage karta hai.
   - *Accounting & Billing:* Kis user ne kitna CPU time aur resource use kiya, uska bill track karta hai.
   - *Security & Membership:* Authentication, authorization, aur node heartbeats handle karta hai.
5. **Execution Services (Application Execution):**
   - *Scheduling Service:* FIFO, priority, ya deadline/QoS-based algorithms se jobs allocate karta hai.
   - *Execution Engines:* **Task**, **Distributed Thread**, aur **MapReduce** jobs ko run karte hain.

---

### Q.5 B) Explain the difference between Private, Public, and Hybrid cloud deployment modes in Aneka with suitable use cases. (6 Marks)

Aneka ki sabse badi power hai ki same application code ko bina badle teenon deployment modes mein run kiya ja sakta hai:

| Parameter | Private Cloud Mode | Public Cloud Mode | Hybrid Cloud Mode |
| :--- | :--- | :--- | :--- |
| **Infrastructure Used** | Organization ke internal LAN ke idle Desktop PCs, lab machines, ya on-premise servers. | External CSP ke virtual resources (e.g., **AWS EC2, Microsoft Azure VMs**). | Internal Private Cloud + On-demand Public Cloud resources saath mein. |
| **Provisioning** | Static / Local nodes (Dynamic Provisioning off ya local hypervisor par). | Dynamic Provisioning Service directly AWS/Azure APIs se VMs rent karti hai. | Base load local PCs par chalta hai; overflow hone par public VMs spin-up hoti hain (**Cloud Bursting**). |
| **Cost** | Zero extra rental cost (existing hardware utilize hota hai). | Pure Pay-as-you-go (per VM-hour billing). | Balanced cost — sirf peak spike ke time public cloud ka bill aata hai. |
| **Security & Control** | Maximum data privacy (data LAN se bahar nahi jata). | Provider security perimeter par dependent. | Sensitive data private par, heavy compute tasks public cloud par. |
| **Suitable Use Case** | **University Research Lab / Hospital:** Confidential medical images ya student simulations ko raat mein college ke 100 idle lab PCs par run karna. | **Startup / Short-term Rendering:** Ek animation studio jiske paas khud ke servers nahi hain, woh 2 din ke liye 50 AWS EC2 nodes par 3D movie render karta hai. | **Financial Firm / E-commerce:** Daily risk calculations internal servers par chalte hain, par month-end peak par **Cloud Bursting** se AWS EC2 par extra tasks bhej diye jaate hain. |

---

### Q.5 C) Discuss the Aneka Software Development Kit (SDK) and explain how Aneka facilitates cloud programming and management. (6 Marks)

#### 1. Aneka Software Development Kit (SDK)
**Aneka SDK** developers ko high-level `.NET` APIs aur libraries deta hai jisse woh bina networking, threading sockets, ya server management ka low-level code likhe distributed cloud applications bana sakte hain.

#### 2. How Aneka Facilitates Cloud Programming (3 Programming Models)
SDK developer ko workload ke hisab se **3 ready-made abstractions** deta hai:
1. **Task Programming Model:** Jab kaam independent chote tasks mein toot sake (e.g., parameter sweep, image rendering). Developer bas `AnekaTask` define karta hai; Aneka sabko alag nodes par distribute karke results laata hai.
2. **Thread Programming Model:** Traditional multi-threaded apps ko ek single PC se nikal kar poore cloud cluster par chalana. `AnekaThread` bilkul standard C# `System.Threading.Thread` jaisa dikhta hai, par threads alag-alag cloud machines par run hote hain!
3. **MapReduce Programming Model:** Big Data processing ke liye (Google MapReduce / Hadoop jaisa). Developer sirf `Map()` aur `Reduce()` functions likhta hai; Aneka data distribution, shuffling, aur fault tolerance khud handle karta hai.

#### 3. How Aneka Facilitates Cloud Management
1. **Aneka Management Studio / Design Explorer (GUI):** Ek visual dashboard jisse admin bina complex scripts likhe nodes install/start/stop kar sakta hai, containers configure kar sakta hai, aur real-time CPU/job status dekh sakta hai.
2. **QoS / SLA-Based Scheduling:** Admin deadline ya budget policies set kar sakta hai; scheduler automatically decide karta hai ki job local node par chale ya public cloud VM launch ho.
3. **Automated Resource Provisioning & Billing:** Idle resources ko auto-scale down karna, accounting logs rakhna, aur security certificates manage karna sab automated hai.

---

## 📝 Q.6 Solve Any Two of the following (12 Marks) — *(All 3 Solved)*

### Q.6 A) Illustrate how cloud computing is advantageous in scientific applications, specifically focusing on healthcare and geo-sciences. (6 Marks)

#### 1. Why Scientific Applications Need Cloud Computing?
Scientific research mein **Petabytes of data** aur **massive bursty computing power** lagti hai (e.g., simulations, genome sequencing), jo normal university/lab PCs par mahino le leti hai. Cloud deta hai:
- On-demand virtual supercomputing (pay only during experiment).
- Unlimited elastic storage for massive datasets.
- Global data sharing & collaboration among researchers.

#### 2. Cloud Computing in Healthcare
- **Remote ECG & Patient Monitoring (4-Tier Architecture):**
  1. *Biosensor:* Patient ke heart ka ECG signal capture karta hai.
  2. *Mobile Gateway:* Smartphone Bluetooth se data lekar 4G/5G se cloud ko bhejta hai.
  3. *Cloud Analytics (PaaS - e.g., Aneka/GAE):* Parallel algorithms real-time mein arrhythmia/heart attack patterns detect karte hain.
  4. *Clinical Action:* Doctor ko turant emergency alert milta hai aur EHR (Electronic Health Record) update hota hai.
- **Medical Imaging (DICOM) & Genomics:** MRI/CT scans aur DNA sequencing data ko cloud par store aur AI/ML se fast analyze karna (cancer detection, drug discovery).
- **24x7 EHR Access:** Kahin se bhi patient ki medical history securely access karna.

#### 3. Cloud Computing in Geo-Sciences
- **Satellite Imagery & GIS Processing:** NASA/ISRO ke terabytes satellite images ko parallel cloud clusters (MapReduce/Spark) par process karke deforestation, flood mapping, aur urban planning karna.
- **Climate & Weather Modeling:** Complex atmospheric physics equations ko thousands of cloud VMs par solve karke accurate cyclone/monsoon prediction karna.
- **Seismic & Earthquake Analysis:** Oil/gas exploration aur earthquake wave simulations ke liye burst computing use karna bina permanent supercomputer kharide.

---

### Q.6 B) Describe the architecture, core concepts, and cost model of Google AppEngine. (6 Marks)

#### 1. What is Google App Engine (GAE)?
**Google App Engine** Google Cloud ka fully managed **Platform as a Service (PaaS)** hai jo developers ko Python, Java, Go, Node.js, PHP mein scalable web apps banane aur Google ke global infrastructure par host karne deta hai — bina server/OS manage kiye.

#### 2. GAE Architecture Diagram
```text
 [User HTTP/HTTPS Requests]
             |
             v
 [GAE Frontend / Load Balancer & Routing]
             |
             v
 [Application Runtime Sandboxes] (Python / Java / Go / Node.js — Auto-Scales to Zero!)
    |            |             |              |
    v            v             v              v
[Cloud Datastore] [Memcache]  [Task Queues]  [Cloud Storage / Blobstore]
 (NoSQL DB)       (Fast Cache) (& Cron Jobs)  (Large Files & Media)
```

#### 3. Core Concepts of Google App Engine
1. **Hierarchy:** **Application** → multiple **Services** (microservices jaise `frontend`, `api`) → **Versions** (`v1`, `v2` traffic splitting ke liye) → **Instances** (running containers).
2. **Runtime Sandboxes:** Apps isolated, secure containers mein chalti hain jo OS/hardware ko direct touch nahi kar sakti.
3. **Automatic Scaling & Scale-to-Zero:** Traffic badhne par GAE milliseconds mein naye instances launch karta hai, aur jab koi user na ho toh instances **0 tak scale down** ho jaate hain!
4. **Two Environments:**
   - *Standard Environment:* Pre-configured sandboxes, super-fast scale-to-zero, specific languages.
   - *Flexible Environment:* Docker containers par custom runtimes aur libraries chalane ke liye.
5. **Integrated Services:** Cloud Datastore/Firestore (NoSQL DB), Memcache, Cron jobs, aur Task Queues built-in milte hain.

#### 4. Cost Model of Google App Engine
GAE **Freemium + Pay-as-you-go** model follow karta hai:
- **Free Daily Quota:** Har roz ek generous free tier milta hai (limited instance hours, 1 GB outgoing bandwidth, basic Datastore reads/writes) — chote apps/students ke liye **₹0**!
- **Pay-as-you-go (Beyond Free Quota):** Jab traffic free limit cross kare, toh sirf actual usage ka bill aata hai:
  - **Instance Hours:** Kitne instances kitni der chale (Scale-to-zero ki wajah se idle time ka ₹0 lagta hai).
  - **Outgoing Network Bandwidth (Egress):** Data transfer per GB (incoming traffic free hota hai).
  - **Storage & Managed Services:** Datastore storage/operations aur Cloud Storage usage ke hisab se billing.

---

### Q.6 C) Discuss Microsoft Azure’s cloud platform, emphasizing Azure Core Concepts and SQL Azure services with suitable examples. (6 Marks)

#### 1. Overview of Microsoft Azure
**Microsoft Azure** ek comprehensive public cloud platform hai jo **IaaS, PaaS, aur SaaS** services provide karta hai across global data centers. Developers .NET, Java, Python, Node.js, Linux ya Windows kisi par bhi apps build aur deploy kar sakte hain.

#### 2. Azure Core Concepts
1. **Azure Fabric Controller:** Azure ka "operating system / brain" — jo data centers mein thousands of physical servers ko monitor karta hai, VMs allocate karta hai, health check karta hai, aur failed nodes ko auto-heal karta hai.
2. **Compute Roles / Services:**
   - **Web Role (PaaS):** Web apps aur APIs host karne ke liye (IIS pre-configured).
   - **Worker Role (PaaS):** Background processing tasks (image resizing, emails, data crunching) ke liye.
   - **Azure Virtual Machines (IaaS):** Full OS control wale Windows/Linux VMs.
3. **Azure Storage Services:**
   - **Blob Storage:** Unstructured files (videos, backups, logs).
   - **Table Storage:** Simple NoSQL key-attribute storage.
   - **Queue Storage:** Web Role aur Worker Role ke beech async message passing ke liye.
4. **Azure Service Bus / AppFabric:** Cloud aur on-premise apps ko securely connect karne wala messaging & access control middleware.
5. **Regions & Availability Zones:** High availability aur low latency ke liye globally distributed data center zones.

#### 3. SQL Azure (Azure SQL Database) Services
**SQL Azure** (ab **Azure SQL Database** ke naam se jaana jata hai) Microsoft ka fully managed **Relational Database as a Service (DBaaS)** hai jo Microsoft SQL Server engine par based hai.
- **Key Features:**
  - **Zero Server Admin:** Hardware setup, OS patching, aur SQL upgrades Microsoft khud karta hai.
  - **Built-in High Availability:** Har database ki multiple synchronous replicas store hoti hain; ek server fail hone par automatic failover hota hai (99.99%+ SLA).
  - **Elastic Scaling & Sharding:** Bina downtime ke compute/storage (DTUs/vCores) badha sakte hain.
  - **T-SQL & Familiar Tools:** Existing SQL Server queries, SSMS, aur Entity Framework directly kaam karte hain.
- **Suitable Examples:**
  1. **Web + Worker Role E-Commerce App:** Azure Web Role par shopping site chalti hai, **SQL Azure** mein customer orders aur inventory ACID transactions ke saath store hote hain, aur Queue + Worker Role invoices process karta hai.
  2. **Multi-Tenant SaaS CRM App:** Alag-alag client companies ka relational data **SQL Azure Elastic Pools** mein safely store aur scale hota hai.

---

## 🎯 Last-Minute Exam Night Checklist (5 Min Revision)
- [ ] **NIST 5 Characteristics:** On-demand self-service, Broad network access, Resource pooling, Rapid elasticity, Measured service.
- [ ] **SPI Models:** IaaS (EC2/VMs), PaaS (GAE/Aneka), SaaS (Gmail/M365).
- [ ] **Hypervisors:** Type-1 Bare-Metal (ESXi, Hyper-V, Xen, KVM) vs Type-2 Hosted (VirtualBox, VMware Workstation).
- [ ] **DR Metrics & Strategies:** RPO (data loss limit) vs RTO (downtime limit) | Backup & Restore → Pilot Light → Warm Standby → Multi-Site Active-Active.
- [ ] **Aneka Stack:** Application (Task/Thread/MapReduce) → Container (Execution + Foundation + Fabric + PAL) → Infrastructure (PCs/Clusters/AWS).
- [ ] **OpenStack Trio:** **Nova** (Compute) + **Neutron** (Network) + **Swift/Cinder** (Object/Block Storage).
- [ ] **SDN Planes:** Application → Northbound API → Control Plane (Controller) → Southbound (OpenFlow) → Data Plane (Switches).

**All the best for tomorrow's exam! Diagram zaroor banana aur keywords underline karna — 50+ out of 60 pakke hain!** 🚀
