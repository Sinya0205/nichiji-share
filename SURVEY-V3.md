# v3 staged integration (not live)
Existing index.html, admin.html, Worker and D1 remain unchanged. Obtain actual deployed Worker source and D1 schema before migration. No secrets in GitHub.

## API contract
All endpoints no-store, existing CORS origin, server-side bearer authorization. Existing /schedule /answer /publish compatibility must be preserved for existing Mac and old member links; new survey keys must be rejected by legacy endpoints. Store survey settings per schedule, default shared/auto/active, versioned. Store survey keys hashed, scoped to schedule, separate role. Never expose admin key. New links point to survey-v3.html#<64 hex key>. Existing links remain valid; explicitly warn that old shared links retain access, offer revocation only after Mac compatibility verified.
- GET /admin/surveys -> {schedules:[{id,name}]} admin only.
- GET /admin/survey?id=... -> {id,structure,answers,settings:{access,save,active,version}} admin only, all rows.
- POST /admin/survey/settings {id,access,save,active,version} admin only; optimistic version check.
- POST /admin/survey/link {id} admin only -> {url}; issue random token, store hash, no rotation by default.
- POST /admin/survey/answer {id,person_id,date_id,vote,memo,version} admin only, validated cell update, even if closed.
- GET /survey -> {id,structure,settings,answers}; shared all answers, personal empty answers; structure includes names for selection. No other schedules.
- POST /survey/person {person_id} -> {answers}; personal only, valid person, only that person's answers. No identity verification by explicit user choice; any listed name can be selected.
- POST /survey/answer {person_id,date_id,field,value,version} only active auto mode, scoped token, validated cell, optimistic concurrency.
- POST /survey/submit {answers:[{person_id,date_id,vote,memo,version}]} only active submit mode; personal mode requires one person per submission; validate all, reject duplicates, atomic all-or-nothing transaction with version checks and settings guard. D1 batch alone with conditional no-op updates is insufficient; implement and test atomic conflict handling before release. Respect D1 limits; reject oversize without partial writes.

## Release gates
Inspect deployed Worker and schema; back up D1; additive migration only; test on separate test data; verify old Mac push/pull and old URLs, both modes, stopped intake, wrong token, conflicts, atomic submit, no cross-event access, admin all rows, export. Do not use live Christmas data for tests. Frontends staged, not device-tested. No deployment or paid upgrade authorized by this file.
