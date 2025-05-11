**DataDemocrat Architecture – Key Learnings and Governance Decisions**

**1. Platform Purpose**
DataDemocrat (DD) is an open-source data mesh governance layer for on-premise environments, providing self-service access, table discovery, and federated query enablement through Trino, Hive, Greenplum, and Teradata.

**2. Technical Access vs Ownership Authority**

* DD needs full **read-level access** to storage (S3, HDFS) and catalogs (Trino, Hive) to support table discovery, profiling, and federated querying.
* Actual **data access control** decisions should remain with **data owners** (Sales, Finance, etc.), not IT or the DD platform team.

**3. Ownership Mapping Model**

* A central **ownership catalog** must map each table to its domain owner, approval group, and access policy.
* Fields: `table_fqn`, `owner_domain`, `approver_group`, `storage_path`, `engine_target`, `request_policy`

**4. Request Workflow**

* Users authenticate via JWT/LDAP.
* Access requests are submitted via DD API or frontend.
* Routed to domain stewards for approval.
* On approval, access is granted through engine-specific adapters (Trino, Hive, Greenplum, etc.).

**5. Enforcement Adapters (v2 goal)**

* Abstracted enforcement layer using pluggable adapters:

  * Trino: rules.json or Ranger
  * Hive: Ranger or Sentry
  * Greenplum: SQL GRANTs via JDBC
  * Teradata: Role-based access via CLI/JDBC

**6. Backend Evaluation**

* PostgreSQL is selected as the primary metadata store.
* Considered alternatives:

  * SQLite: Dev only
  * etcd: Not query-friendly
  * Microservice + PostgreSQL: Chosen for long-term separation of concerns

**7. PostgREST Evaluation**

* Considered for HTTP-based DML over PostgreSQL.
* FastAPI preferred for full control and extensibility.

**8. UI and API Layer**

* Frontend will be used for browsing catalog, submitting access requests, and steward approvals.
* FastAPI will expose secure endpoints and enforce business logic.

**9. Metadata Discovery Strategy**

* Instead of maintaining a local copy of full metadata, DD will perform **on-demand metadata resolution** via REST APIs when users browse the discovery UI.
* Supported metadata sources include OpenMetadata, Apache Atlas, Informatica EDC, Amundsen, and future connectors (e.g., DataHub).
* If a customer has no metadata system, DD will fall back to lightweight crawling or manual table registration.
* This approach reduces storage footprint, avoids sync issues, and minimizes deployment burden.

**Next Steps**

* Define PostgreSQL schemas for `catalog_tables`, `access_requests`, `access_grants`, `table_ownership`.
* Start with Trino enforcement only; extend to other engines in v2.
* Plan integration with Vault or Kubernetes secrets for engine credential management.
