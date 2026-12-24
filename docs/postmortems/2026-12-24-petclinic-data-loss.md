# Petclinic data loss

**Date** 2026-12-24

## Incident report

A user tried to add a visit and could not find the owner they had added earlier and saw unfamiliar entries in the Owners list.

## Investigation and findings

I found that Petclinic reloaded its schema and data on every restart because of `spring.sql.init.mode=always` setting inside [application.properties](/backend/src/main/resources/application.properties) hence why user saw unfamiliar entries. Those unfamiliar entries came from the [seed data](/backend/src/main/resources/db/postgres/data.sql) which got applied after each restart. This behavior is useful in a local development environment but not in environments where data persistence is important.

I added test data into the Owner section, restarted the Petclinic compose application and verified that after restart test data persisted.

## Actions taken

Added Flyway to manage the PostgreSQL schema and disabled sample data seeding. A fresh Petclinic deployment now starts with the schema only. For the existing PostgreSQL database, Flyway records the current schema as version `1` on the first rollout, and Petclinic continues using the saved records.