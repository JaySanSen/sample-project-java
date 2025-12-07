# 📘 **PostgreSQL + Spring Boot — Setup Notes (Fedora/Linux)**

## 1️⃣ PostgreSQL Users Overview

PostgreSQL creates a default database user called **`postgres`** when installed.

| Type | Name | Purpose |
|------|------|----------|
| **Linux system user** | `postgres` | Runs PostgreSQL service & allows admin access |
| **PostgreSQL database user** | `postgres` | Superuser role inside PostgreSQL |

These two have the **same name but are separate**.

---

## 2️⃣ Logging Into PostgreSQL

To log into PostgreSQL as the DB superuser:

```bash
sudo -u postgres psql
```

This does **not** set or require a database password because Fedora uses **peer authentication** (trusts the Linux user → DB user match).

---

## 3️⃣ Setting Password for PostgreSQL User

Inside the `psql` shell, set a password for the **postgres database user**:

```sql
ALTER USER postgres WITH PASSWORD 'yourpassword';
```

### 🔍 What this changes
- **Only the password for the PostgreSQL user `postgres`**
- **NOT** the PostgreSQL instance/server
- **NOT** other users
- **NOT** the Linux user

PostgreSQL **does not have an instance-wide password** — only per-user passwords.

---

## 4️⃣ Connecting to a Specific Database

If you have a database named `sample-database`:

```sql
\c "sample-database";
```

Quotes required because the name contains a hyphen.

List all databases:

```sql
\l
```

---

## 5️⃣ Creating Your Own Application User (Optional but Recommended)

Instead of using the `postgres` superuser, create a separate account:

```sql
CREATE USER appuser WITH PASSWORD 'app123';
GRANT ALL PRIVILEGES ON DATABASE "sample-database" TO appuser;
```

Then use:

```properties
spring.datasource.username=appuser
spring.datasource.password=app123
```

---

## 6️⃣ Spring Boot Configuration (`application.properties`)

```properties
# Application Name
spring.application.name=security

# DataSource Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/sample-database
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=postgres
spring.datasource.password=yourpassword

# JPA (Hibernate) Settings
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.database=postgresql
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

Replace `yourpassword` with the actual password you set.

---

## 7️⃣ Useful PostgreSQL Commands

### List all users:
```sql
\du
```

### List all databases:
```sql
\l
```

### Create a database:
```sql
CREATE DATABASE "sample-database";
```

### Connect to a database:
```sql
\c "sample-database";
```

---

## 8️⃣ Summary

- `sudo -u postgres psql` logs you in as the DB superuser.
- `ALTER USER postgres WITH PASSWORD '...'` sets a password **only for the postgres DB user**.
- Spring Boot connects using per-user credentials, not an instance password.
- Creating a separate DB user is recommended for applications.
