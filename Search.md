# Search

The **Search** page (**Search** in the sidebar, `/search`) finds a value in one kind of case content at a time - IOCs,
notes, comments, assets, tasks, evidence, timeline events or cases - across cases. It needs the `search_across_cases`
permission, which the built-in **Administrators** and **Analysts** groups have; the sidebar shows the entry only to
those who hold it.

> **Search is not limited by case access.** It covers every case on the server, cases the user cannot open included,
> and so does the list of cases its picker offers (below). Grant `search_across_cases` with that in mind.

## What each kind matches

`%` stands for any run of characters and `_` for any one character, in every kind.

| Kind | Matches |
|---|---|
| IOCs | the IOC's value, as typed: `%.example.org` finds every value ending in `.example.org`, `www.example.org` only that value; letter case counts |
| Notes | a note's text containing the value; letter case counts |
| Comments | a comment's text containing the value; letter case counts |
| Assets | an asset's name, description, IP address or domain containing the value, in any letter case |
| Tasks | a task's title or description containing the value, in any letter case |
| Evidence | an evidence file's name, description or hash containing the value, in any letter case |
| Timeline events | an event's title, content or source containing the value, in any letter case |
| Cases | a case's name, description, SOC ID or closing note containing the value, in any letter case |

## Narrowing a search to some cases

*Since `IRIS-NG-v2.47.0`.* **Search in cases**, under the search field, narrows the search to the cases you pick. With
none picked - the picker reads *All cases* - a search covers every case, as before.

- Open the picker and type part of a case's name, its number (`30` or `#30`), its SOC ID or its customer. It lists up
  to 100 cases as *name (customer)*: the case whose number you typed first, then open cases before closed ones (marked
  *- closed*), newest first. Pick as many as you need, up to 200; your picks stay while you type to find another.
- **Current case: ...** picks the case you opened Search from (the sidebar's link carries your current case), and
  hides once that case is picked.
- **Search all cases** clears the picks; it shows while any case is picked.
- After each search, a line above the results says what it covered: *Searched every case.*, or *Searched 2 cases:*
  followed by their names.

The picker offers the same cases the search covers: every case on the server, as above.

## The Search box in the top bar

*Since `IRIS-NG-v2.48.0`.* Every page's top bar has a **Search** box for those who hold `search_across_cases` (hidden
on a screen narrower than 992 pixels). **Ctrl + /** (**Cmd + /** on a Mac) jumps to it.

- From two characters it shows up to five matches of each kind - cases, IOCs, assets, timeline events, tasks, notes,
  evidence and comments - newest first. The arrow keys and Enter open a result.
- In a case it starts on **In current case**; **Everywhere** covers every case, as this page does - whether or not
  you can open it.
- A field matches when it contains the text anywhere, in any letter case; `%` and `_` are plain characters here. A case
  number (`30` or `#30`) finds that case.
- **Open in Search** opens this page with the same text, kind and scope (`?q=`, `?kind=`, `?scope=case`), filled in
  and run.
- Each search writes one activity line, as this page does. A kind that takes too long to search says so and offers
  **All results** on this page; the other kinds still show.

## Jump to a case

*Since `IRIS-NG-v2.52.0`.* **Ctrl + K** (**Cmd + K** on a Mac) opens the case switcher from any page as **Jump to
a case**, its search box ready: type part of a case's name, its number or its customer, pick the case with a click
or with the arrow keys and Enter, and it opens on its Summary (**Save** does the same). The list offers the cases
you can open, 100 at most. Inside a code editor the key stays the editor's - in the Markdown editors (notes, the
case summary) it makes a link -, so click outside the editor first.

The top bar's **Switch case** icon opens the same list and works as before: it changes your current case and keeps
you on the page you are on.

## The API

`POST /search` (legacy envelope; a browser adds `csrf_token` to the body):

```json
{"search_value": "%.example.org", "search_type": "ioc", "case_ids": [12, 30]}
```

- `search_type` is one of `ioc`, `notes`, `comments`, `assets`, `tasks`, `evidence`, `events`, `cases`.
- `case_ids` (optional, since `IRIS-NG-v2.47.0`): a list of case numbers, at most 200, duplicates dropped. Absent,
  `null` or `[]` searches every case. A `case_ids` that is not such a list answers `400` with a message, and so does,
  from an API key, a body that is not a JSON object; no search is logged then.
- Each search writes an activity line; a narrowed one names its cases (*Started a search for %.example.org on ioc in
  cases #12, #30*).

`GET /search/cases?q=` (since `IRIS-NG-v2.47.0`; the same permission; legacy envelope): the cases the picker offers -
at most 100 rows of `case_id`, `name`, `customer_name` and `closed`. `q` matches a case's name, SOC ID or customer (`%`
and `_` are plain characters here) or its number; without `q`, the cases in the same order.

`GET /search/quick?q=&case_id=` (since `IRIS-NG-v2.48.0`; the same permission; legacy envelope): the top bar's Search
box. `q` is 2 to 200 characters; `case_id`, optional, one case number. `data` is `{q, case_id, per_kind, kinds}`:
`kinds` lists the eight kinds in the order above, each `{kind, label, rows, more, failed}` with at most 5 rows of
`{id, title, sub, case_id, case_name, href}`; `more` says there are more, `failed` that the kind ran out of its
time. Each call writes an activity line (*Started a quick search for ...*).

See also the [API Reference](API-Reference#added-in-iris-ng-v2470) and
[its 2.48.0 rows](API-Reference#added-in-iris-ng-v2480).
