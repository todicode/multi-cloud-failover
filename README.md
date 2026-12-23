# Multi-Cloud Failover

This lab runs a FastAPI issue tracker on two independent K3s clusters. AWS starts as the writer. If EC2 fails, a Python controller on Azure coordinates failover, rebuilds AWS as a standby, and switches writes back after the databases synchronize.

## Cloud architecture

[![AWS and Azure K3s clusters with Route 53 routing, PostgreSQL WAL replication over WireGuard, and an Azure recovery controller](images/multi-cloud-recovery-overview.png)](images/multi-cloud-recovery-overview.png)

The diagram shows the initial roles in the cloud lab. The test infrastructure has since been removed. To run the application locally, see [Quick start](#quick-start).

- **Requests.** Route 53 answers DNS queries based on writer health at `/health/database`. The browser connects directly to the selected Traefik ingress over HTTPS.
- **Replication.** PostgreSQL 17 streams WAL asynchronously over WireGuard. During AWS rejoin, Azure sends data back to AWS.
- **Service routing.** Traefik routes requests through `issues-app:80` to FastAPI on port 8080. FastAPI connects through `postgres:5432`, whose EndpointSlice points to the local WireGuard address.

## Automated recovery

The [Azure controller](scripts/cloud/recovery.py) coordinates the following three phases. Select any diagram to view it at full size.

### 1. Failover from AWS to Azure

The watcher requires three consecutive failure observations and confirms EC2 has stopped before promoting Azure. The times below are cumulative measurements from the EC2 stop request in run B02.

[![Failover in B02 from failure detection and EC2 fencing to the first successful write through the shared hostname](images/failover-automation/aws-to-azure.png)](images/failover-automation/aws-to-azure.png)

### 2. AWS rejoin

After verifying a write through the shared hostname, the controller starts the 300-second minimum Azure writer window and restarts EC2. A boot guard keeps the old writer offline while the worker rebuilds AWS as a standby on a fresh volume.

[![AWS rejoin with K3s boot guard, a fresh PVC, a base backup from Azure and streaming verification](images/failover-automation/aws-rejoin.png)](images/failover-automation/aws-rejoin.png)

### 3. Failback to AWS

Once the minimum window has elapsed and replication checks pass, the controller pauses Azure writes and waits for AWS to replay the final WAL position. It stops PostgreSQL on Azure while keeping the watcher online, promotes AWS, verifies writes and rebuilds Azure as the standby.

[![Failback through a WAL replay barrier, Azure database fencing, AWS promotion and Azure standby restoration](images/failover-automation/azure-to-aws.png)](images/failover-automation/azure-to-aws.png)

## Project status

| Capability | Status |
|---|---|
| Issues application and PostgreSQL persistence | Implemented |
| Primary/standby streaming replication | Validated locally and across AWS/Azure over WireGuard |
| Shared URL and write-aware routing | Validated locally |
| Switchover, failover, rejoin, and failback | Validated locally |
| Local watcher and read/write probes | Validated locally |
| Linux AMD64 application image and two containerized web instances | Validated locally |
| API/PostgreSQL tests and Linux AMD64 image build on GitHub Actions | Validated |
| GHCR image publication | Validated |
| Published image pull and runtime/database checks | Validated locally |
| Published image verification on a separate CI runner | Validated |
| AWS VPC, subnet, Internet Gateway, and public routing with Terraform | Deployment validated; recreated for Stage 5 |
| AWS host Security Group and SSH/HTTP/HTTPS rules | Deployment validated; recreated for Stage 5 |
| AWS EC2, SSH Key Pair, and Elastic IP | Recreated; status checks and SSH validated |
| AWS single-node K3s cluster | Node Ready, system Pods and StorageClass verified |
| Azure Resource Group, VNet, subnet, and NSG with SSH/HTTP/HTTPS rules | Deployment validated; recreated for Stage 5 |
| Azure Static Public IP, NIC, and Ubuntu VM | Recreated; VM state and SSH validated |
| Azure single-node K3s cluster | Node Ready, system Pods and StorageClass verified |
| WireGuard tunnel between AWS and Azure | Peer handshakes, tunnel routes, and bidirectional ping verified |
| Cloud application deployment | Same image digest on both K3s clusters; HTTP, database roles, issue/comment/history replication, and standby write rejection verified |
| Cloud DNS and HTTPS | Route 53 delegation, origin/shared hostname TLS, writer health checks, and failover records validated |
| Certificate renewal integration | Certbot timers and renewal dry-runs with Kubernetes TLS Secret deploy hooks validated on both clouds |
| Cloud traffic failover and recovery | Manual AWS-to-Azure failover, AWS rejoin, controlled failback, and Azure rejoin functionally validated |
| Automatic cloud failover controller | Azure-hosted systemd watcher validated through EC2-loss detection, confirmed stopped state, promotion, writer verification, and DNS/data checks |
| Automated recovery | EC2 restart, AWS rejoin, controlled failback and Azure standby restoration validated on cloud VMs |
| [External monitoring](docs/instruction/giaidoan8_giam_sat_doc_lap.md) | Blackbox Exporter, Prometheus and Grafana monitored both origins and the shared hostname |

### Recovery measurements

Across [three paired EC2 stop drills](docs/instruction/giaidoan9_do_va_so_sanh_failover.md), the first successful write after the stop request arrived **72.8 seconds earlier on average** with Azure standby. Including failback, total write downtime was longer in two of three pairs. The AWS-only baseline included manual K3s startup.

All 2,635 acknowledged writes were present after the six runs. Asynchronous replication still allows data loss if the primary fails before sending its latest WAL.

## Features

- Create, update, close, and reopen issues; add comments and inspect activity history.
- Preserve browser drafts, reject stale edits, and handle retries using request IDs.
- Replicate database changes from the primary to a read-only standby.
- Fence the previous writer before promoting a standby and switching application traffic.
- Rebuild a failed database on a new volume while retaining its previous data volume.
- Measure read/write outages, latency, errors, and missing acknowledged writes.

## Local architecture

```mermaid
flowchart LR
    Browser[Browser] --> Proxy[Shared HTTP proxy :8190]
    Proxy --> PrimaryApp[FastAPI AWS simulation :8180]
    Proxy -. After promotion .-> StandbyApp[FastAPI Azure simulation :8181]
    PrimaryApp --> PrimaryDB[(PostgreSQL primary :56432)]
    StandbyApp --> StandbyDB[(PostgreSQL standby :56433)]
    PrimaryDB -- Asynchronous WAL streaming --> StandbyDB
```

The AWS and Azure labels identify simulated environments running on one development machine. Database containers communicate through a Docker network; application processes connect through published localhost ports. The proxy changes its destination only after the new writer has been verified.

The [container packaging guide](docs/instruction/giaidoan2_docker_hoa_ungdung.md) also runs the application as two containers from the same image, using host ports 8280 and 8281 and connecting directly to the database services over `mcf-todicode_default`. This validates packaging and replication through the containerized application; the shared proxy above belongs to the Stage 1 recovery lab.

## Quick start

Prerequisites: Windows PowerShell, Python 3.12, Git, and Docker Desktop running Linux containers.

```powershell
git clone https://github.com/todicode/multi-cloud-failover.git
Set-Location multi-cloud-failover
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

. .\scripts\local\Use-LocalLab.ps1
.\.venv\Scripts\python.exe scripts/local/local_replication.py setup
.\.venv\Scripts\python.exe scripts/local/local_replication.py start-web
.\.venv\Scripts\python.exe scripts/local/local_replication.py start-proxy
.\.venv\Scripts\python.exe scripts/seed_demo.py --url http://127.0.0.1:8190
```

Open **[http://127.0.0.1:8190/issues.html](http://127.0.0.1:8190/issues.html)**.

| Endpoint | Purpose |
|---|---|
| `127.0.0.1:8190` | Shared application URL |
| `127.0.0.1:8180` | AWS application simulation |
| `127.0.0.1:8181` | Azure application simulation |
| `127.0.0.1:56432` | Initial PostgreSQL primary |
| `127.0.0.1:56433` | Initial PostgreSQL standby |

Run `Use-LocalLab.ps1` in each new local-lab terminal. It selects the `mcf-todicode` Docker project and configures ports, database access, and UTF-8. Use `setup` for the initial topology; after promotion, follow the [recovery runbook](docs/DISASTER_RECOVERY.md).

## Validation

With the local AWS database acting as primary:

```powershell
. .\scripts\local\Use-LocalLab.ps1
$env:TASKFLOW_DB_TESTS = '1'
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe scripts/local/check_local_lifecycle.py
```

The local test suite passed **19 tests**. The lifecycle check passed repeated switchover/failback cycles, interrupted recovery, standby write rejection, retry handling, data/history comparisons, and watcher-triggered failover after an abrupt database stop. Lifecycle checks use an isolated Docker project and separate ports.

The application image was built for Linux AMD64 and run as `appuser` in two containers using the same image ID. Local checks confirmed HTTP endpoints, primary/standby connectivity, and manual issue/comment replication through the containerized web instances.

The [accepted CI run](https://github.com/todicode/multi-cloud-failover/actions/runs/42080473436) passed API/PostgreSQL tests, image build/publication, and verification on a separate runner. That runner pulled by digest, checked the image revision and default user, started the application, and checked liveness, version, and static UI over HTTP. The [Stage 3 guide](docs/instruction/giaidoan3_ci_va_container_registry.md) records the accepted commit and image digest.

## Scripts

- [scripts/local/](scripts/local/) contains the Docker Compose recovery lab, local watcher, lifecycle checks, and PowerShell helpers.
- [scripts/cloud/](scripts/cloud/) contains the Azure-hosted recovery controller and its [failover](scripts/cloud/failover/), [rejoin](scripts/cloud/rejoin/), and [failback](scripts/cloud/failback/) workflows.
- [probe_failover.py](scripts/probe_failover.py), [seed_demo.py](scripts/seed_demo.py), and [watcher_core.py](scripts/watcher_core.py) provide shared HTTP tools and watcher decision logic.

## Documentation

- [Project requirements and acceptance criteria](docs/PROJECT_REQUIREMENTS.md)
- [Stage 1: local application and database instructions](docs/instruction/giaidoan1_ungdung_database_local.md)
- [Stage 2: application container packaging](docs/instruction/giaidoan2_docker_hoa_ungdung.md)
- [Stage 3: CI and container registry instructions](docs/instruction/giaidoan3_ci_va_container_registry.md)
- [Stage 4: AWS/Azure infrastructure with Terraform](docs/instruction/giaidoan4_ha_tang_aws_azure_terraform.md)
- [Stage 5: K3s and cloud workloads](docs/instruction/giaidoan5_k3s_va_trien_khai_workload.md)
- [Stage 6: DNS and HTTPS](docs/instruction/giaidoan6_dns_va_https.md)
- [Stage 7: full automatic recovery cycle and cloud acceptance](docs/instruction/giaidoan7_failover_va_phuc_hoi.md#stage7-automatic-acceptance)
- [Kubernetes manifests grouped by component](deploy/kubernetes/)
- [Architecture and consistency model](docs/ARCHITECTURE.md)
- [Local setup and operations](docs/LOCAL_DEVELOPMENT.md)
- [Failover and recovery runbook](docs/DISASTER_RECOVERY.md)
- [Database schema](database/README.md)
- [Implementation roadmap](docs/ROADMAP.md)

## Scope and limitations

Asynchronous replication can lose the most recent acknowledged writes during an unplanned failure. The local environment does not model independent cloud failure domains, DNS propagation, or cloud API availability. Replication does not replace backups. The application has no authentication or authorization; database credentials in the local configuration are for development use.
