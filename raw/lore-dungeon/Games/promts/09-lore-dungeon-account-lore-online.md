# Lore Online session: become the Lore Dungeon account

Paste into the Lore Online session (repo `~/Projects/lore-dungeon/lore-online`).

```
Read docs/request-2026-11-29-lore-dungeon-account.md and the wiki decision
~/Projects/knowledge/wiki/decisions/one-lore-dungeon-account.md.

Lore Online becomes the account service for all Lore Dungeon apps (games, loredungeon.com,
coach.loredungeon.com). Write a step plan first (docs/account-plan.md, slices like the step plans),
covering: web sign-in for other sites (authorization-code style, allow-listed return addresses,
state checks), short-lived signed tokens with a public key endpoint, the account page (linked
sign-ins, apps used, Delete my data per app and for everything, delete webhook to apps),
per-app consent records, the website API (waiting list join/manage, software enquiries,
admin view), and the privacy policy for all apps.

Put the token format and the sign-in flow in the contract (docs/protocol.md + a schema) early,
as its own slice, so the Coach session can build against it. Ask me where a choice is open.
Do not start building until I approve the plan. Reviews and the wiki rules apply as usual.
```
