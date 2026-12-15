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

See also the [API Reference](API-Reference#added-in-iris-ng-v2470).
