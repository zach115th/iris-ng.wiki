# Vulnerabilities

Since `IRIS-NG-v2.10.0`, **Intel → Vulnerabilities** (`/vulnerabilities`) keeps one catalogue of vulnerabilities
for the whole instance, and records where each one matters: on the assets of a case, on a
customer's [registry](Customer-Asset-Registry) entry, and in the [war rooms](War-Rooms)
that follow it. The catalogue holds what is true everywhere (the score, the exploit
status in the world, the fix); a **finding** holds what is true on one asset (affected or
not, patched or not, exploited or not).

## The catalogue

One entry per vulnerability, shared by every case, registry entry and war room.

- **Public entries** are named by their CVE, GitHub (GHSA) or vendor advisory identifier.
  CVE ids are stored in upper case; an identifier is unique ignoring case and cannot also
  be another entry's identifier or alias.
- **Private entries** cover what has no public identifier — a misconfiguration, weak
  credentials, an exposed service found during an investigation. They are numbered
  `IRIS-VULN-<year>-<number>` when saved; the number never changes, is never reused, and
  the entry never leaves the instance. Whether an entry is private is chosen when it is
  created.
- **Kind**: CVE, Advisory, Misconfiguration, Weak credentials, Exposed service, Design
  flaw, Zero-day, Other. *Automatic* picks CVE for a CVE id, Advisory for any other public
  identifier and Other for a private entry.
- **CVSS**: a 2.0, 3.0, 3.1 or 4.0 vector sets the version and the base score. A score
  typed next to the vector wins (for an environmental or temporal score). The severity
  follows the score — 0 none, under 4 low, under 7 medium, under 9 high, then critical —
  unless chosen by hand; *Automatic* makes it follow the score again.
- **EPSS** (probability and percentile, entered as percentages, with the date they were
  taken — not fetched), **CISA KEV** (date added, the federal due date, known ransomware
  use), **exploit maturity** (None known, Proof of concept, Weaponized, In the wild),
  **patch availability** (Patch available, Workaround only, No fix).
- **CWEs**, **affected products** (one per line: `vendor | product | versions`, the
  vendor and versions optional — the catalogue's Vendor and Product filters read them),
  **references**, **aliases**, **TLP** and **tags**.

**Tags** work as on every other tag field (since `IRIS-NG-v2.12.1`): press Enter after each one, or pick a
suggestion - the tags already used on this server and those of the bundled MISP catalog. A tag still being typed
when you save is kept. On save each tag joins the server's tag list, so it is suggested on cases, IOCs, assets and
every other tag field too. A tag runs up to 512 characters, and an entry holds at most 30.

The list filters by text (identifier, title, description, tags, aliases, products), severity, kind,
vendor, product, case, KEV and private, with **Affected only** for entries that still have
an open finding you can see. The **Exposure** column counts where each entry is recorded,
within what you can see.

### Filling an entry from cve.org

For a CVE, *Fill from cve.org* reads the public CVE record and fills the form: title,
description, CVSS, CWEs, affected products, references, dates, and from CISA's data the
KEV listing and the exploitation status. *Sync from cve.org* on an entry refreshes it
later: a value changed since the previous sync is kept unless you choose to overwrite it.

What leaves the instance: one HTTPS GET to the CVE Services API behind cve.org
(`cveawg.mitre.org/api/cve/<CVE-ID>`) carrying the CVE id, with `iris-ng/<version>` as
the User-Agent, through the proxy set on Server Settings → General — and only when
someone presses one of the two buttons. Server Settings → System → *Look up CVEs on
cve.org* turns lookups off for an air-gapped deployment (on by default).

### Merging and deleting

Two entries for the same issue are **merged** by a server administrator or (since `IRIS-NG-v2.39.0`) a
holder of `vulnerabilities_delete` (*Merge into…*
on the entry): its findings and war-room tracking move to the target; where the target
already has a finding on the same asset the two are folded into the target's (the merged
finding's status and notes are appended to its notes); the merged identifier and its
aliases become aliases of the target, and the merged entry is deleted. A merge cannot be
undone. Deleting an entry needs the same.

## Findings

A finding records one entry on one asset — one finding per vulnerability and asset — with
its own:

- **Remediation status**, in CISA VEX terms, grouped *open* (Under analysis, Affected,
  Mitigated), *fixed* (Patched, Verified — which records who verified it and when) and
  *dismissed* (Not affected, Risk accepted, False positive). Risk accepted and False
  positive need a written reason; Not affected takes a VEX justification (component not
  present, vulnerable code not present / not in execute path / not controllable by an
  adversary, inline mitigations, version not affected, SaaS or on-prem deployment) or a
  reason.
- **Exploitation status** on this asset — Unknown, Not exploited, Attempted, Suspected,
  Exploited (with *Exploited at*, in UTC, kept only while the status is Exploited).
- Owner, **due date** (an open finding past it shows as overdue), detection, versions and
  verification details.
- **Links** to the case's timeline events and IOCs — the event where exploitation was
  seen, for example. Only items of the same case can be linked.
- **A war-room decision** it relies on — a risk acceptance, for example: an approved
  [decision](War-Rooms#decisions) of a war room the case is attached to and you belong to,
  deciding for the whole room, for this case or for this asset (the rule of an
  [asset flag](Asset-Flags#flags-that-require-a-decision) that requires a decision). It
  shows as its D-number beside the status, is kept in the history and by a merge, stays
  when someone else saves the finding, and the decision can no longer be deleted. A
  registry finding cites none.
- A **change history**: every field change, old and new value, who and when (UTC), kept
  until the finding is deleted.

### On a case's assets

Case findings live on the **Assets** page, under each asset. The asset list shows a
shield with the number of open findings, coloured by the most severe open entry, and the
selected asset has a **Vulnerabilities** tab (also counting the open findings) to record,
edit and remove them; the asset editor carries the same tab. Every case finding names its
asset — a vulnerability "somewhere in the case" is recorded on the asset it was found on.
A link to `/case/assets?cid=<case>&asset=<asset>&tab=vulns` opens that asset on that tab.

To see every vulnerability of one case across its assets, use the catalogue's **Case
filter** (`/vulnerabilities?case=<id>`): it lists the entries recorded on that case's
assets, with the Exposure column counting that case's findings; with *Affected only*, only
the entries still open in that case. The filter offers the cases you can open that hold
findings.

Since `IRIS-NG-v2.12.0` the case's **Graph** tab draws the open findings as its Vulnerabilities
layer: one node per entry, coloured by severity and linked to the assets it is open on
([Knowledge Map](Knowledge-Map#the-vulnerabilities-layer)).

### On a registry entry

A customer's [registry](Customer-Asset-Registry#the-detail-panel) entry has a
**Vulnerabilities** tab of its own, independent of any case — the results of a scan of the
customer's estate, for example.

### Exposure

An entry's **Exposure** lists where it is recorded: case findings, registry findings, and
cases holding its identifier or an alias as a vulnerability IOC. Only the cases you can
open and the registry entries of customers you are associated with are counted and listed.

## CVE IOCs

An IOC of type *vulnerability* whose value is a catalogue entry's identifier or one of its
aliases links to that entry, and the entry's exposure lists the case. The link is derived,
never stored, and nothing is created automatically: to track the vulnerability in the
case, record a finding on the asset.

## In war rooms

A room's [Scope](War-Rooms#scope) tab has a **Vulnerabilities** sub-tab in two parts:
**Tracked** — the entries the room follows, each with the room's note (responders and leads add, annotate and remove them) —
and **Across the room's cases**, every vulnerability recorded in the attached cases you
can open, with open / recorded counts per case; a case's column header opens the
catalogue's Case filter for it. The room's [Board](War-Rooms#the-board) counts the open,
exploited, overdue and KEV findings and lists each exploited or overdue one under *Needs
attention*; the Scope's Assets sub-tab filters the room's assets by their findings and
records one vulnerability on several selected assets at once (*Record vulnerability*, under
the rules of a case finding). Guests do not get the Scope tab.

## Access

No new permission bit:

| Action | Who |
|---|---|
| Read, add and edit catalogue entries; *Fill* / *Sync from cve.org* | every signed-in user |
| Merge and delete entries | server administrators and (since `IRIS-NG-v2.39.0`) `vulnerabilities_delete` |
| List a case's findings | read access to the case |
| Record, change or delete a case finding | full access to the case |
| Registry findings | access to the entry's customer |
| War-room tracking | room members read it, responders and leads change it; never guests |

Exposure, counts and the Case filter only cover the cases and customers you may see; asked
for a case you cannot open, the Case filter answers *not found*, exactly as for a case that
does not exist. A user who
created or edited an entry or a finding can be deactivated but not deleted, as with cases
and IOCs.

Every field has an (i) [help icon](Help-Icons) with its definition. The endpoints are in
the [API Reference](API-Reference#added-in-iris-ng-v2100).
