# 🛡️ VaultBox
### A Lightweight, Containerized Framework for Automated, Encrypted, and Database-Consistent Backups

<p align="center">
  <strong>🔒 Secure Your Data. Automate Your Backups. Own Your Recovery.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-VaultBox-6366f1?style=for-the-badge&logo=protondrive&logoColor=white" alt="VaultBox" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Encryption-Restic-2ea44f?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="Restic" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/SamipPandey/vaultbox">GitHub Repository</a> •
  <a href="https://restic.readthedocs.io/">Restic Documentation</a> •
  <a href="https://github.com/garethgeorge/backrest">Backrest</a>
</p>

---

## 📖 Overview

**VaultBox** is a lightweight, reproducible, and containerized backup framework designed to simplify automated, encrypted, and database-consistent backups for self-hosted applications, developers, small teams, and homelab environments.

Modern containerized deployments make running applications and databases easier than ever. However, maintaining reliable backup and recovery workflows remains a challenge.

Traditional backup scripts can fail because of cron scheduling issues, inconsistent database snapshots, missing encryption, and poorly maintained recovery procedures. Enterprise-grade backup platforms, meanwhile, can introduce unnecessary complexity and operational overhead.

VaultBox addresses these challenges by combining:

- 🧰 **Backrest** — A web-based backup management interface for scheduling, snapshot browsing, and notifications.
- 🔐 **Restic** — A secure, client-side encrypted backup engine with deduplication and snapshot management.
- 🗄️ **Database Dump Hooks** — Pre-backup scripts for PostgreSQL, MySQL/MariaDB, and SQLite.
- 🐳 **Docker Compose** — Reproducible deployment with centralized configuration through a single `.env` file.

The goal is simple:

> Make reliable, encrypted, and database-aware backups accessible without requiring complicated backup infrastructure.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🐳 Containerized | Deploy using Docker and Docker Compose. |
| 🔐 Client-side Encryption | Protect backup data using Restic encryption. |
| ♻️ Deduplication | Reduce storage consumption through content-based deduplication. |
| ⏰ Automated Backups | Schedule backups through the Backrest interface. |
| 🗄️ Database-Aware | Export databases before creating backup snapshots. |
| 🐘 PostgreSQL Support | Consistent logical exports using `pg_dumpall`. |
| 🐬 MySQL/MariaDB Support | Database exports using `mysqldump`. |
| 📦 SQLite Support | Consistent database exports using SQLite backup functionality. |
| ☁️ Offsite Storage | Support Restic-compatible remote repositories. |
| 🔔 Notifications | Integrate webhook-based failure notifications. |
| 🔄 Recovery | Browse snapshots and restore selected files or directories. |
| ⚙️ Centralized Configuration | Manage deployment settings through `.env`. |

---

## 🏗️ System Architecture

VaultBox follows a modular architecture that separates database preparation, backup orchestration, encryption, and storage.

### Architecture Diagram

```mermaid
flowchart TD
    A["🐳 Application Data Volumes"]
    B["🗄️ Live Databases"]
    C["⚙️ Pre-Backup Database Hooks"]
    D["📦 Consistent Database Dumps"]
    E["🖥️ Backrest Scheduler & Web UI"]
    F["🔐 Restic Encryption"]
    G["♻️ Deduplication & Snapshots"]
    H["☁️ Remote Storage"]
    I["💾 Local NAS / Repository"]
    J["🔔 Webhook Notifications"]

    A --> E
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    E --> J
```

### 🔍 Component Breakdown

#### 1. Configuration Layer — `.env`

Centralizes user-specific configuration, including:

- Backup source directories.
- Repository location.
- Encryption password.
- Timezone.
- Web interface port.
- Database connection details.
- Optional remote storage configuration.

This approach minimizes the need to modify Docker Compose service definitions.

#### 2. Database Consistency Layer — Pre-Backup Hooks

VaultBox uses database-specific export mechanisms to prepare database data before backup snapshots are created.

| Database | Backup Mechanism | Purpose |
|---|---|---|
| PostgreSQL | `pg_dumpall` | Logical export of database clusters and global objects. |
| MySQL | `mysqldump` | Transaction-consistent logical exports where supported. |
| MariaDB | `mariadb-dump` / `mysqldump` | Logical database exports. |
| SQLite | `.backup` | Consistent database copy using SQLite backup functionality. |

These exports are staged in a designated backup directory that Restic can subsequently snapshot.

#### 3. Backup Engine — Restic

Restic provides the underlying backup functionality.

Its capabilities include:

- Client-side encryption.
- Data deduplication.
- Snapshot-based versioning.
- Incremental backups.
- Repository integrity checking.
- Selective restoration.

Backup data is encrypted before being transferred to remote storage.

#### 4. Management Layer — Backrest

Backrest acts as the operational control plane.

It provides:

- Web-based backup management.
- Scheduling and execution.
- Snapshot browsing.
- Restore operations.
- Repository management.
- Webhook notifications.

---

## 📁 Repository Structure

```text
vaultbox/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
│
├── scripts/
│   ├── pre-backup-db.sh
│   └── post-backup-clean.sh
│
└── templates/
    ├── backrest-config-notes.md
    └── restore-cheatsheet.md
```

| File / Directory | Purpose |
|---|---|
| `docker-compose.yml` | Defines the containerized backup environment. |
| `.env.example` | Example configuration variables. |
| `.gitignore` | Prevents sensitive files from being committed. |
| `scripts/pre-backup-db.sh` | Executes database preparation and dump operations. |
| `scripts/post-backup-clean.sh` | Cleans temporary backup artifacts after execution. |
| `templates/backrest-config-notes.md` | Documents Backrest configuration. |
| `templates/restore-cheatsheet.md` | Provides common recovery commands and procedures. |

---

## 🚀 Getting Started

### Prerequisites

Before deploying VaultBox, ensure your system has:

- 🐳 Docker Engine installed.
- 🧩 Docker Compose plugin installed.
- 🐧 A Linux host or virtual machine.
- 💾 Sufficient storage for temporary database dumps.
- 🌐 Access to a local or remote Restic repository.

Check your installation:

```bash
docker --version
docker compose version
```

### 1. Clone the Repository

```bash
git clone https://github.com/SamipPandey/vaultbox.git

cd vaultbox
```

### 2. Configure Environment Variables

Create your local configuration:

```bash
cp .env.example .env
```

Edit the configuration:

```bash
nano .env
```

Update the variables according to your environment.

**Important:** Never commit your actual `.env` file or backup credentials to Git.

### 3. Deploy VaultBox

Start the services:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs -f
```

### 4. Access the Backrest Interface

Open the Backrest web interface using the configured host and port.

```text
http://localhost:9898
```

The port above is an example. Use the port configured in your `.env` and Compose files.

Complete the initial Backrest setup, configure your Restic repository, and define your backup schedule.

### 5. Verify Your Backup

After configuring your first backup:

1. Execute an initial backup.
2. Confirm that the snapshot appears in Backrest.
3. Verify the repository using Restic.
4. Perform a test restoration.
5. Confirm that restored files and database exports are valid.

---

## ⚙️ Configuration

VaultBox is designed around a centralized `.env` configuration model.

An illustrative `.env.example` configuration may look like this:

```dotenv
# ==========================================
# VAULTBOX - ENVIRONMENT CONFIGURATION
# ==========================================

# General Settings
TZ=Asia/Kathmandu

# Backrest
BACKREST_PORT=9898

# Backup Directories
BACKUP_SOURCE=/data
BACKUP_STAGING=/backup-staging

# Restic Repository
RESTIC_REPOSITORY=/repository
RESTIC_PASSWORD=change-this-to-a-strong-password

# Database Backup Options
ENABLE_POSTGRES=true
ENABLE_MYSQL=false
ENABLE_SQLITE=true

# PostgreSQL
POSTGRES_CONTAINER=postgres
POSTGRES_USER=postgres

# MySQL / MariaDB
MYSQL_CONTAINER=mysql
MYSQL_USER=root

# SQLite
SQLITE_SOURCE=/data/database.sqlite
```

**Note:** This is an illustrative configuration template. Environment variable names must match those consumed by the actual Compose services and hook scripts. Configure database credentials securely rather than relying on default or hardcoded passwords.

### 🔑 Configuration Recommendations

- Use a unique, strong Restic repository password.
- Keep database credentials outside version control.
- Prefer Docker secrets or another secure secret-management mechanism for production credentials.
- Use dedicated backup staging directories.
- Verify that all source paths are correctly mounted.
- Use persistent volumes for Backrest configuration and repository metadata.

---

## 🗄️ Database Backup Strategy

A central design objective of VaultBox is to avoid treating live database files as ordinary static files.

### PostgreSQL 🐘

PostgreSQL exports can be generated using:

```bash
pg_dumpall -U postgres > postgres-backup.sql
```

This provides a logical export of the PostgreSQL cluster, including databases and global objects.

### MySQL / MariaDB 🐬

A transaction-consistent logical export for supported transactional tables can be generated using:

```bash
mysqldump \
  --single-transaction \
  --routines \
  --triggers \
  -u root \
  database_name > mysql-backup.sql
```

For non-transactional tables, additional locking or database-specific consistency measures may be necessary.

### SQLite 📦

SQLite provides a built-in backup mechanism:

```bash
sqlite3 database.sqlite ".backup 'sqlite-backup.db'"
```

This produces a consistent database copy using SQLite's backup functionality.

**Important:** Database dump commands require suitable database clients, authentication, and permissions. The relevant binaries must be available wherever the hooks execute.

---

## 🔐 Security Considerations

VaultBox is designed with data confidentiality and recovery integrity in mind.

### Client-Side Encryption

Restic encrypts repository data before it reaches remote storage. This helps protect sensitive information even when using third-party storage providers.

### Read-Only Mounts

Where possible, source application directories should be mounted read-only during backup operations.

This reduces the risk of accidental modification to original data.

### Secret Management

The following files and directories should never be committed:

```gitignore
# Environment secrets
.env
.env.*

!.env.example

# Backup repositories
repository/
backups/

# Database dumps
*.sql
*.sql.gz
*.dump
*.db

# Temporary staging
backup-staging/
tmp/

# Logs
*.log

# Local application state
data/
```

Adjust these patterns to match the actual project layout. In particular, do not ignore files that are intentionally part of the repository.

### Docker Socket Considerations

Mounting `/var/run/docker.sock` into a backup container can simplify database dump execution using `docker exec`.

However, Docker socket access can effectively grant extensive control over the host, even when the socket is mounted read-only.

For stricter environments, consider:

- Dedicated database dump sidecars.
- Host-managed backup hooks.
- Restricted Docker API proxies.
- Separate backup execution permissions.

### Password Recovery

Restic repository encryption depends on the repository password.

Losing the required password can make encrypted snapshots unrecoverable.

Store recovery credentials securely and maintain an offline copy.

---

## 🧪 Experimental Evaluation

VaultBox includes an evaluation framework for assessing its practicality, resource efficiency, and backup reliability.

The evaluation is intended to measure the following characteristics:

| Metric | Evaluation Objective |
|---|---|
| Initial Setup Time | Measure time required to deploy and configure VaultBox. |
| Full Backup Time | Measure the duration of the initial backup. |
| Incremental Backup Time | Evaluate performance after modifying a subset of existing data. |
| Storage Efficiency | Measure deduplication across successive snapshots. |
| Memory Overhead | Measure idle and peak container memory consumption. |
| CPU Utilization | Observe resource usage during backup execution. |
| Restore Integrity | Verify restored data against original datasets. |
| Alert Responsiveness | Measure notification delivery after simulated failures. |

### Test Environment

The following environment can be used as a starting point for reproducible experiments.

| Component | Test Configuration |
|---|---|
| Operating System | Ubuntu 24.04 LTS / Linux VM |
| CPU | 2 vCPU |
| Memory | 4 GB RAM |
| Container Runtime | Docker Engine |
| Orchestration | Docker Compose |
| Backup Engine | Restic |
| Management Interface | Backrest |
| Test Dataset | 1 GB mixed files and database records |

Record exact software versions, hardware specifications, and dataset characteristics for every experiment.

### 📊 Results Template

The following table is intentionally left with placeholders until actual experiments have been conducted.

| Evaluation Metric | Baseline | VaultBox | Notes |
|---|---|---|---|
| Initial Setup Time | [TBD] | [TBD] | Time to working backup |
| Initial Backup Size | [TBD] | [TBD] | First full snapshot |
| Initial Backup Duration | [TBD] | [TBD] | Full backup execution |
| Incremental Backup Size | [TBD] | [TBD] | After 5% data modification |
| Incremental Backup Duration | [TBD] | [TBD] | Subsequent snapshot |
| Idle Memory Usage | [TBD] | [TBD] | Container memory |
| Peak Memory Usage | [TBD] | [TBD] | During backup |
| Restore Integrity | [TBD] | [TBD] | Checksum / database validation |
| Failure Notification | [TBD] | [TBD] | Alert delivery time |

**Note:** No empirical performance claims are made until the measurements have been collected and independently verified.

### 🧬 Restore Integrity Testing

A successful backup is not necessarily a successful recovery.

VaultBox should be evaluated through actual restoration tests.

Suggested validation procedure:

1. Create a backup snapshot.
2. Modify or remove selected source files.
3. Restore the snapshot into a separate directory.
4. Compare restored files using SHA-256 checksums.
5. Import database dumps into temporary database instances.
6. Compare database row counts and relevant records.
7. Record the restoration result.

Example checksum verification:

```bash
sha256sum original-file restored-file
```

A successful verification should produce matching checksums for unchanged source content.

---

## 🔄 Backup and Recovery Workflow

```mermaid
flowchart TD
    A["Start Backup"]
    B["Execute Pre-Backup Hooks"]
    C{"Database Dumps Successful?"}
    D["Abort / Report Failure"]
    E["Stage Database Dumps"]
    F["Run Restic Backup"]
    G{"Backup Successful?"}
    H["Send Failure Notification"]
    I["Create Encrypted Snapshot"]
    J["Verify Snapshot"]
    K["Backup Complete"]

    A --> B
    B --> C
    C -->|No| D
    C -->|Yes| E
    E --> F
    F --> G
    G -->|No| H
    G -->|Yes| I
    I --> J
    J --> K
```

The intended workflow ensures that database preparation happens before snapshot creation.

If a required database export fails, the backup process should not silently continue as though a valid database backup had been created.

---

## ⚖️ Comparison with Existing Approaches

VaultBox is designed to provide a middle ground between manually maintained scripts and complex enterprise backup platforms.

| Capability | Manual Cron + Tar | Cloud Snapshots | Enterprise Suites | VaultBox |
|---|---|---|---|---|
| Automated Scheduling | Yes | Yes | Yes | Yes |
| Client-Side Encryption | Optional | Provider-dependent | Yes | Yes |
| Deduplication | Limited | Provider-dependent | Yes | Yes |
| Database Dump Hooks | Manual | Usually external | Often supported | Yes |
| Containerized Deployment | Optional | Provider-dependent | Optional | Yes |
| Web-Based Management | No | Yes | Yes | Yes |
| Configuration Complexity | Medium | Low | High | Low |
| Self-Hosted Storage | Yes | Usually no | Depends | Yes |

*This is a high-level architectural comparison, not a controlled performance benchmark. Capabilities vary across individual products and configurations.*

---

## ⚠️ Limitations

VaultBox prioritizes simplicity, portability, and reproducibility over enterprise-scale orchestration.

Current design limitations include:

- **Single-Host Focus:** The Docker Compose deployment targets individual Linux hosts, VPS instances, and homelab environments rather than large Kubernetes clusters.
- **Password Loss Risk:** Losing the Restic repository password may result in permanent loss of access to encrypted backups.
- **Storage Dependency:** Backup reliability depends on the availability and configuration of the selected storage backend.
- **Database Compatibility:** Database dump behavior depends on engine versions, permissions, transaction models, and available client utilities.
- **Recovery Verification:** Backup success alone does not guarantee successful restoration. Periodic restore testing is essential.
- **Credential Management:** Users remain responsible for secure credential storage, least-privilege access, and credential rotation.
- **Docker Socket Exposure:** Using the Docker socket for database operations introduces additional host-security considerations.

---

## 🗺️ Roadmap

The following features represent potential future development directions.

- [ ] 🐳 Improve one-command deployment and initialization.
- [ ] 🔐 Add improved secret-management support.
- [ ] 🗄️ Expand database backup compatibility.
- [ ] ☁️ Add more remote storage configuration examples.
- [ ] 🔔 Expand Discord, Slack, and Telegram notification templates.
- [ ] 🧪 Implement automated restore verification.
- [ ] 📊 Add backup performance reporting.
- [ ] 🖥️ Develop an interactive CLI bootstrapper.
- [ ] 📦 Provide additional deployment examples.
- [ ] 📖 Expand troubleshooting and recovery documentation.

---

## 🤝 Contributing

Contributions, suggestions, bug reports, and improvements are welcome!

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test the relevant backup and restoration workflows.
5. Submit a pull request.

```bash
git clone https://github.com/SamipPandey/vaultbox.git

cd vaultbox

git checkout -b feature/your-feature-name
```

For major changes, consider opening an issue first to discuss the proposed implementation.

---

## 🎓 Project Information

| Field | Details |
|---|---|
| Project Name | VaultBox |
| Full Title | A Lightweight, Containerized Framework for Automated, Encrypted, and Database-Consistent Backups |
| Author | Samip Pandey |
| Date | December 2026 |
| Repository | [SamipPandey/vaultbox](https://github.com/SamipPandey/vaultbox) |
| Primary Technologies | Docker, Docker Compose, Restic, Backrest, Shell |
| Project Category | Backup Automation / Data Protection / Self-Hosting |

### Abstract

Containerized self-hosting has simplified the deployment of web applications, databases, and personal services. However, configuring automated, encrypted, and database-safe backups remains error-prone for individual developers, small teams, and homelab operators.

Manual shell scripts can fail because of scheduling drift, direct copies of active database volumes risk inconsistent snapshots, and enterprise backup platforms can introduce unnecessary operational complexity.

This project presents **VaultBox**, a lightweight and reproducible Docker Compose framework combining Backrest, Restic, and pre-backup database export hooks for PostgreSQL, MySQL/MariaDB, and SQLite.

By isolating user configuration inside a centralized `.env` file, VaultBox aims to standardize secure backup workflows without requiring users to repeatedly modify orchestration files.

The framework is designed for evaluation on a representative Linux host or virtual machine, with an experimental methodology covering setup time, resource overhead, storage deduplication, restoration integrity, and notification responsiveness.

---

## 📚 References

1. **Restic Documentation** — [https://restic.readthedocs.io/](https://restic.readthedocs.io/)
2. **Backrest GitHub Repository** — [https://github.com/garethgeorge/backrest](https://github.com/garethgeorge/backrest)
3. **Docker Documentation** — [https://docs.docker.com/](https://docs.docker.com/)
4. **Docker Compose Documentation** — [https://docs.docker.com/compose/](https://docs.docker.com/compose/)
5. **PostgreSQL Documentation** — [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
6. **MySQL Reference Manual** — [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)
7. **SQLite Backup Documentation** — [https://www.sqlite.org/backup.html](https://www.sqlite.org/backup.html)

---

<p align="center">
  <h3>🛡️ VaultBox — Your Data. Your Backups. Your Control.</h3>
  <strong>Built with ❤️ by Samip Pandey</strong>
  <br/>
  <a href="https://github.com/SamipPandey/vaultbox">⭐ Star the Repository on GitHub</a>
</p>

## 📜 License

VaultBox is open-source software licensed under the **MIT License**.

Copyright (c) 2026 Samip Pandey

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

**Full License:** [MIT License](LICENSE)
