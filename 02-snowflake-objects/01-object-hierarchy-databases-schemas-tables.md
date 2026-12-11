# Snowflake Object Hierarchy, Databases, Schemas & Tables

**Study Date:** 11 December 2026

## 1. Snowflake Object Hierarchy

Snowflake uses a hierarchical structure to organize accounts, databases and database objects.

### 1.1 Organization

An Organization is the top-level entity that connects multiple Snowflake accounts belonging to a business.

Responsibilities:

- Centralized account management.
- Account creation and deletion.
- Usage monitoring.
- Replication and failover/failback.
- Secure data sharing.
- Organization-level administration.

An Organization is automatically created when a user signs up for a Snowflake account through self-service registration.

### 1.2 Account

An Account is an independent Snowflake environment within an Organization.

Each account has its own:

- Databases.
- Virtual Warehouses.
- Users.
- Roles.
- Shares.
- Integrations.
- Security configurations.

Important characteristics:

1. An Organization can contain multiple accounts.
2. Each account has its own account URL.
3. An account is hosted in a specific Snowflake Region on AWS, Azure or GCP.
4. Each account maintains its own databases, users, roles and warehouses.
5. Usage can be monitored at the account level.

### 1.3 Account-level Objects

Important account-level objects include:

- Virtual Warehouses.
- Users.
- Account Roles.
- Databases.
- Shares.
- Security Integrations.
- Storage Integrations.
- Network Policies.
- Resource Monitors.

These objects serve different purposes and are not all containers of one another.

### 1.4 Database

A Database is a logical container used to organize schemas and database objects.

A database can contain multiple schemas.

Example:

```text
ECOMMERCE_DB
    |
    ├── RAW
    ├── STAGING
    └── ANALYTICS
```

### 1.5 Schema

A Schema is a logical container inside a database.

It groups related database objects such as:

- Tables.
- Views.
- Stages.
- File Formats.
- Sequences.
- Stored Procedures.
- User-Defined Functions.
- Tasks.
- Streams.
- Dynamic Tables.

Example:

```text
ECOMMERCE_DB
    |
    └── RAW
          |
          ├── CUSTOMERS
          ├── ORDERS
          ├── PRODUCTS
          └── CUSTOMER_VIEW
```

### 1.6 Database Roles

A Database Role is a security object created inside a database.

It is used to group privileges on objects within that database.

A Database Role can be granted to an Account Role.

Important distinction:

- Account Role: Exists at account level.
- Database Role: Exists inside a database.

A Database Role is not a schema or a data container.

---

## 2. Overall Object Hierarchy

```text
ORGANIZATION
    |
    ├── ACCOUNT 1
    |     |
    |     ├── Virtual Warehouses
    |     ├── Users
    |     ├── Account Roles
    |     ├── Shares
    |     ├── Integrations
    |     |
    |     ├── DATABASE 1
    |     |      |
    |     |      ├── SCHEMA: RAW
    |     |      |      ├── Tables
    |     |      |      ├── Stages
    |     |      |      └── File Formats
    |     |      |
    |     |      ├── SCHEMA: ANALYTICS
    |     |      |      ├── Tables
    |     |      |      ├── Views
    |     |      |      └── Dynamic Tables
    |     |      |
    |     |      └── Database Roles
    |     |
    |     └── DATABASE 2
    |
    └── ACCOUNT 2
          |
          ├── Virtual Warehouses
          ├── Users
          ├── Roles
          └── Databases
```

Note: Virtual Warehouses, users and account roles are account-level objects. They are not contained inside databases.

---

## 3. Database Objects

### 3.1 Database

A Database is a logical grouping of schemas.

A database belongs to a single Snowflake account.

### 3.2 Schema

A Schema organizes database objects into logical groups.

#### Managed Access Schema

A schema in which the schema owner manages privilege grants on objects inside that schema.

SQL:

```sql
CREATE SCHEMA SALES_SCHEMA
WITH MANAGED ACCESS;
```

#### DATA_RETENTION_TIME_IN_DAYS

Specifies the Time Travel retention period for the schema and the default retention period for tables created within it.

#### MAX_DATA_EXTENSION_TIME_IN_DAYS

Specifies the maximum number of days by which Snowflake can extend table data retention to prevent streams from becoming stale.

#### DEFAULT_DDL_COLLATION

Defines the default collation for string columns created in the schema.

Collation determines how strings are compared and sorted.

Note: REPLACE_INVALID_CHARACTERS is a file-format option, not a schema parameter.

---

## 4. Stages

A Stage is a location used to store or reference files before loading them into Snowflake tables or while unloading data from Snowflake.

### Internal Stages

Files are stored in Snowflake-managed storage.

Types:

1. User Stage
2. Table Stage
3. Named Internal Stage

### External Stages

External stages reference cloud storage locations outside Snowflake.

Examples:

- Amazon S3.
- Azure Blob Storage.
- Google Cloud Storage.

### Data Loading Workflow

```text
Source CSV / JSON / Parquet
          |
          v
   Internal / External Stage
          |
          v
       COPY INTO
          |
          v
    Snowflake Table
```

---

## 5. Snowflake Table Types

### 5.1 Permanent Tables

- Default table type.
- Persist until explicitly dropped.
- Support Time Travel.
- Have a 7-day Fail-safe period.

Use case: Long-term business data.

### 5.2 Temporary Tables

- Exist only during the session in which they are created.
- Automatically dropped when the session ends.
- Not accessible from other sessions.
- Time Travel can be 0 or 1 day, subject to session lifetime.
- No Fail-safe.

Use case: Session-specific processing and temporary calculations.

### 5.3 Transient Tables

- Persist until explicitly dropped.
- Available to authorized users across sessions.
- Time Travel can be 0 or 1 day.
- No Fail-safe.

Use case: Intermediate processing and staging data.

### 5.4 External Tables

- Reference data stored in external cloud storage.
- Snowflake maintains file-level metadata.
- Read-only.
- Support querying and joining external data.

Use case: Querying data directly from an external data lake.

### 5.5 Dynamic Tables

- Materialize the results of a SELECT query.
- Automatically refresh based on upstream data changes.
- Use a target lag to define the desired data freshness.
- Require a warehouse for refresh processing.

Use case: Automatically maintained data transformation pipelines.

### 5.6 Hybrid Tables

- Designed for transactional workloads.
- Use row-oriented primary storage.
- Require an enforced primary key.
- Support indexes and row-level locking.

Use case: Applications requiring low-latency individual record operations.

### 5.7 Apache Iceberg Tables

- Use the Apache Iceberg open table format.
- Support interoperability with other data platforms.
- Can use Snowflake-managed or customer-managed storage.

Use case: Data lakehouse architectures.

---

## 6. Table Type Comparison

| Type | Persistence | Time Travel | Fail-safe |
|---|---|---|---|
| Permanent | Until dropped | 0–1 days Standard; up to 90 Enterprise+ | 7 days |
| Temporary | Session duration | 0–1 day, subject to session lifetime | None |
| Transient | Until dropped | 0–1 day | None |
| External | External storage | Not applicable to external files | Not applicable to external files |
| Dynamic | Materialized and refreshed | Depends on underlying implementation | Depends on implementation |
| Hybrid | Until dropped | Check applicable capabilities | Check applicable capabilities |
| Iceberg | Depends on configuration | Configurable | Depends on storage configuration |

---

## 7. Important Certification Points

1. Organization connects multiple Snowflake accounts.
2. An account can contain multiple databases.
3. A database contains schemas.
4. A schema contains database objects.
5. Virtual Warehouses are account-level compute objects.
6. Database Roles are created inside databases.
7. Managed Access Schema centralizes privilege grant management.
8. Permanent Tables are the default table type.
9. Temporary Tables exist only for the current session.
10. Transient Tables persist beyond sessions but have no Fail-safe.
11. External Tables reference data stored in external cloud storage.
12. Dynamic Tables automatically refresh materialized query results.
13. Hybrid Tables are designed for transactional workloads.
14. Iceberg Tables use an open table format.

---

## 8. Quick Revision Questions

1. What is an Organization in Snowflake?
2. What is the difference between an Organization and an Account?
3. Can one Organization have multiple accounts?
4. What objects are available at the account level?
5. What is a Database?
6. What is a Schema?
7. What is the difference between a Database and a Schema?
8. What is a Database Role?
9. What is a Managed Access Schema?
10. What is a Stage?
11. What is the difference between Internal and External Stages?
12. What is the difference between Permanent, Temporary and Transient Tables?
13. What is the difference between External and Dynamic Tables?
14. What is a Hybrid Table?
15. What is an Apache Iceberg Table?

**End of Module 02: Snowflake Object Hierarchy and Data Organization.**
