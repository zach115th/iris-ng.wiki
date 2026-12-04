# Asset Flags

Since `IRIS-NG-v2.10.0`, an **asset flag** is a status fact an analyst sets on a case asset — *isolated*,
*credentials reset*, *reimaged*, *restored*. Flags are not tags: tags are free text anyone
types, while flags are a **managed list** an administrator defines, each with a meaning
the product understands (a status, done, or an accepted exception), optional rules
(a written reason, an approved decision), and a recorded history of every change. A war
room's [Board](War-Rooms#the-board) reads them to show how far containment and recovery
have come across the room's cases, and its [Scope](War-Rooms#scope) tab lists every asset
with its flags, filtered by flag or kind, and sets or removes flags on many assets at once
(each asset in a case you hold full access to).

Flags apply to the assets of a case. Registry entries, IOCs and other objects do not
carry them.

## Defining the flags

**Settings → Asset flags** (`/manage/asset-flags`, in the Cases group of the sidebar's Settings menu; server administrators and, since `IRIS-NG-v2.39.0`, `asset_flags_manage`) lists the flags in the order every page uses. Each flag
has:

| Field | Meaning |
|---|---|
| Name | Up to 64 characters, unique ignoring letter case |
| Description | Shown wherever the flag can be chosen |
| Colour, icon | 19 colours and 19 icons |
| Kind | **Status** — a fact about the asset; **Done** — nothing left to do on it (the Board counts it as done); **Exception** — an accepted gap (the Board counts it, and lists it under *Needs attention* while it cites no decision) |
| Requires a reason | Setting the flag, or removing it, asks for a written reason, kept in the flag history |
| Requires a decision | Setting the flag must cite an approved [war-room decision](War-Rooms#decisions) — see below |

Rows move up and down to reorder. Deleting a flag removes it from every asset; the
history keeps its name. Each row says how many assets carry the flag, across every case; since
`IRIS-NG-v2.16.10` only server administrators receive those counts, and since `IRIS-NG-v2.39.0` holders of
`asset_flags_manage`.

**Load preset** adds a ready-made set. Only the flags whose name is still free are added;
nothing existing is changed or removed.

| Preset | Flags |
|---|---|
| Incident response | Isolated, Credentials reset, Patched, Reimaged, Monitored (status); Restored (done); Can't be patched, Blocked (exception, reason required) |
| Vulnerability | Mitigated (status); Patched, Not affected (done); Can't be patched (exception, reason required); Accepted risk (exception, reason and decision required) |

## Flags on the Assets page

On a case's **Assets** page:

- each asset in the list shows its flags as coloured chips;
- the **Flag** filter above the list shows only the assets carrying a chosen flag, or the
  ones carrying none;
- the selected asset has a **Flags** row: **+ Flag** sets one, the cross on a chip removes
  it, and **N changes** opens the asset's flag history.

A flag that requires a reason asks for one when it is set and again when it is removed.
Setting a flag again with a new reason or a new decision records an *update*; setting it
unchanged records nothing.

### Flags that require a decision

Some states should only be reached on someone's authority — accepting a risk, leaving a
host unpatched. A flag marked *Requires a decision* must cite an **approved** decision of
a war room the case is attached to, one that decides for the whole room, for that case or
for that asset. The form offers the approved decisions of the rooms you belong to (a server
administrator sees every room's). A decision cited by a flag — or by a
[vulnerability finding](Vulnerabilities#findings), which may cite one under the same rule —
cannot be deleted; clear those, or supersede the decision.

## History

Every change — set, updated (a new reason or decision), removed — is written to three
places:

- the asset's **flag history** (*N changes*): when (UTC), by whom, the reason and the
  decision cited;
- the asset's own [object history](Object-History), with the decision's D-number and the
  reason;
- the case's activity log: which flag was set, updated or cleared on which asset, with the
  reason (the first 80 characters).

## Access

Defining the flags is administration: server administrators and, since `IRIS-NG-v2.39.0`, holders of
`asset_flags_manage` define, reorder, delete and load presets; anyone signed in can read the
list. Flags on an
asset follow case access: read access to see them and their history, full access to set
or remove them — without it the Flags row shows no **+ Flag** and no cross.

[Guests](Guest-Portal) never reach the case pages or these endpoints. On a room's Board a
guest sees the flag figures of every case attached to the room (attaching is the sharing
decision), read-only and without links into the cases.

Every field has an (i) [help icon](Help-Icons) with its definition. The endpoints are in
the [API Reference](API-Reference#added-in-iris-ng-v2100).
