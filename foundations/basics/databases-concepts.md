# Databases and DBMS Fundamentals

Every non-trivial application needs to remember data after a restart: user accounts, orders, payments, or inventory. Understanding the difference between raw data, a database, and a DBMS clarifies why infrastructure engineers treat databases very differently from stateless application containers.

---

## 1. Data, Information, Database, and DBMS

| Term | Plain Meaning | Example |
|---|---|---|
| **Data** | Raw, unprocessed facts with no context on their own | `25`, `"Alice"`, `"Flu"` |
| **Information** | Data processed and organized to answer a specific question | `"Alice (age 25) was diagnosed with Flu on 2026-03-15"` |
| **Database (DB)** | A systematic, organized collection of related data stored on disk or in memory | A company's customer and order records |
| **DBMS** | The **software** that sits between applications and raw storage files to query, secure, lock, and back up the database | PostgreSQL, MySQL, MongoDB, Redis |

Applications never open raw database files on disk directly. They send queries over the network (for example, TCP port `5432`) to the **DBMS**, which enforces permissions, concurrency, transactions, and durability.

---

## 2. Relational (SQL) vs. NoSQL Databases

| Type | How Data Is Stored | Common Examples | Typical Use Cases |
|---|---|---|---|
| **Relational (SQL / RDBMS)** | Strict tables with rows, columns, schemas, foreign keys, and ACID transactions | PostgreSQL, MySQL, MariaDB | Financial ledgers, orders, user accounts, SaaS core data |
| **Document (NoSQL)** | Flexible JSON-like documents without rigid table schemas | MongoDB, Amazon DocumentDB | Catalogs, content management, rapidly changing schemas |
| **Key-Value / In-Memory** | Ultra-fast RAM-backed key-value pairs | Redis, Valkey, DynamoDB | Session caching, rate limiting, job queues |
| **Vector** | High-dimensional embeddings for similarity search | `pgvector` (Postgres), Qdrant, Milvus | AI RAG retrieval and semantic search |

---

## 3. How Applications Connect to Databases

1. **Connection String (URI):** Applications connect via an environment variable such as:
   ```text
   postgresql://app_user:<password>@db-host:5432/orders_db?sslmode=require
   ```
2. **Raw SQL vs. ORM:** Backend code either sends SQL queries directly (via drivers like `psycopg`, `mysql2`, JDBC) or uses an **ORM (Object-Relational Mapper)** such as Hibernate (Java), SQLAlchemy (Python), or Prisma (Node.js) that maps code objects to database tables.
3. **Schema Migrations:** Production table changes are applied through versioned migration tools (Flyway, Liquibase, Alembic, Prisma Migrate) rather than ad-hoc manual edits.

> [!IMPORTANT]
> **Why DevOps treats databases differently from app containers:** Application containers are **stateless** (if a pod crashes, Kubernetes kills and replaces it in seconds). Databases are **stateful**: deleting a database container without persistent storage (EBS/PVC), automated backups, and replication means permanent data loss.

## Next Step

Continue to [SDLC and DevOps](sdlc-and-devops.md).
