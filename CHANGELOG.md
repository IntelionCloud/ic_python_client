# Changelog

Notable changes of the `intelion-cloud` SDK. GitHub Releases add an
auto-generated list of merged commits on top of this file.

## 0.8.0 (2026-11-26)

Pairs with PRT-474 on the server: `GET cloud-servers/{id}/status/` now says what stops a start.

- `ServerStatus.requires_term_consent` (`Optional[bool]`): the rental term must be signed in the web panel before the start. While it is `True` the start answers 409 `TERM_CONDITIONS_REQUIRED`, or 409 `LEGAL_TYPE_REQUIRED` while the customer has not chosen a client type in the profile, even when `can_start` is `True`. Computed even when `can_start` is false. `False` does not rule out other refusals: 409 `LEGACY_TERMS_CONSENT_REQUIRED`, 409 `TERM_RENEWAL_IN_PROGRESS`, maintenance.
- `ServerStatus.launch_shortfall_rub_cents` (`Optional[int]`, kopecks): how much the start lacks, `0` when the money is enough, so "start or ask the customer to top up" can be decided without rebuilding the rule. Do not compute it as `launch_required_rub_cents - launch_funds_rub_cents`: when the requirement is `0` (an open act holds the money) there is no shortfall at any funds. Two entries start with a shortfall above `0`: a start with `run_on_affordable_time` of a server that has run before and is not under a term (`affordable_runtime_seconds > 0`, no disk-size order; a first start is not exempted by the flag), and the resume of an hourly server from cold storage. `None` when `can_start` is false.
- `can_start` only says capacity is free (catalog and Placement, or the card held by a server powered off under a term); it does not check `server_state`, so a start can answer 409 with `can_start == True`. `is_enough_money_for_full_period` follows the term rules but may differ from the start gate, for example it does not subtract the reservation of the client's other launches in flight.
- `ServerStatus.upcoming_term_payment` (`Optional[UpcomingTermPayment]`): another server's mandatory term payment that this start would leave unpaid (`server_id`, `server_name`, `amount_rub_cents`, `date`, `shortfall_rub_cents`). The server sent it before, the client dropped it silently. `UpcomingTermPayment` is exported from `intelion_cloud` and `intelion_cloud.models`.
- Old servers do not send the first two fields: they stay `None`.

Also in this release (access errors, from main):

- Read the API's access error code from `APIError.code`. Both clients now raise
  `RateLimitError` on the first credential-related 429, with the server's
  `Retry-After` delay available in `retry_after`. They also surface other
  429 responses immediately when the server asks callers to wait over 30 seconds.

## 0.7.1 (2026-11-25)

- Fix: `cloud_servers.start()` raised `KeyError: 'id'` when the server was queued (no free GPUs) or started from cold storage, because the server answers these accepted starts with a short body. `start()`, `stop()` and `reboot()` now re-read the server with `get()` when the answer is not a full server body and return it. A queued server has `server_state == ServerState.QUEUED`. After a start from cold storage the returned server still shows `COLD_STORAGE` or `COLD_GRACE` while the restore runs in the background: poll `get()`, it moves to `STARTING` (or to `QUEUED` if no card is free); if the restore fails it stays stopped with `server_state == 0`. Do not call `start()` again while it shows cold storage.
- Note: `delete()` out of cold storage returns an object with only `id` and `status` filled in; the other fields hold defaults (`server_state` 0, `price_plan` 0), do not rely on them.

## 0.7.0 (2026-10-23)

Pairs with the pricing-plans revision on the server (rental terms), which is in
production since 2026-10-21. The term rules apply from the date
the new offer edition takes effect on the server (clients are notified in advance); until then term
plans run on the earlier terms, and the fields below are filled in all the same.

### Auto-renewal under a rental term

- `cloud_servers.update(id, is_auto_renewal=True)` under a running confirmed
  term now fails with `ConflictError` (409), `error_code`
  `AUTO_RENEWAL_CONSENT_REQUIRED`: turning auto-renewal on extends the term, so
  only the customer can do it in the web panel. Before the
  first start under an accepted consent (`term_state == "pending_consent"`) and
  on an ended, not stopped term the code is `AUTO_RENEWAL_NOT_APPLICABLE`.
  Turning it off (`False`) is always accepted; off a term nothing changed.
- `cloud_servers.start(id, is_auto_renewal=...)` under a term ignores the
  argument: the toggle stays as in the signed consent document, the call still
  succeeds. A start during a term renewal fails with `ConflictError`,
  `error_code` `TERM_RENEWAL_IN_PROGRESS`.
- `cloud_servers.migrate(id, flavor_id=..., price_plan=...)` to a price plan
  with a term (1, 3, 6 or 12 months) fails with `ConflictError` (409),
  `error_code` `TERM_CONDITIONS_REQUIRED`, unless the term conditions were
  accepted in the web panel for that exact flavor and term. A running server
  already behaved this way; now the same applies to a server that has not been
  started yet, including one whose accepted conditions are for another flavor
  or term (before, the change went through and the 409 came on `start`).
  Nothing is changed on refusal.
- New `APIError.error_code` property and `TermConflictCode` constants to
  branch on these refusals instead of the Russian message.

### Endpoints: PUT kept, panel-only signatures

- `PUT /api/v2/cloud-servers/{id}/` is kept (it is routed and does not answer
  405). Prefer `PATCH` (`cloud_servers.update`); the SDK never sent `PUT`, so no
  code change.
- Signing term documents (term conditions, term renewal, turning auto-renewal
  on under a term, rental termination: the panel endpoints under
  `/lk/cloud-servers/{id}/`) is possible only by the client in the web panel
  session: with an API token these calls answer 403. The SDK has no wrappers
  for them. The termination quote (`GET .../termination-quote/`) still
  accepts a token.

### Refusals under a rental term

- `cloud_servers.start(id)` on a server with a term plan (1, 3, 6 or 12
  months) whose conditions are not signed answers `ConflictError` (409),
  `error_code` `TERM_CONDITIONS_REQUIRED`. Check `CloudServer.requires_term_consent`
  first. This refusal exists once the new offer edition is in force on the
  server (clients are notified in advance); until then term plans start on the earlier terms (200),
  and a server rented before the reform without a signature keeps starting
  (200) with `requires_term_consent == False`.
- `cloud_servers.stop(id)` under a term only powers the VM off: the term stays
  open and charges continue.
- `cloud_servers.delete(id)` under a running term answers `ConflictError` (409),
  `error_code` `TERM_TERMINATION_REQUIRED`.
- `cloud_servers.reinstall_os(id)` reuses the open period while it lasts;
  without one it is a start and can answer `ConflictError` (409) with
  `TERM_CONDITIONS_REQUIRED`, `TERM_RENEWAL_IN_PROGRESS` or
  `LEGACY_TERMS_CONSENT_REQUIRED`, or `ValidationError` (400) when the balance
  does not cover a new period.
- `users.update(id, company_name="")` for a company or sole proprietor answers
  `ValidationError` (400): the name decides the client kind of the term.

### Launch check

- `ServerStatus.launch_funds_rub_cents`: the client's money the start gate
  compares with `launch_required_rub_cents`. For an individual on a confirmed
  term plan it excludes the overdraft limit and can be negative. A legacy term
  without a signed consent (`term_conditions_accepted_at` is empty) still
  launches on the free balance including the limit. `None` when the server
  cannot be started or on an older server.

### Found by comparing the SDK with the server serializers (PRT-86)

The server sent these, the SDK dropped them silently. Checked against the code
of the public v2 serializers, not the OpenAPI schema (drf-spectacular types
every method field as `string`).

- `User`: `overdraft_limit_rub_cents`, `held_up_money_rub`,
  `bonus_balance_rub_cents`, `is_kyc_needed`, `has_max`, `is_beta_tester`,
  `is_access_to_aiapi_granted`, `date_joined` and `cold_storage_summary`
  (`ColdStorageSummary`).
- `CloudServer.disk_extend_order` (`DiskExtendOrder`: `from_gb`, `to_gb`): the
  disk size ordered for the next start; the prices and `network_disk_count`
  already carry the new size.
- `ColdFreeWindow.free_hours`: length of the free window of this server.
- `SoftwareAddonInstance`: `slug`, `last_install_log`, `last_install_log_kind`,
  `last_install_log_dt` (the log is filled only for a failed install).
- `cloud_servers.create(..., ssh_key_ids=[...])`: the server accepted SSH key
  IDs, the SDK could not send them.
- `cloud_servers.migrate(..., ssd_count=...)`: optional disk size, ordered for
  the next start on a stopped server.
- `TermConflictCode`: `TERM_CONDITIONS_REQUIRED`, `LEGAL_TYPE_REQUIRED`,
  `LEGACY_TERMS_CONSENT_REQUIRED`, `AFFORDABLE_LAUNCH_UNDER_TERM`,
  `TERM_TERMINATION_REQUIRED` (`AUTO_RENEWAL_CONSENT_REQUIRED` was already
  there; a token caller gets it also for a plan no longer on sale). Panel-only codes
  (`TERM_TEXT_MISMATCH`, `TERM_CONSENT_NOT_APPLICABLE`, `SIGNED_BY_STAFF_FORBIDDEN`
  and others) come from the document-signing endpoints the SDK does not wrap.
- `TermState.NO_SNAPSHOT` (`"no_snapshot"`): the main `term_state` of a term
  plan without a snapshot (every unsigned draft, a server after a plan change).
  `ServerState.DISK_EXTENDING` (350) and `DISK_EXTENDING_ON_START` (360).
- `ColdFreeWindow.hour_price_rub_cents` and `month_price_rub_cents` are `None`
  (not 0) when the server cannot determine the boot disk size.
- `User.invalid_name` stays for compatibility, but `UserSerializer` on the
  server does not send it; it is always `False`.

### Earlier in this release

- `CloudServer`: rental-term fields (`term_*`, `is_renewal_mandatory`,
  `is_bound_by_term`, `billing_cycle_months`, `pays_term_monthly` and others),
  cold-storage fields (`cold_storage`, `cold_free`, `resume_usage_act` and
  others).
- `User.is_term_business`.
- `UsageAct`: cost and discount fields (`next_charge_rub_cents`,
  `full_period_cost_rub_cents`, `full_planned_cost_rub_cents`,
  `discount_percent`, `promocode_code`, `promocode_discount_value`).
- `ServerStatus`: `launch_required_rub_cents`,
  `is_enough_money_for_full_period`, `remaining_monthly_seconds`.
- `APIError.reason` and `ServerCreateRejectReason` for `POST cloud-servers/`
  refusals.
