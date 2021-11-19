# Database

- [] Check performance of long table design
- [] Should manual edits be cached while a edit session is live or each modification entered into the `manualcheck` immediately (aka is it possible to cache db edits with `sqlalchemy`/ `sqlmodel`)?
- [] Do we need a materialised view of `sensible` data columns for easier and faster data handling (i.e. the 15 micromet slow response variables that are actually used)?

# Expectations

- [] How to manage expectations best? External in DVC+S3 or embedded in the `timescaledb` in a JSON or JSONB field? My preference would be to have a single source of thought, but are there `great expectations` library/ design implications that speak against this?
- [] Should the workflow of creating expectations be regulated or is a free flow format better (i.e. design expectations from a `Jupyter notebook` using data samples obtained from the live `timescaledb`)?

# Testing

- [] How to best mock a database (use `sqlite`, is this possible with the `PostgreSQL` specific code (i.e. ENUMs etc.))?
- [] How to implement good integration tests?
