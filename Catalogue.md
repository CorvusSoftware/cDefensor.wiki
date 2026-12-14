<!-- Generated from cDefensor; edit the repository sources. -->

# Catalogue technique

Inventaire des fichiers présents. Une définition de commande ne signifie pas qu'elle est enregistrée ou autorisée sur Discord.

## Commandes Discord

- [/cdefensor-access](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-access.json) : Inspect member access and role hierarchy
- [/cdefensor-audit](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-audit.json) : Inspect retained action states (owner only)
- [/cdefensor-bots](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-bots.json) : Manage the local bot observation allowlist
- [/cdefensor-exemptions](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-exemptions.json) : Manage recorded security exemptions (owner only)
- [/cdefensor-incidents](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-incidents.json) : List and acknowledge security observations (owner only)
- [/cdefensor-policy](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-policy.json) : View or configure the member security policy
- [/cdefensor-quarantine-preview](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-quarantine-preview.json) : Preview, save or check a local send restriction plan
- [/cdefensor-quarantine](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-quarantine.json) : Apply or release an explicitly reviewed channel restriction
- [/cdefensor-role-audit](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-role-audit.json) : Inspect role permission or member role observations
- [/cdefensor-timeout](https://github.com/CorvusSoftware/cDefensor/blob/main/apps/gateway/src/commands/cdefensor-timeout.json) : Owner-confirmed 60-second timeout after independent review

## Migrations SQLite

- [001_guilds.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/001_guilds.sql)
- [002_guild_exemptions.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/002_guild_exemptions.sql)
- [003_member_policies.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/003_member_policies.sql)
- [004_member_events.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/004_member_events.sql)
- [005_member_observations.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/005_member_observations.sql)
- [006_incident_reviews.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/006_incident_reviews.sql)
- [007_manual_timeouts.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/007_manual_timeouts.sql)
- [008_quarantine_plans.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/008_quarantine_plans.sql)
- [009_quarantine_actions.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/009_quarantine_actions.sql)
- [010_incident_triage.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/010_incident_triage.sql)
- [011_bot_arrival_observations.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/011_bot_arrival_observations.sql)
- [012_bot_allowlist.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/012_bot_allowlist.sql)
- [013_role_permission_observations.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/013_role_permission_observations.sql)
- [014_member_role_observations.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/014_member_role_observations.sql)
- [015_role_permission_triage.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/015_role_permission_triage.sql)
- [016_member_role_triage.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/016_member_role_triage.sql)
- [017_deferred_member_observations.sql](https://github.com/CorvusSoftware/cDefensor/blob/main/database/migrations/017_deferred_member_observations.sql)

## Schémas JSON

- [member-action-intent.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/actions/member-action-intent.v1.schema.json)
- [member-action-result.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/actions/member-action-result.v1.schema.json)
- [member-decision.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/decisions/member-decision.v1.schema.json)
- [member-joined.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/events/member-joined.v1.schema.json)
- [member-incident.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/incidents/member-incident.v1.schema.json)
- [member-policy.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/policies/member-policy.v1.schema.json)
- [role-snapshot.v1.schema.json](https://github.com/CorvusSoftware/cDefensor/blob/main/contracts/snapshots/role-snapshot.v1.schema.json)
