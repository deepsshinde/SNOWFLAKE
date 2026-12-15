# Module 03: Data Loading and Unloading in Snowflake

## 1. Introduction to Data Loading

Data loading is the process of bringing data from external sources into Snowflake databases and tables.

Snowflake supports multiple ways to load data depending on the source, volume and loading requirements.

Data can be loaded from files into Snowflake using different tools and techniques.

**Why is data loading important?**

In a Data Engineering pipeline, data usually originates from external systems such as:
- Applications
- Databases
- APIs
- Cloud storage
- Log files

Before this data can be queried, transformed or analysed in Snowflake, it needs to be made available inside Snowflake.

## 2. Overview of Data Loading Options

Snowflake provides multiple options for loading data.

The documentation introduces different loading concepts, tasks, tools and techniques.

The main areas to explore include:

### A. Bulk Data Loading

Bulk loading involves loading data from files into Snowflake tables.

The `COPY INTO <table>` command is an important part of this process.

It is used to load data from files into Snowflake tables.

### B. Data Loading Using Snowsight

Snowsight is Snowflake's web-based interface.

It provides options to load limited amounts of data through the user interface.

This can be useful when working with smaller datasets or performing manual loading tasks.

### C. Loading Data from Cloud Storage

Snowflake can access data stored in external storage systems.

The documentation specifically introduces working with Amazon S3-compatible storage.

This allows Snowflake to access files stored outside its own internal storage environment.

## 3. Important Topics in the Snowflake Documentation

The official *Load Data into Snowflake* documentation page introduces the following sections:

| Documentation section | What it covers |
|---|---|
| Overview of Data Loading | Available options for loading data into Snowflake |
| Summary of Data Loading Features | Supported features of the `COPY INTO <table>` command |
| Tutorials: Load and Query Data | Step-by-step instructions for loading and querying data |
| Data Loading Considerations | Best practices, guidelines and considerations for bulk loading |
| Work with Amazon S3-compatible Storage | Accessing data in external storage |
| Load Data Using Snowsight | Loading limited amounts of data through the web interface |

## 4. Important Terminology

**Data Loading:** Bringing data from external sources into Snowflake.

**Bulk Loading:** Loading data from files into Snowflake tables, typically using the `COPY INTO` command.

**COPY INTO <table>:** Snowflake SQL command used to load data from staged files into a target table.

**Snowsight:** Snowflake's web-based interface for interacting with the Snowflake environment.

**External Storage:** Storage outside Snowflake, such as Amazon S3-compatible storage.

## 5. Data Loading: Simple Conceptual Flow

External Data Sources  
↓  
Files containing data  
↓  
Snowflake loading mechanism  
↓  
Snowflake database and tables  
↓  
Data becomes available for querying and analysis.

This is a simplified conceptual flow. The exact loading process depends on the source and loading method.

## 6. Key Takeaways

1. Snowflake supports multiple ways to load data.
2. `COPY INTO <table>` is an important command for loading files into tables.
3. Snowsight supports loading limited amounts of data through its interface.
4. Snowflake can access data stored in external storage systems.
5. Data loading best practices and considerations are important when working with bulk data.

## 7. Topics to Study in Detail

- [ ] Different data loading options in Snowflake
- [ ] Internal and external stages
- [ ] Supported file formats: CSV, JSON and Parquet
- [ ] `COPY INTO <table>` command
- [ ] `PUT` and `GET` commands
- [ ] Bulk loading process
- [ ] Loading data from Amazon S3
- [ ] Error handling during data loading
- [ ] Data unloading from Snowflake

---

**My understanding:**

Data loading is one of the foundational operations in Snowflake. As a Data Engineer, I need to understand how data is transferred from external sources into Snowflake, what mechanisms are used, and how the loaded data becomes available for further transformation and analysis.
