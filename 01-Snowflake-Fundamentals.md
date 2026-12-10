
# Snowflake Fundamentals

## 1. Why Snowflake?

Traditional data systems can have limitations when handling
large amounts of data, scaling resources and managing costs.

Snowflake addresses these challenges through:

- Independent scaling of storage and compute.
- Cloud-based data warehousing.
- Independent virtual warehouses.
- Parallel query processing.
- Consumption-based pricing.

### What is Decoupling?

Decoupling means separating storage and compute resources.

Storage holds the actual data, while compute processes queries.

Both can scale independently.

## 2. Snowflake Architecture

Snowflake follows a Hybrid Architecture combining:

### A. Shared Disk Architecture

- Multiple compute nodes access shared central storage.
- Each node has its own compute and memory resources.
- Provides centralized data management.

### B. Shared Nothing Architecture

- Each node has its own compute, memory and local storage.
- Nodes process their workloads independently.
- Nodes communicate when information needs to be exchanged.

### C. Snowflake's Hybrid Architecture

Snowflake combines both approaches:

- Shared Disk: Centralized database storage.
- Shared Nothing: Independent compute clusters.
- Hybrid: Multiple compute clusters access shared data.

## 3. Three Layers of Snowflake Architecture

### A. Database Storage Layer

- Stores actual data.
- Manages structured and semi-structured data.
- Provides centralized storage.
- Storage is managed by Snowflake.

### B. Compute Layer

- Uses Virtual Warehouses.
- Executes SQL queries.
- Performs data processing.
- Supports Massively Parallel Processing (MPP).
- Each warehouse has independent compute resources.
- Multiple warehouses can access the same stored data.

### C. Cloud Services Layer

Coordinates activities across Snowflake.

Responsibilities include:

- Authentication.
- Access Control.
- Metadata Management.
- Query Parsing and Optimization.
- Infrastructure Management.
- Regulatory Compliance.
- Snowflake Horizon Catalog.

## 4. Snowflake Editions

1. Standard Edition
2. Enterprise Edition
3. Business Critical Edition
4. Virtual Private Snowflake (VPS)

### Important Edition Features

- Standard: Core data warehousing and 1-day Time Travel.
- Enterprise: Multi-cluster warehouses and extended Time Travel.
- Business Critical: Enhanced security, compliance and failover.
- VPS: Dedicated Snowflake environment with additional isolation.

## 5. Five Categories of Snowflake Features

1. Scaling & Performance
2. Data Protection & History
3. Governance & Security
4. High Security & Compliance
5. Business Continuity

### Time Travel vs Fail-safe

Time Travel:
- User-accessible historical data recovery.
- Standard: 1 day.
- Enterprise: Up to 90 days for permanent tables.

Fail-safe:
- Additional 7-day recovery period for permanent tables.
- Snowflake-managed recovery.
- Best-effort recovery service.
