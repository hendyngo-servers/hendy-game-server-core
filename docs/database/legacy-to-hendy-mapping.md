# Legacy HENDY database → HENDY Game Server mapping

- Status: **DRAFT — schema/semantic review required**
- Source: `hendy` SQL dump (phpMyAdmin 5.2.1; MariaDB 10.4.32; generated 2024-10-21)
- Source repository: `hendyngo-servers/hendy-game-server-core`
- Scope: all 53 `CREATE TABLE` definitions in the dump.
- Safety: this document intentionally contains schema metadata only. It does not reproduce account rows, credentials, IP addresses, payment identifiers, or other player data.

> This is a proposed target mapping, not an executed migration. Names below describe the target domain model to implement or reconcile with the actual game source code. No V7+ SQL is created by this document.

## 1. Mapping rules

1. Preserve every legacy primary key in a dedicated `legacy_id` column (or a typed source-key mapping table) until reconciliation is signed off. Do not assume legacy IDs can be reused as new primary keys.
2. Use a source identity map such as `legacy_id_map(source_system, entity_type, legacy_id, new_id)` for entities split into multiple target tables.
3. Keep raw legacy rows only in a private, access-restricted staging area during migration. Never commit the SQL dump or anonymized-looking credentials to Git.
4. Parse legacy `TEXT/LONGTEXT` payloads with versioned parsers. Record parse failures and original payload hashes; do not silently discard malformed values.
5. Money and game currencies must be converted using explicit units and opening-balance rules. Do not infer a currency from a column name alone.
6. Mark inferred relationships as provisional until checked against the serializers, repositories, and gameplay code.
7. Use a transactional import ledger and idempotency key so a retry cannot duplicate characters, items, currency, or payments.
8. Password values from the dump must not be copied into the new credential store. Use forced password reset or a reviewed one-way credential migration that can be proven safe for the actual legacy hash format.

## 2. Complete table mapping (53/53)

| # | Legacy table | Domain | Proposed HENDY target(s) | Migration treatment | Confidence |
|---:|---|---|---|---|---|
| 1 | `account` | Identity/security/economy | `accounts`, `account_credentials`, `account_roles`, `account_security_events`, `wallet_accounts`, `account_reward_state` | Split identity, credential state, role, security/audit and account-level balance/reward attributes. Preserve legacy account ID in mapping. Reconcile currency columns before posting opening balances. | High for identity; low for ambiguous balances |
| 2 | `achievement` | Achievement definitions | `achievement_templates` | Convert definition rows; confirm whether each row is a template or a global progress record from game code. Player progress belongs in `character_achievements`. | Medium |
| 3 | `admin_follow` | Admin/player operations | `admin_actions`, `admin_action_targets` | Convert each buff/target action to an auditable command record. Resolve admin and target names to account/character IDs; retain expiry/time and item/option parameters. No PK exists in source: derive a migration row key, not a business identity. | Medium |
| 4 | `baiviet_hoangvietdung` | Community content | `community_posts` | Map author reference to account/character after resolving the source `account_id` text values. Separate title/body/status/time fields. | Medium |
| 5 | `bg_item_template` | World/visual assets | `background_item_templates` | Convert image/layer/offset metadata; validate referenced image assets and coordinate units. | High |
| 6 | `caption` | Localization/content metadata | `captions` or `localized_strings` | Preserve legacy IDs and names; identify locale and usage from client/server code before normalizing. | Medium |
| 7 | `card` | Payment catalog | `payment_methods` or `recharge_card_products` | Treat as legacy top-level card provider/type catalog, not a payment transaction. Confirm exact meaning of `status` and promotion flag. | Medium |
| 8 | `card_detail` | Payment catalog | `recharge_products` | Map denomination and currency/bonus fields; FK to migrated card method. Preserve price unit and `thoi_vang` conversion rule. | High for FK; medium for currency semantics |
| 9 | `clan_sv1` | Social/world | `clans`, `clan_metadata` | Merge server-specific table into a shared clan model with `world_id`/realm scope. Parse `members` list into `clan_members`; move level/power/points and event state to typed columns/tables. | Medium |
| 10 | `clan_sv2` | Social/world | `clans`, `clan_metadata` | Same mapping as `clan_sv1`; tag each row with the correct source world. Do not merge rows solely by clan name. | Medium |
| 11 | `cmt_hoangvietdung` | Community content | `community_post_comments` | Resolve `baiviet_id` to post and `khach_id` to account/character. Both are text in source; clean and report unresolved references. | Medium |
| 12 | `comment` | Community content | `question_comments` | Preserve declared FK to `post_question.question_id`; normalize author only if source code/data supplies it. | High for post relation |
| 13 | `dhvt_template` | Game activity config | `activity_templates` | Convert cup/time/gem/gold and start/limit values into typed settings; confirm units and activity lifecycle. | Medium |
| 14 | `flag_bag` | Item/cosmetic catalog | `cosmetic_templates` or `flag_templates` | Convert name, icon data, icon ID and prices. Confirm whether this is a cosmetic, bag flag, or collectible before final naming. | Medium |
| 15 | `gidtcode_history` | Gift-code audit | `gift_code_redemptions` | Resolve player ID and code; preserve redemption time. Deduplicate only with confirmed natural key; source lacks uniqueness constraints. | Medium |
| 16 | `giftcodeviet` | Rewards | `gift_codes`, `gift_code_rewards` | Convert code, usage limit and item payload. Parse `Item` using the actual legacy item serialization; store redemption count separately from configured limit. | High for catalog role; medium for payload |
| 17 | `head_avatar` | Character cosmetics | `head_avatar_mappings` | Convert head-to-avatar mapping; validate referenced asset IDs. | High |
| 18 | `history_event` | Event audit | `game_event_participation` or `event_score_ledger` | Resolve `name` to account/character; retain event date and points. Confirm whether rows are event definitions or player scores. | Low–medium |
| 19 | `history_gold` | Economy audit | `wallet_ledger_entries` | Treat as legacy gold history, not as authoritative opening balance by itself. Resolve player identity, transaction direction, source and timestamp if available in source code. | Medium |
| 20 | `history_receive_goldbar` | Economy audit | `wallet_ledger_entries`, `legacy_balance_reconciliations` | Resolve player ID; record before/after values and VND before/after as reconciliation evidence. Source has no PK: create an import surrogate key and preserve source row hash. | High for reconciliation purpose |
| 21 | `history_transaction` | Player trade audit | `trade_sessions`, `trade_items`, `trade_audit_events` | Parse both parties and before/after bag snapshots. Reconstruct trade item deltas only when payload format is verified; otherwise retain redacted snapshot hashes in restricted staging and mark non-reconstructable. | Medium |
| 22 | `img_by_name` | Asset catalog | `asset_catalog`, `animation_metadata` | Map image name and frame count; resolve actual files and check uniqueness/case rules. | High |
| 23 | `intrinsic` | Character progression config | `intrinsic_templates` | Convert min/max parameters, icon and gender restrictions; validate numeric ranges. | High |
| 24 | `items_web` | Web shop catalog | `shop_offers`, `shop_offer_items` | Convert VND price, item reference, slot and options. Interpret `options` via legacy serializer; distinguish an offer from the item template. | Medium |
| 25 | `item_option_template` | Item definitions | `item_option_templates` | Convert option definitions; preserve IDs for references from item_shop_option and item payloads. | High |
| 26 | `item_shop` | Game shop catalog | `shop_offers` | Convert tab, item template, sale state/type, cost and timestamps. Separate offer identity from item template identity. | High |
| 27 | `item_shop_option` | Game shop catalog | `shop_offer_options` | Convert offer-to-option join and parameter. Preserve both source IDs. Source has no PK; target uses composite unique key or generated ID after duplicate audit. | High for relationship |
| 28 | `item_template` | Item definitions | `item_templates`, `item_template_appearance`, `item_template_requirements` | Convert type, gender, description, icon, part, upgrade flag, power requirement, prices and body-part appearance. Keep price fields as catalog metadata, not player balances. | High |
| 29 | `map_template` | World definitions | `maps`, `map_zones`, `map_waypoints`, `spawn_groups`, `map_npc_spawns` | Parse `waypoints`, `mobs`, `npcs` with a versioned parser; validate coordinates, template IDs, zone counts and capacity. Keep raw source in private staging until parity passes. | High for domain; medium for payload |
| 30 | `mb_bank` | Payment ingestion | `payment_orders`, `payment_provider_events` | Normalize bank transaction ID, amount, account reference, state and timestamp. Verify provider identity and callback authenticity using external transaction logs. Never credit based only on free-text description. | Medium |
| 31 | `mob_template` | Combat/world definitions | `mob_templates`, `mob_combat_profiles` | Convert HP, movement range, speed, dart type, damage and EXP percentage. Validate units and combat formulas against game engine. | High |
| 32 | `naptien` | Payment ingestion | `payment_orders`, `payment_provider_events`, `payment_review_queue` | Map legacy recharge request fields into normalized payment state. Sensitive card/payment strings must be redacted; confirm whether status means received, verified, or credited. | Low–medium |
| 33 | `nclass` | Character/class definitions | `character_classes` | Convert class ID and display name; preserve IDs referenced by skill_template. | High |
| 34 | `npc_template` | World definitions | `npc_templates`, `npc_appearance` | Convert name and appearance IDs; validate asset references. | High |
| 35 | `part` | Asset/content definitions | `character_parts` or `asset_parts` | Convert type and data payload; identify whether `DATA` represents sprite frames, geometry or equipment composition. | Medium |
| 36 | `player` | Character state | `characters`, `character_stats`, `character_locations`, `character_inventories`, `inventory_items`, `character_equipment`, `character_skills`, `character_quests`, `character_social_links`, `character_effects`, `character_companions`, `character_achievements`, `character_progress`, `character_legacy_extensions` | Split the 50-column record by gameplay domain. Parse all serialized fields with code-backed parsers; never copy the entire row into one opaque target JSON. Resolve account/clan references and validate every item, skill, map and quest ID. | High for split requirement; medium/low for field semantics |
| 37 | `post_question` | Community content | `community_questions` | Preserve question ID, title/body/status/time and FK to account. Map author ID to new account identity. | High |
| 38 | `radar` | Gameplay definitions | `radar_templates` | Convert rank, type, template, body/name/info/options, requirements, aura; parse structured options and validate references. | Medium–high |
| 39 | `recharge_card` | Payment records | `payment_orders`, `payment_provider_events`, `wallet_ledger_entries` | Normalize card detail and account FK, status and transaction reference. Do not persist raw PIN/serial/code in the new application; redact/delete under a retention policy. Credit only once after verified settlement. | High for declared FK; low–medium for status semantics |
| 40 | `setting` | Operations/configuration | `game_settings`, `portal_settings` | Separate game runtime settings from public portal/contact data. Move secrets to secret manager; do not migrate exposed contact/provider credentials. | Medium |
| 41 | `shop` | Game shop catalog | `shops` | Convert NPC ownership and shop type. Preserve FK to NPC; add world/realm scope if needed. | High |
| 42 | `shops_web` | Web shop catalog | `shop_offers`, `shop_offer_inventory` | Convert account/user ownership, item reference and status only after source-code semantics are confirmed. It may represent user-specific storefront inventory rather than global catalog. | Low–medium |
| 43 | `shop_ky_gui` | Marketplace | `marketplace_listings`, `marketplace_listing_items`, `marketplace_orders` | Convert seller, item, price, quantity, listing flags and expiry. Resolve whether `isBuy` is listing status or completed purchase. Prevent listing the same item twice. | Medium |
| 44 | `side_task_template` | Quest definitions | `side_quest_templates`, `side_quest_level_limits` | Convert levels 1–5 limits to typed rows/columns after confirming whether values are numeric or encoded strings. | High |
| 45 | `skill_template` | Combat definitions | `skill_templates`, `class_skill_templates` | Convert class ID, skill ID, name, max points, mana rule, type, icon, damage metadata, slot and serialized skill levels. Preserve composite key `(nclass_id,id)`. | High |
| 46 | `small_version` | Client compatibility | `client_data_versions` | Convert version components; clarify x1–x4 semantics and whether these are protocol, asset or content versions. | Medium |
| 47 | `tab_shop` | Game shop catalog | `shop_tabs` | Convert shop ID, name and sort/order metadata; preserve declared FK to shop. | High |
| 48 | `task_main_template` | Quest definitions | `quest_templates` | Convert main quest ID, name and description. Preserve source ID for sub-task references. | High |
| 49 | `task_sub_template` | Quest definitions | `quest_objective_templates` | Convert parent task, name, max count, notification, NPC and map. Source has no PK; create a stable target ID and audit duplicate objectives. | High for parent relation; medium for identity |
| 50 | `trans_log` | Payment/economy audit | `payment_provider_events`, `wallet_ledger_entries`, `financial_audit_events` | Normalize event type/status/amount/date; redact serial/PIN fields. Avoid double-credit when the same transaction also exists in naptien, mb_bank or recharge_card. | Medium |
| 51 | `type_item` | Item taxonomy | `item_types` | Convert ID/name; validate item_template.TYPE values. | High |
| 52 | `type_map` | World taxonomy | `map_types` | Convert ID/name; validate map_template.type values. | High |
| 53 | `type_sell_item_shop` | Shop taxonomy | `shop_sale_types` | Convert ID/name; validate item_shop.type_sell values. | High |

## 3. Detailed account mapping

| Legacy `account` field | Target | Rule / decision |
|---|---|---|
| `id` | `accounts.legacy_account_id` + `legacy_id_map` | Preserve source ID; new PK may be generated independently. |
| `username` | `accounts.login_name` | Trim/normalize under explicit case policy; detect collisions before unique constraint. |
| `password` | `account_credentials` | Do not copy plaintext/unknown-format values. Force reset unless the hash algorithm/format is verified and safely migratable. |
| `create_time`, `update_time` | `accounts.created_at`, `updated_at` | Convert timezone explicitly; source dump session uses UTC but verify stored values. |
| `ban`, `active` | `accounts.status`, `account_restrictions` | Define mapping for each numeric value; preserve original code in migration audit. |
| `role`, `is_admin` | `account_roles`, `admin_principals` | Establish precedence and prevent a normal account from gaining admin from conflicting flags. |
| `last_time_login`, `last_time_logout`, `ip_address` | `account_security_events` | Treat IP data as restricted personal/security data with retention limits; do not use as a public profile field. |
| `point_post`, `last_post` | `community_account_stats` | Confirm units/meaning and whether counters can be rebuilt from community posts. |
| `server_login` | `account_world_preferences` or login audit | Determine whether it means selected server, last server, or server ID. |
| `thoi_vang`, `bd_player`, `vnd`, `tongnap` | `wallet_accounts`, `wallet_ledger_entries`, `account_legacy_metrics` | **Do not assume currency names, scale, or ownership.** Determine whether each value is balance, lifetime spend, promotion score or a cached metric. Create explicit opening-balance ledger entries only after reconciliation. |
| `is_gift_box`, `gift_time`, `reward` | `account_reward_state`, `reward_claims`, `inbox_rewards` | Parse reward payload and expiry; create claim rows only when claim state can be proved. |
 
## 4. Detailed player and inventory mapping

The legacy `player` row mixes character identity, runtime state, inventory, progression and social data. The target must split these aggregates.

| Legacy fields | Proposed target | Conversion notes |
|---|---|---|
| `id`, `account_id`, `name`, `gender`, `head`, `create_time` | `characters`, `character_appearance` | `account_id` must resolve to new account ID. Enforce unique character-name policy and owner FK. |
| `have_tennis_space_ship`, `violate`, `vndd`, `dhieu`, `dhtime*`, `dk_tutien`, `Tu_tien`, `dk_kethon`, `ket_hon` | `character_progress`, `character_flags`, `character_time_limited_states` | Field meanings, units, expiry and allowed state transitions require code confirmation. Do not copy opaque values into active gameplay without validation. |
| `data_point` | `character_stats` | Decode stat names, type ranges and derived-vs-authoritative values. |
| `data_location` | `character_locations` | Resolve map/zone IDs and coordinate units; invalid positions should go to recovery queue, not spawn at arbitrary coordinates. |
| `data_inventory` | `character_inventory_metadata` or split state | Inspect serializer to determine capacity, currencies, slot metadata and version. |
| `items_body` | `character_equipment`, `inventory_items` | Convert each equipped item to item instance; preserve slot and item options. |
| `items_bag`, `items_box`, `items_box_lucky_round` | `inventories`, `inventory_items` | Use inventory type (bag/box/lucky box) and slot as attributes. Every unique instance gets one stable `item_instance_id`. |
| `data_item_time`, `data_item_time_sieucap` | `character_effects`, `item_instance_expiries` | Convert duration/expiry using known time semantics; avoid extending expired effects due timezone conversion. |
| `data_intrinsic` | `character_intrinsics` | Resolve intrinsic template ID and parameters. |
| `skills`, `skills_shortcut` | `character_skills`, `character_skill_loadouts` | Resolve class/skill template; validate learned level and shortcut references. |
| `data_task`, `data_side_task`, `nhiemvu_chienthan` | `character_quests`, `character_quest_objectives` | Decode quest identifiers/objective counters and reconcile completed tasks with templates. |
| `info_achievement` | `character_achievements` | Map achievement IDs and progress; do not treat template table rows as player progress. |
| `friends`, `enemies` | `character_social_links` | Resolve names/IDs to character references; reject self-links and duplicates. |
| `clan_id_sv1`, `clan_id_sv2` | `clan_members` | Convert to one realm-aware membership model; verify clan membership lists against player-side clan IDs. |
| `pet`, `data_mabu_egg`, `Thu_TrieuHoi` | `character_companions`, `companion_progress` | Confirm whether fields represent pet state, egg lifecycle, or summon state; preserve timers and owner link. |
| `pointPvp`, `info_phoban`, `data_black_ball`, `data_card`, `NguHanhSonPoint` | `character_activity_progress`, `character_collection_progress` | Decode each feature separately. Keep feature-specific versioned parsers. |
| `data_magic_tree`, `data_dua`, `Tai_xiu`, `data_charm`, `dao_lu` | Feature-specific tables, e.g. `character_magic_tree`, `character_event_progress` | Names are insufficient to infer schemas. Do not migrate until each format and gameplay rule is inspected. |

### Inventory invariants

- One legacy item occurrence must become at most one target item instance.
- Two identical-looking items may still be distinct instances; do not deduplicate by template ID alone.
- Preserve enhancement level, options, quantity, binding, durability, expiry and provenance when present in legacy payloads.
- Item ownership must be exclusive: equipped, bag, storage, market listing, trade escrow or destroyed—never multiple states at once.
- If an item payload cannot be parsed, place it in a quarantine record with source character ID, source field, slot/index, parser version and payload hash; do not silently drop it.
- Validate total counts by character and inventory type before and after migration.

## 5. Economy mapping and safeguards

| Legacy source | Target | Reconciliation requirement |
|---|---|---|
| `account.thoi_vang`, `account.bd_player`, `account.vnd`, `account.tongnap` | `wallet_accounts`, `wallet_ledger_entries`, `account_legacy_metrics` | Identify exact unit, owner, balance-vs-lifetime semantics and relation to character currencies. |
| `player.vndd` | Wallet or character legacy metric | Resolve whether it is a spendable balance, purchased credit, display value or cached aggregate. |
| `history_gold` | `wallet_ledger_entries` | Determine transaction direction/reason and join key; source rows alone may not reconstruct balances. |
| `history_receive_goldbar` | `wallet_ledger_entries`, `legacy_balance_reconciliations` | Use before/after columns as reconciliation evidence, not duplicate credits. |
| `history_transaction` | `trade_sessions`, `trade_items`, `trade_audit_events` | Rebuild only after parsing both before/after inventory snapshots. |
| `card`, `card_detail` | `payment_methods`, `recharge_products` | Catalog only; do not treat as proof of payment. |
| `recharge_card`, `naptien`, `mb_bank`, `trans_log` | `payment_orders`, `payment_provider_events`, `financial_audit_events` | Build a cross-source transaction identity; avoid double-credit and retain provider verification evidence. |
| `giftcodeviet`, `gidtcode_history` | `gift_codes`, `gift_code_rewards`, `gift_code_redemptions` | Enforce one-time/limited-use rules transactionally; prevent redemption replay. |
| `shop_ky_gui`, `items_web`, `shops_web` | `marketplace_listings`, `shop_offers`, `marketplace_orders` | Determine seller ownership, purchase completion and escrow semantics. |

### Economy rules required before migration

1. Define each currency separately (e.g. gold, gem, thoi-vang, VND credit); never combine columns because they appear to be numeric.
2. Use integer minor units for fiat amounts and a sufficiently wide integer type for game currencies; do not use floating-point for balances.
3. Treat the ledger as append-only. Corrections are compensating entries, not in-place edits.
4. Opening balances require a signed reconciliation report and one idempotent opening-balance entry per wallet/currency.
5. A payment may credit a wallet only after provider verification and a unique provider transaction reference.
6. Cross-table duplicates among `naptien`, `mb_bank`, `recharge_card` and `trans_log` must be matched before import.
7. Trades and marketplace sales must atomically move both items and currency, with escrow/recovery behavior defined.
8. Preserve lifetime top-up/spend metrics separately from spendable balance.

## 6. Relationship inventory

### Declared foreign keys (11)

| Child | Column | Parent | Parent column |
|---|---|---|---|
| `player` | `account_id` | `account` | `id` |
| `post_question` | `account_id` | `account` | `id` |
| `recharge_card` | `account_id` | `account` | `id` |
| `card_detail` | `card_id` | `card` | `card_id` |
| `recharge_card` | `card_detail_id` | `card_detail` | `card_detail_id` |
| `comment` | `question_id` | `post_question` | `question_id` |
| `shop` | `npc_id` | `npc_template` | `id` |
| `tab_shop` | `shop_id` | `shop` | `id` |
| `item_shop_option` | `item_shop_id` | `item_shop` | `id` |
| `item_shop_option` | `option_id` | `item_option_template` | `id` |
| `skill_template` | `nclass_id` | `nclass` | `id` |

### Likely logical links — verify with source code and data

- `player.clan_id_sv1` → `clan_sv1.id`; `player.clan_id_sv2` → `clan_sv2.id`
- `item_shop.tab_id` → `tab_shop.id`; `item_shop.temp_id` → `item_template.id`
- `task_sub_template.task_main_id` → `task_main_template.id`
- `shop_ky_gui.player_id` and `history_receive_goldbar.player_id` → `player.id`
- `items_web.items`, `shops_web.items` → likely `item_template.id`
- `admin_follow.user_admin` and `user_target` → account/character identifiers; must determine whether they store usernames or player names.
- `baiviet_hoangvietdung.account_id`, `cmt_hoangvietdung.baiviet_id`, `cmt_hoangvietdung.khach_id` → likely community post/account identifiers; currently text fields.
- `gidtcode_history.player_id` → likely `player.id`.
- `history_gold.name`, `history_event.name`, `history_transaction.player_1/player_2` → likely player/account names; resolve carefully.
- `map_template` serialized mobs/NPCs, `skill_template.skills`, `giftcodeviet.Item`, `player` state fields and `item` options likely reference multiple template tables, but require payload parsing.

Five tables lack declared primary keys in the dump: `admin_follow`, `history_receive_goldbar`, `history_transaction`, `item_shop_option`, `task_sub_template`. The dump declares 48 primary keys, 16 secondary indexes and 11 foreign keys. Duplicate scans are required before adding target uniqueness constraints.

## 7. Import sequence (logical order)

1. Static dictionaries and templates: map/item/option/part/asset/type/class/skill/task/mob/NPC/radar/achievement/activity definitions.
2. Identity: accounts and role mapping, excluding unsafe credentials.
3. Character roots: characters, world assignment and appearance.
4. Character state: stats, locations and progression.
5. Inventory: item instances, inventory containers, equipment and timed effects.
6. Social: clans/memberships, friends/enemies, community content.
7. Economy catalog: payment methods/products, shop offers and gift-code definitions.
8. Economy history and opening balances: provider event matching, wallet ledger, reconciliation sign-off.
9. Trade/marketplace: only after item ownership and escrow rules are proven.
10. Finalization: constraints, indexes, row-count/hash comparison and event-journal bootstrap/checkpoints.

The order above is a dependency plan, not a SQL migration sequence. Import each phase idempotently and retain a source-to-target identity map.

## 8. Required decisions before writing V7+

| Decision ID | Question that must be answered | Owner/evidence |
|---|---|---|
| D-01 | What exact currency/unit does each account/player numeric field represent? | Economy code + admin/business rules |
| D-02 | Which fields are current balances vs lifetime totals/counters? | Economy code + reconciliation |
| D-03 | What are the serializers and schema versions for every player TEXT field? | Source serializers/deserializers |
| D-04 | How are item IDs, options, quantities, expiry and slots encoded? | Inventory/item codecs |
| D-05 | What is the canonical owner key: account, character, or both for each wallet? | Gameplay and purchase flows |
| D-06 | Do `clan_sv1` and `clan_sv2` represent separate worlds or historical snapshots? | World routing/config |
| D-07 | What do `ban`, `active`, `role`, `is_admin`, payment statuses and marketplace flags mean for every value? | Enum definitions and admin code |
| D-08 | How can duplicate payment records across the four payment/log tables be correlated? | Provider callbacks and transaction logs |
| D-09 | Can player names be changed/reused, and what do historical name references point to? | Account/character lifecycle rules |
| D-10 | Which timezone and expiry semantics apply to all timestamps and duration strings? | Runtime configuration and code |
| D-11 | What source-code commit/archive is authoritative for this SQL dump? | Release/source provenance |
| D-12 | Where are the actually applied V1–V6 migrations and what database do they target? | Git history, deployment and migration table |

## 9. Migration version gate

The current `main` branch inspected for this mapping contains the README, validation workflow and legacy SQL file. It does **not** contain V1–V6 migration files. Other repository branches contain source-import artifacts, but those are not proof that V1–V6 were applied to a database.

Therefore:
- Do not assume V7 is the next safe migration number yet.
- First locate and verify the migration history on the branch/environment that contains the active HENDY server schema.
- If no V1–V6 exist in the authoritative database, establish the baseline through a reviewed baseline migration, rather than creating a gap in migration numbering.
- Do not execute schema changes against production from this draft.

## 10. Acceptance checklist for this mapping

- [ ] All 53 source tables are represented exactly once in the mapping matrix.
- [ ] All 11 declared foreign keys are represented.
- [ ] All inferred links are marked provisional.
- [ ] Account credential and personal-data handling is reviewed.
- [ ] Every player serialized field has a parser, owner and validation rule.
- [ ] Inventory ownership/uniqueness invariants are approved.
- [ ] Currency definitions and opening-balance rules are approved.
- [ ] Payment duplicate-detection rules are approved.
- [ ] Authoritative V1–V6 history is located or baseline strategy selected.
- [ ] Only then design and implement V7+ migrations and staging tests.

## 11. Explicit non-goals of this draft

- No SQL DDL or data import has been run.
- No legacy player/account values have been copied into this document.
- No production database has been read or modified.
- No data-loss or zero-downtime guarantee is claimed.
- This document does not authorize deploying or merging the mapping into production.
