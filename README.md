## Hi, I'm Amar 👋

Engineering manager for integration and data platforms, with 15+ years of building and leading. I lead distributed
engineering teams across multiple time zones, and I still like to get my hands on the architecture: event
streaming, change data capture, microservices, and the analytics that sit on top of them.

**What I care about as a manager:** teams that ship small changes often and safely, handoffs across time zones
that don't cost a day, decisions written down, and engineers who grow into owners.

### Featured projects

**Start here:** the [end-to-end order platform](https://github.com/amarmanthena/cdc-order-pipeline/tree/main/e2e) runs
three of these repos as one system with a single `docker compose`. Orders placed through .NET services flow into a
legacy SQL Server, out through change data capture, and into tested dbt marts. You can follow one order through every stop.

| Project | What it shows | Stack |
|---|---|---|
| [cdc-order-pipeline](https://github.com/amarmanthena/cdc-order-pipeline) | Streaming SQL Server changes through Kafka, enriched in flight, with correct handling of updates and deletes | Debezium, Kafka, Kafka Streams, Spring Boot, Postgres |
| [dbt-snowflake-order-analytics](https://github.com/amarmanthena/dbt-snowflake-order-analytics) | Turning CDC logs into tested analytics tables: SCD2 history, point-in-time joins, incremental models. [Browse the live dbt docs](https://amarmanthena.github.io/dbt-snowflake-order-analytics/) | dbt, Snowflake, DuckDB for CI |
| [dotnet-outbox-orders](https://github.com/amarmanthena/dotnet-outbox-orders) | Services that never lose or duplicate an event, traced end to end | .NET 8, EF Core, Kafka, OpenTelemetry, Azure Bicep |
| [em-playbook](https://github.com/amarmanthena/em-playbook) | How I run 1:1s, US and India handoffs, onboarding and incident reviews, plus a DORA metrics tool | Markdown, Python |
| [ssrs-rdl-mapper](https://github.com/amarmanthena/ssrs-rdl-mapper) | A Claude skill that maps SSRS reports to their subreports, datasets, queries and parameter flow, as JSON, Markdown and a Mermaid diagram | Python, Claude Agent Skills, SSRS RDL |

### Tech I work with

**Languages and frameworks:** C#/.NET, Java/Spring Boot, TypeScript/Angular, SQL, Python
**Data and streaming:** Kafka, Kafka Streams, Debezium CDC, dbt, Snowflake, SQL Server, Postgres
**Cloud and delivery:** Azure, AWS, Docker, GitHub Actions, GitLab CI, OpenTelemetry, Datadog
**Also exploring:** agentic AI for engineering workflows, including Claude skills for legacy report migration

### Learning

M.S. in Analytics at Georgia Tech (in progress). M.S. in Computer Science, Florida International University.

### Get in touch

I'm open to engineering manager roles in integration and data engineering.
