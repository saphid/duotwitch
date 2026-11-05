# Automatic playback diagnostics

Internal TestFlight 0.1.0 (202611052312) enables automatic diagnostic upload
attempts by default, without a Share action, configuration screen or bundled
secret. Receiver acceptance remains blocked as described below. The preceding
0.1.0 (202611052215) build was local/export-only.

## Destination and current blocker

The configured client endpoint is
`https://lxso2.tail4e5636.ts.net/duotwitch-diagnostics`. It is HTTPS within Alex’s
Tailscale network, not Mac loopback, a foreground development server, PostHog or
a public Internet receiver. The physical phone needs an approved Tailscale
connection and any permissions iOS requests. There is no prompt bypass, ATS
exception or third-party fallback.

This uses the existing network-observability Loki container on `lxso2`, owned by
`/home/saphid/services/network-observability/docker-compose.yml`, exposed locally
on port 3100. A single additive Tailscale Serve handler maps the exact ingest
prefix to `http://127.0.0.1:3100/loki/api/v1/push`. All pre-existing Serve settings,
including Funnel settings, were compared before/after and remained identical.
The handler runs under Tailscale’s existing daemon and survives shell exit. No
receiver service, account or analytics project was created during the initial
route deployment; Loki was not then restarted or reconfigured. The later
receiver diagnostic incident is disclosed below.

**The endpoint is not usable for collection yet.** The receiver diagnosis found
its root volume 98.8% full, above Loki's active 90% WAL threshold. Its generic
HTTP 500 text, `Ingester is shutting down`, also covers this capacity throttle;
`/ready` alone misleadingly reports ready. A final synthetic push failed and its
exact query returned zero lines. Approximately 80.6 GiB must be recovered merely
to cross the threshold; unrelated data was not removed, and the threshold/WAL
were not bypassed. The service's own data is only about 367 MiB.

One diagnostic GET to Loki's shutdown endpoint caused an unintended restart;
its existing supervisor restarted the same container. This did not restore
ingestion. No app/receiver configuration or Serve/Funnel route changed during
the repair attempt. See the private operational report and real exits at
`build/proof/automatic-receiver/REPORT.md` and `receipt.json`.

Capacity recovery followed by synthetic HTTP 204 and exact readback remains a
service prerequisite. Persistence/readback and phone collection are unverified.
The separate Loki on port 3105 belongs to the T3 performance stack and was not
used. The app will make bounded automatic attempts, but this receiver currently
accepts no diagnostics. Manual local export remains the available fallback.

Evidence is in `build/verification/automatic-diagnostics/`: endpoint receipt,
Serve before/after snapshots, deployment log/exit, test log/exit and iOS build
log/exit/result bundle. These private local artifacts are ignored by Git.

## Privacy and ownership evidence

### PostHog operational follow-up — 6 November 2026 (Sydney)

PostHog is an explicitly approved destination option, but this follow-up could
not establish usable API access. **No PostHog project was created or configured;
no capture or authoritative event readback occurred.** Release and Debug still
compile the existing Loki destination above. This documentation update does not
make automatic collection operational or change the delivered build.

`pa-memory` found historical BookOrbit cloud project 343535 (US) and a note that
its Google SSO browser session worked, while personal API-key creation did not
complete. That source file has since disappeared; its indexed record is stale
evidence, not live organization access. A scoped owned Frame Control configuration
also contains a capture-only integration, not an admin credential. Neither
product's project or capture key was reused.

The available 1Password service account successfully listed metadata in Apps,
Common Web, Agents, Domains and Cloud stuff, Networking and Servers, and LastPass
Import (293 items total). None had a PostHog title or URL. This limited scan does
not establish absence from other vaults, generic items, or Private. No secret
fields were read. This harness exposes no PostHog connector, PostHog environment
credential, or PostHog entry in the inspected standard agent/MCP configurations.
An unauthenticated `GET https://us.posthog.com/api/organizations/` returned HTTP
401. Organization ID, membership, existing-plan eligibility, DuoTwitch project
identity and event-query permission therefore remain unverified. No browser,
cookie extraction, private-vault grant or account signup was attempted.

The concrete prerequisite is headless API access to Alex's existing PostHog
organization: permission to inspect it, create/use a properly named **DuoTwitch
Diagnostics** project on its existing/free plan, and query that exact project's
events. Alternatively, provision that project separately and provide its region,
project ID, public capture key and a protected project-query credential. Keep
administrative/query credentials in protected agent access; only the public
capture key may enter app configuration. A GUI-only login needs a separate
authorized access task and cannot unblock this API-only worker.

After access exists, change only the destination envelope/acknowledgement and
disclosure around the existing typed projection, bounded queue and HTTP transport.
Preserve each record's timestamp and stable deduplication identity across retries
and relaunch; use a provider-valid `$insert_id` and only ephemeral run identity if
required. Do not add an analytics SDK, persistent identity, autocapture or replay.
Require both synthetic nonprivate capture acceptance and an authenticated query
that returns the exact inserted event in the exact DuoTwitch project before
claiming storage. Local export must remain independent.

The safest scoped owned-network alternative is a separately authorized capacity
increase for the existing network-observability Loki volume, sufficient to cross
its current WAL threshold with operating headroom, followed by synthetic HTTP
204 and exact query readback. The earlier approximately 80.6 GiB shortfall is
historical and must be remeasured by that owner. This follow-up made no SSH,
Loki/Serve change or restart, shared-data deletion, threshold bypass, alternate
port-3105 use, or duplicate receiver deployment.

Sanitized access evidence, the HTTP 401 receipt, the explicitly **not attempted**
synthetic capture/readback receipt, source hashes, focused test log/exit and
handoff are in ignored `build/verification/operational-diagnostics/`. The unchanged
Foundation suite passed **15 XCTest cases, zero failures, actual exit 0** using
fakes/intercept-all URLProtocol; it provides no live collection or phone proof.
The parent retains full signed testing, fresh independent review and delivery.

The prior-work lookup found other apps’ PostHog integrations but no suitable
DuoTwitch project; this partial result does not prove no other receiver exists.
Portfolio validation passed; its current capability catalogue has no generic
playback-diagnostic ingest route. The canonical network-infra repository and
service-map documentation identify owned LGTM on `lxso2`; live container labels,
HTTPS and the push response refreshed that evidence. The existing owning work
remains [personal-ops #208](https://github.com/saphid/personal-ops/issues/208).
GitHub issue readback was rate-limited during this work; the issue identity comes
from `DELIVERY.md`, not a claim of a fresh issue read.

Only fixed native event names, finite bounded numeric state/counters, booleans,
public version/build/OS numbers, fixed error/audio classifications and ephemeral
run/session/command/appearance UUIDs may be uploaded. The uploader applies a
second typed allowlist and revalidates restored spool entries. Unknown event
names, keys, string values, types, corrupt spool content and full errors cannot
pass it. Account/channel identity, chat, credentials, device/installation IDs,
port names/UIDs, media URLs, and raw WebKit data are excluded. The receiver sees
normal network source metadata and the diagnostic event timestamps.

The upload client sends only to this owned endpoint with platform TLS validation.
It has no SDK, cookies, credential storage, authentication UI, redirect following,
response-body collection or third-party fallback. Tailnet membership is the
access boundary; no admin/API key is bundled. The app’s diagnostic footer names
the destination and default upload behavior. The standard local-network purpose
string describes this use if iOS requests permission. Before any new external
release, the parent must reconcile the store privacy disclosure for this change.

## Queue, bandwidth and lifecycle

- Local export remains four rolling 256 KiB JSONL files plus one bounded export
  copy. Upload acknowledgement, failure, expiry or eviction cannot delete them.
  Existing pre-update logs are not retrospectively uploaded.
- The independent upload queue retains at most 512 records and 512 KiB of encoded
  record payload, for at most 24 hours. The atomic spool also stores validation
  metadata and a second representation of the record, so its file can exceed
  512 KiB; loading rejects any file larger than 2 MiB. Disk/network work runs on a
  serial utility queue. Files use protection until first authentication on iOS
  and are excluded from backup. Oldest records are evicted on overflow.
- Each batch has at most 32 records, 24 KiB of record JSON and a 64 KiB HTTP body.
  Uploads are single-flight, no more often than once per 30 seconds. The initial
  window collects a batch; new samples do not postpone an already scheduled send.
  High event rates or prolonged outages can lose upload records; local export is
  independent and bounded too.
- Retryable failures are network errors, 408, 429 and 5xx. The delay starts at
  60 seconds, doubles to an hour, and has bounded jitter; numeric Retry-After is
  respected up to an hour. The attempt count and next eligible time are saved
  before sending. Relaunch cannot reset the budget. After eight reserved attempts,
  or on a permanent HTTP rejection, that batch is dropped from the upload queue.
  A successful upload requires Loki’s exact HTTP 204, not an arbitrary 2xx page.
- Retries retain the same serialized line and timestamp. Fixed app/component
  labels plus the ephemeral app-run label separate concurrently used apps and
  allow Loki to deduplicate identical timestamp/line retries. There is no
  persistent person or device identifier. A lost acknowledgement remains
  best-effort delivery rather than an exactly-once guarantee.
- The ephemeral HTTP session has 15-second request and 20-second resource
  deadlines. Response bodies and redirects are rejected. There is no busy loop,
  background-audio ownership, playback command or new background execution mode.
  iOS may suspend execution; queued data is retried when app execution resumes or
  on a later launch, within its bounds. Continuous collection while the app is
  suspended/terminated is not promised.

## Verification and integration

Run `DEVELOPER_DIR=/Applications/Xcode-27.2.0.app/Contents/Developer /bin/sh
scripts/test-diagnostic-upload.sh` from the repository. It copies the actual
Foundation-only sources into an isolated temporary Swift package and runs XCTest,
with a fake transport or an intercept-all URLProtocol. It cannot fall through to
the network. It starts no audio, browser, device or Simulator and takes no Xcode
build lease. Real command exits and test counts are required; Swift Testing’s
separate zero-test footer is not the XCTest result.

The final-source checks passed 15 XCTest cases with zero failures and
actual exit 0. The generic iOS Debug build also exited 0 through the Xcode hygiene
wrapper’s non-T3 lease, with private DerivedData removed and lease released. It
was unsigned and did not run iOS tests. The existing AccountView deprecation and
AppIntents metadata warning remain. No GUI, Play/audio, private physical trace,
phone installation, beta delivery or announcement was used for verification.

Parent integration should apply the worker commit into the parent-owned branch,
run the existing/full iOS tests alongside these focused tests, and obtain the
fresh source-shipping review. Any new native event classifications added by the
parent need explicit additions to `PlaybackDiagnosticUploadProjection`; unknown
names fail closed. The parent also owns the receiver repair/readback decision,
physical-phone network/permission verification through its Astra/device route,
and any separately authorized TestFlight delivery. No merge/cherry-pick into the
parent branch was performed by this worker.

For route rollback, remove only the handler this task added:
`tailscale serve --https=443 --set-path=/duotwitch-diagnostics off` on `lxso2`.
Do not run a root-level `serve off` or reset, which would affect unrelated routes.
Compare the resulting settings to the saved `serve-before.json`.
