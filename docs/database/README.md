# HENDY Game Server — database documentation

## Legacy database mapping (review required)

| Document | Purpose |
|---|---|
| [Legacy schema inventory](legacy-schema-inventory.md) | Counts all 53 source tables, columns, declared primary keys, secondary indexes and dump INSERT presence. |
| [Legacy → HENDY mapping](legacy-to-hendy-mapping.md) | Maps all 53 tables into the proposed HENDY domain model; includes account, character, inventory, economy, relations, import order and decisions requiring approval. |

## Review status

- [x] Read the full legacy SQL schema and inventory 53 table definitions.
- [x] Record all 11 declared foreign keys.
- [x] Mark inferred relationships separately from enforced foreign keys.
- [x] Map all 53 legacy tables to proposed target domains.
- [x] Document account credential handling, player-field decomposition, inventory invariants and economy controls.
- [ ] Inspect authoritative game source serializers for every legacy TEXT/LONGTEXT payload.
- [ ] Confirm currency names, units, balances and ownership.
- [ ] Locate the authoritative applied V1–V6 migration history or approve a baseline strategy.
- [ ] Approve the mapping and data retention/security rules.
- [ ] Design/implement V7+ DDL and data migration only after approval.
- [ ] Run repeatable staging migration and data reconciliation.

## Important constraints

This branch contains documentation only. It does not modify the legacy SQL dump, create database migrations, import data, or deploy the server.

The mapping is a draft. Field names are not sufficient proof of gameplay semantics. All uncertain data formats and business rules must be verified against the authoritative game code and operational rules.

The `hendy` dump contains sensitive account/payment-related data and must not be copied into public docs, CI artifacts, issue comments or migration fixtures. Use anonymized staging data.

## Versioning gate

The inspected `main` branch currently has no V1–V6 migration files. The next migration number must be selected only after the actual migration history of the active HENDY database is located and verified. Do not assume V7 is safe merely because an earlier local working copy used that number.
