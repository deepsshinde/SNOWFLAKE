# Snowflake Fundamentals: Introduction, Architecture & Editions

## 1. Introduction to Snowflake

### What is Snowflake?

Snowflake is a cloud-based data platform used for storing, processing, managing and analyzing large amounts of data.

It provides a fully managed service, meaning Snowflake manages most of the underlying infrastructure, maintenance and software updates.

Snowflake runs on major cloud platforms:
- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

### Why do we need Snowflake?

Traditional data warehouses often faced challenges such as:

1. **Infrastructure Management:** Organizations had to manage hardware, servers and database infrastructure.
2. **Scalability:** Increasing storage and computing capacity could be expensive and complicated.
3. **Performance:** Multiple users running resource-intensive queries could compete for computing resources.
4. **Maintenance:** Upgrades, configuration and infrastructure management required additional effort.
5. **Cost:** Organizations sometimes had to provision resources for expected future demand.

Snowflake addresses many of these challenges through its cloud-native architecture.

### Key advantages of Snowflake

- Fully managed cloud data platform.
- Independent scaling of storage and compute.
- Consumption-based pricing.
- Automatic infrastructure management.
- Support for structured and semi-structured data.
- Independent virtual warehouses for workload isolation.
- Parallel query processing.
- Secure data sharing.

---

## 2. Decoupling of Storage and Compute

### What is Decoupling?

Decoupling means separating two components that traditionally worked closely together:

1. Storage
2. Compute

**Storage:** Responsible for storing data.

**Compute:** Responsible for processing data and executing queries.

### How does Snowflake implement decoupling?

Snowflake separates its storage and compute resources.

For example:

Imagine a company stores 10 TB of data in Snowflake.

- The data is stored in the database storage layer.
- A small virtual warehouse can execute simple queries.
- A larger virtual warehouse can execute complex queries.
- Multiple warehouses can access the same underlying stored data.

We can scale compute resources independently without having to increase storage capacity.

Similarly, increasing storage does not require increasing compute capacity.

### Benefits

- Independent scaling of storage and compute.
- Better resource utilization.
- Flexible workload management.
- Reduced need to provision unnecessary compute resources.
- Better cost management.

### Important point

Snowflake follows a consumption-based pricing model.

Compute usage is charged based on warehouse consumption, while storage and other services have their own associated charges.

Suspending a warehouse stops its ongoing warehouse compute consumption, but does not stop storage charges.

**Remember:** Decoupling = Storage and Compute can scale independently.

---

## 3. Virtual Warehouses and Compute Isolation

### What is a Virtual Warehouse?

A Virtual Warehouse is a cluster of compute resources in Snowflake.

It provides the computing power required to execute SQL queries and perform data processing.

A virtual warehouse does NOT store a separate copy of the company's database.

Instead, multiple virtual warehouses can access the same underlying persisted data.

### Example: Department-wise workloads

Imagine a company has one Snowflake database containing:

- CUSTOMER_DATA
- SALES_DATA
- MARKETING_DATA
- FINANCE_DATA

The company creates three virtual warehouses:

| Virtual Warehouse | Workload |
|---|---|
| Marketing_WH | Marketing dashboards |
| Sales_WH | Sales reports |
| Finance_WH | Financial analysis |

All three warehouses can access the same database and tables, depending on their permissions.

However, each warehouse has independent compute resources.

### What is Compute Isolation?

Compute Isolation means that different virtual warehouses operate using separate compute resources.

For example:

- Marketing executes a complex query on Marketing_WH.
- Sales executes a report on Sales_WH.
- Finance executes an aggregation on Finance_WH.

Heavy queries running on one warehouse do not directly consume the compute resources of another warehouse.

### What is a Cluster?

A cluster is a group of compute resources (nodes) working together.

A virtual warehouse is itself a compute cluster.

Snowflake can also create multiple compute clusters within a multi-cluster virtual warehouse to handle higher concurrency.

**Important distinction:**

- Database = Organizes and references stored data.
- Virtual Warehouse = Provides compute resources.
- Compute Cluster = Group of compute nodes working together.
- Multi-cluster Warehouse = One virtual warehouse configured with multiple compute clusters.

---

## 4. Snowflake's Hybrid Architecture

Snowflake uses a hybrid architecture combining:

1. Shared Disk Architecture
2. Shared Nothing Architecture

### 4.1 Shared Disk Architecture

In a Shared Disk Architecture:

- Multiple compute nodes access the same central storage.
- Each node has its own CPU and memory.
- Data is centrally stored.
- Multiple nodes can access the same data.

**Example:**

Imagine multiple employees accessing files stored on a shared company drive.

Each employee has their own computer, but everyone accesses the same central files.

**Advantages:**
- Centralized data storage.
- Easier data management.
- Shared access to persisted data.

**Challenges:**
- Shared resources can become bottlenecks.
- Scaling and coordination can become challenging depending on the architecture.

### 4.2 Shared Nothing Architecture

In a Shared Nothing Architecture:

- Each compute node has its own CPU.
- Each node has its own memory.
- Each node has its own local storage.
- Data is distributed across different nodes.
- Nodes process their respective portions of data.

**Example:**

Imagine dividing a large project among five employees.

Each employee has their own files and computer and works on an assigned portion.

The results are combined when the complete project is needed.

**Advantages:**
- Distributed processing.
- Independent node resources.
- Horizontal scalability.

**Challenges:**
- Coordination is required between nodes.
- Data movement can be necessary when queries involve data across multiple nodes.

### 4.3 Snowflake's Hybrid Approach

Snowflake combines the advantages of both architectures.

| Architecture | Snowflake implementation |
|---|---|
| Shared Disk | Centralized persistent data storage |
| Shared Nothing | Independent MPP compute clusters |

This provides:

- Centralized storage management.
- Independent compute resources.
- Distributed query processing.
- Better scalability and workload isolation.

**Remember:** Shared Disk = Shared central storage.

Shared Nothing = Independent compute nodes and distributed local data.

Snowflake = Hybrid of both.

---

## 5. Snowflake Architecture: Three Layers

Snowflake consists of three main architectural layers.

### 5.1 Database Storage Layer

This layer is responsible for storing data.

Responsibilities:

- Stores structured and semi-structured data.
- Manages persisted data.
- Organizes data into optimized storage structures.
- Uses compression to optimize storage.
- Maintains metadata related to stored data.

Snowflake manages the underlying storage infrastructure.

**Example:**

A company stores customer, sales and transaction records in Snowflake.

These records are maintained in the database storage layer.

### 5.2 Compute Layer (Query Processing Layer)

This layer is responsible for executing queries and processing data.

It uses Virtual Warehouses.

Responsibilities:

- Executes SQL queries.
- Processes data.
- Performs aggregations and transformations.
- Supports massively parallel processing (MPP).
- Provides independent compute resources.

**Example:**

A user executes:

```sql
SELECT SUM(SALES_AMOUNT)
FROM SALES;
```

The virtual warehouse provides the computing resources needed to execute the query.

Different warehouses can execute different workloads simultaneously.

### 5.3 Cloud Services Layer

This is the coordination and management layer of Snowflake.

It manages services required to operate the platform.

Responsibilities include:

- Authentication.
- Access control.
- Security.
- Metadata management.
- Query parsing.
- Query optimization.
- Infrastructure coordination.
- Regulatory compliance.

Some important components and services include:

1. Authentication and Access Control
2. Query Parser
3. Query Optimizer
4. Metadata Manager
5. Infrastructure Manager
6. Snowflake Horizon

**Example:**

When a user submits a SQL query:

1. Snowflake authenticates the user.
2. It checks the user's permissions.
3. The query is parsed and optimized.
4. The appropriate virtual warehouse executes the query.
5. The results are returned to the user.

### Quick Revision

| Layer | Main Responsibility |
|---|---|
| Database Storage | Stores data |
| Compute | Executes queries |
| Cloud Services | Coordinates and manages Snowflake |

**Memory trick:**

Storage = Where data lives.

Compute = Where data gets processed.

Cloud Services = The brain coordinating everything.

---

## 6. Snowflake Editions

Snowflake offers different editions to meet different organizational requirements.

The main editions to understand are:

### 6.1 Standard Edition

The introductory edition.

Provides core Snowflake capabilities, including:

- Standard SQL support.
- Virtual Warehouses.
- Automatic data encryption.
- Standard Time Travel (up to 1 day).
- Standard Fail-safe (7 days).
- Core data sharing capabilities.
- Database replication capabilities.

### 6.2 Enterprise Edition

Includes all Standard Edition features along with additional enterprise-level capabilities.

Important features:

- Multi-cluster Virtual Warehouses.
- Extended Time Travel (up to 90 days).
- Materialized Views.
- Search Optimization Service.
- Query Acceleration Service.
- Column-level security.
- Row-level security.

### 6.3 Business Critical Edition

Designed for organizations handling highly sensitive data and requiring enhanced security and business continuity.

Important capabilities:

- All Enterprise Edition features.
- Enhanced data protection.
- Support for HIPAA and HITRUST CSF requirements.
- Account failover and failback.
- Additional security and compliance capabilities.

### 6.4 Virtual Private Snowflake (VPS)

Designed for organizations requiring a higher level of isolation.

It provides dedicated Snowflake environments with additional isolation and control.

It is particularly relevant for organizations with strict security, privacy and regulatory requirements.

**Important:** VPS is a separate offering, not simply another name for Business Critical.

---

## 7. Important Snowflake Features and Their Minimum Editions

For certification preparation, understand what each feature does and which edition supports it.

### 7.1 Scaling and Performance

| Feature | Purpose | Minimum Edition |
|---|---|---|
| Multi-cluster Warehouses | Handles high numbers of concurrent users | Enterprise |
| Search Optimization Service | Improves supported selective lookup queries | Enterprise |
| Materialized Views | Stores precomputed query results | Enterprise |
| Query Acceleration Service | Accelerates eligible resource-intensive queries | Enterprise |

### 7.2 Data Protection and History

| Feature | Purpose | Minimum Edition |
|---|---|---|
| Standard Time Travel | Access historical data for up to 1 day | Standard |
| Extended Time Travel | Access historical data for up to 90 days | Enterprise |
| Fail-safe | Provides an additional 7-day recovery period | All Editions |

**Important distinction:**

Time Travel and Fail-safe are NOT the same.

- Time Travel allows users to query, restore and clone historical data within the retention period.
- Fail-safe provides an additional recovery mechanism for historical data, managed by Snowflake.

Fail-safe is not intended as a self-service backup feature.

### 7.3 Governance and Security

| Feature | Purpose | Minimum Edition |
|---|---|---|
| Masking Policies | Protect sensitive column values | Enterprise |
| Row Access Policies | Restrict access to rows based on conditions | Enterprise |
| Access History | Track data access and usage | Check current feature availability and edition requirements |

### 7.4 High Security and Compliance

| Feature | Purpose | Minimum Edition |
|---|---|---|
| HIPAA/HITRUST support for PHI | Supports regulated healthcare workloads | Business Critical |
| Tri-Secret Secure | Provides additional encryption key control | Business Critical |
| Private Connectivity | Provides private network connectivity | Check provider and edition requirements |

### 7.5 Business Continuity

| Feature | Purpose | Minimum Edition |
|---|---|---|
| Database Replication | Replicates databases across Snowflake accounts | Standard |
| Account Failover | Supports continuity during an account or regional disruption | Business Critical |
| Account Failback | Supports returning operations to the primary account | Business Critical |

Note: Always verify feature availability against the current Snowflake documentation before the exam. Some capabilities have additional configuration or service requirements.

---

## 8. Five Important Feature Categories

For easier revision, Snowflake features can be grouped into five categories.

1. **Scaling and Performance**
   - Multi-cluster Warehouses
   - Search Optimization
   - Materialized Views
   - Query Acceleration

2. **Data Protection and History**
   - Time Travel
   - Extended Time Travel
   - Fail-safe

3. **Governance and Security**
   - Masking Policies
   - Row Access Policies
   - Access History

4. **High Security and Compliance**
   - HIPAA/HITRUST support
   - Tri-Secret Secure
   - Private Connectivity

5. **Business Continuity**
   - Database Replication
   - Account Failover
   - Account Failback

---

## 9. Important Certification Takeaways

| Concept | Remember |
|---|---|
| Snowflake Architecture | Hybrid: Shared Disk + Shared Nothing |
| Architectural Layers | Storage + Compute + Cloud Services |
| Decoupling | Storage and Compute scale independently |
| Virtual Warehouse | Independent compute cluster |
| Compute Isolation | Different warehouses have separate compute resources |
| Multi-cluster Warehouse | Handles concurrency |
| Standard Edition | Standard Time Travel up to 1 day |
| Enterprise Edition | Extended Time Travel up to 90 days |
| Fail-safe | Additional 7 days |
| Business Critical | Enhanced security and continuity |
| VPS | Additional environment isolation |

## 10. Quick Self-Assessment

Before moving to the next topic, make sure you can answer:

1. Why was Snowflake introduced?
2. What is decoupling?
3. What is the difference between storage and compute?
4. What is a Virtual Warehouse?
5. What is Compute Isolation?
6. What is the difference between a Virtual Warehouse and a Multi-cluster Warehouse?
7. Explain Shared Disk Architecture.
8. Explain Shared Nothing Architecture.
9. Why does Snowflake use a hybrid architecture?
10. Explain the three layers of Snowflake architecture.
11. What is the difference between Time Travel and Fail-safe?
12. Which edition supports Multi-cluster Warehouses?
13. Which edition supports Extended Time Travel?
14. Which edition supports HIPAA-related workloads?
15. What is the purpose of Account Failover and Failback?

---
## 11. How Virtual Warehouses Work Internally

### 11.1 Where does Snowflake get its computing power?

Snowflake is a cloud-based data platform that runs on public cloud infrastructure.

It uses cloud providers such as:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

These providers supply the underlying infrastructure, including physical servers, processors, memory, networking and storage.

Snowflake manages this infrastructure and provisions the compute resources required by its services.

Users do not need to purchase, install or manage physical servers.

### 11.2 How does a Virtual Warehouse provide compute resources?

A Virtual Warehouse is a cluster of compute resources provisioned by Snowflake using the underlying cloud infrastructure.

It provides:

1. CPU: Executes computational operations.
2. Memory (RAM): Holds data and intermediate results during processing.
3. Temporary storage: Supports processing operations.

These resources are used to execute SQL queries, perform aggregations, process data and execute DML operations.

### 11.3 Where is the actual data stored?

Snowflake maintains centralized persistent storage using the underlying cloud provider's storage infrastructure.

Examples:

- AWS: Amazon S3
- Azure: Azure Blob Storage
- GCP: Google Cloud Storage

Standard Snowflake table data is organized into compressed, columnar micro-partitions.

### 11.4 How does a Virtual Warehouse access data?

A Virtual Warehouse accesses the required data from the centralized storage layer.

The general process:

1. A user submits a SQL query.
2. Cloud Services authenticates the user and checks permissions.
3. The query is parsed and optimized.
4. Snowflake uses metadata to identify the relevant micro-partitions.
5. The execution plan is dispatched to the Virtual Warehouse.
6. Compute nodes access the required data from storage.
7. The data is processed using CPU and memory.
8. The final results are returned to the user.

Snowflake can also cache data locally on warehouse compute resources to reduce repeated access to remote storage.

### 11.5 What are Micro-partitions?

Micro-partitions are automatically managed storage units used by Snowflake to organize table data.

Important characteristics:

- Data is stored in a compressed, columnar format.
- Each micro-partition contains a subset of table data.
- Snowflake maintains metadata about the data stored in each micro-partition.
- Metadata helps Snowflake identify which micro-partitions are relevant to a query.

### 11.6 What is Micro-partition Pruning?

Micro-partition pruning is the process of eliminating unnecessary micro-partitions from query processing using metadata.

Example:

```sql
SELECT *
FROM ORDERS
WHERE ORDER_DATE = '2026-12-10';
```

If Snowflake identifies that certain micro-partitions do not contain the requested date range, it can skip scanning those partitions.

Benefits:

- Less unnecessary data scanning.
- Reduced query processing.
- Improved query performance.

### 11.7 What is Massively Parallel Processing (MPP)?

MPP stands for Massively Parallel Processing.

It is an approach in which a large processing task is distributed across multiple compute nodes.

Each node processes a portion of the work, and intermediate results are combined to produce the final output.

Snowflake uses MPP compute clusters within its Virtual Warehouses.

### 11.8 How does Warehouse Resizing work?

Snowflake allows users to increase or decrease warehouse sizes depending on workload requirements.

Increasing the warehouse size provides more compute resources per cluster.

For standard Gen1 warehouses, each successive size approximately doubles the compute resources and credit consumption per full hour.

### 11.9 Important distinctions

| Concept | Meaning |
|---|---|
| Cloud Provider | Supplies underlying cloud infrastructure |
| Snowflake | Manages the data platform and provisions resources |
| Virtual Warehouse | Provides compute resources |
| CPU | Executes processing operations |
| Memory | Holds working data and intermediate results |
| Storage Layer | Maintains persistent data |
| Micro-partitions | Organize table data into storage units |
| Metadata | Describes stored data and helps optimize queries |
| MPP | Distributes query processing across compute nodes |
| Micro-partition Pruning | Skips irrelevant micro-partitions |

**Key takeaway:**

Snowflake uses cloud infrastructure to provision independent compute clusters called Virtual Warehouses.

These warehouses access data from centralized cloud storage, process it using CPU and memory, and return query results.

This separation allows storage and compute to scale independently.
**End of Module 01: Snowflake Fundamentals**

Next module: Snowflake Databases, Schemas, Tables and Data Organization.
