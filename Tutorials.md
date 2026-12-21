# Tutorials

Since `IRIS-NG-v2.13.0`, **Tutorials** in the user menu (`/tutorials`) lists step-by-step walkthroughs
that run on this server's real pages. You do every step yourself; a panel says what to do, outlines
where, and moves on once the step is done. Server administrators adapt the built-in tutorials and
write their own under **Settings → Tutorials**.

## Running a tutorial

Each tutorial in the list shows its summary, its number of steps and an estimated duration, with
**Start**. A tutorial you finished is marked **Completed** and offers **Start again**; one you stopped
part-way says **Stopped at step N** and offers **Continue** (where you left it) and **Start again**.
Tutorials marked **Administrators** are listed only for server administrators.

The panel sits at the bottom right of every page while a tutorial runs, and stays there from page to
page:

- The step's title and what to do. An outline appears around the control the step is about.
- **Fill** buttons type the example values into the form for you: a text field, a list (the option
  whose text or value matches), a check box. The field has to be on the page: open the form first.
- **Take me there** opens the page the step happens on, when you are somewhere else.
- **Waiting for you…** means the step finishes by itself once you have done it: something appears
  on the page, a page opens, or IRIS saves what you entered. A step that only explains things has
  **Next**; the last one has **Finish**. **Skip** marks a waiting step done by hand - it is not offered
  on a step whose result the next steps need (the id of a case it opens, for example). **Back**
  returns to the previous step.
- The two buttons in its header minimize the panel to a small pill (click the pill to bring it back)
  and stop the tutorial.

One tutorial runs at a time: starting another stops the one in progress, which you can continue later.
The panel moves to the bottom left when it would cover the control it is pointing at, and inside
pop-up forms it stays usable.

## The built-in tutorials

| Tutorial | Who sees it | Steps | What it does on the server |
|---|---|---|---|
| Run your first investigation | Everyone | 14 | Opens a case, adds two IOCs at once, puts a raw log date on the timeline, adds a task |
| Triage alerts from the keyboard | Everyone | 11 | Creates a practice alert, walks the queue with **j** / **k**, selects with **x**, escalates with **e** into a case |
| Hand over: report and close a case | Everyone | 9 | Opens a case, generates its report, requests a review, records the outcome and closes it |
| Shortcuts for power users | Everyone | 8 | Nothing: **Ctrl + K** into a case you pick, **Ctrl + /** into the top bar's Search box (shown to holders of `search_across_cases`; without it, skip that step), the button at the top of each case section, the date wand, the keys of the editors and of the alert queue (since `IRIS-NG-v2.52.0`) |
| Automate IRIS with the API | Everyone | 8 | Nothing: where your API key is, that it acts as you, a service account for scripts, a first `curl` call, renewing the key, the [API Reference](API-Reference) and webhooks; no step shows the key (since `IRIS-NG-v2.52.0`) |
| Build your first AI workflow | Administrators | 21 | Builds an [AI workflow](AI-Workflows) run by hand from a case's **Run** menu (the case menu in `IRIS-NG-v2.52.0`) that gathers the case and notifies its owner, checks and saves it, tries it in a test run on a case you pick (no message sent) and switches it on (since `IRIS-NG-v2.52.0`) |
| Track a vulnerability across a crisis | Everyone | 14 | Records a private catalogue vulnerability, opens a case with an affected asset and a finding, opens a war room, attaches the case and follows the vulnerability from the room's Scope (opening the room needs `war_rooms_create` since `IRIS-NG-v2.39.0`) |
| Write a tutorial for your team | Administrators | 9 | Writes a short tutorial under Settings → Tutorials and publishes it |

### Practice data and clean-up

The tutorials create real data. Their Fill buttons pick the **IrisInitialClient** customer, the
bootstrap customer kept for testing that [Metrics](Dashboard-Analytics#metrics) and
[Custom Dashboards](Custom-Dashboards#sharing-and-access) leave out, so practice cases count in no
figure.

The last step offers to delete what the tutorial created: **Delete case #N**, **Delete war room #N**,
**Delete AI workflow #N** (since `IRIS-NG-v2.52.0`) and, for a server administrator, **Delete catalogue
vulnerability #N**. The offer stands only for something you created after the tutorial started, and only with
the right you already have to delete it: full access to the case and (since `IRIS-NG-v2.16.10`) the
`standard_user` permission the case delete routes need, lead of the war room, server administrator for the
catalogue, and for an AI workflow *AI workflows manage* (or server administrator) and the workflow itself - its
owner or a server administrator. Otherwise
the step says why (for example "Case #N was not opened by you during this tutorial."). Case #1 is
never offered. A practice alert stays in the queue, escalated.

## Settings → Tutorials

Server administrators and, since `IRIS-NG-v2.39.0`, holders of `tutorials_manage`. The page lists **Built into IRIS** and **Written
by your team**, with **Refresh**, **Import** and **+ New tutorial**. Each row can be tried (a preview
in the panel), edited and exported.

- A built-in tutorial is **As shipped** until you save your own version of it, which replaces it for
  everyone (**Edited**). Unpublishing your version hides the tutorial (**Hidden**). **Restore** drops
  your version and brings back the one shipped with IRIS; a later release that improves a built-in
  tutorial reaches you only when you have not replaced it.
- A team tutorial is a **Draft** until it is **Published**. Deleting it removes it for everyone; a
  learner who is running it at that moment finishes the copy they started.

### The editor

**Title**, **Duration** (free text, such as "~5 min"), **Summary**, **Who sees it** (Everyone or
Administrators) and the **Published** switch; a published tutorial needs at least one step. Then the
steps, added with **+ Add a step**, reordered with the arrows and deleted with the bin:

| Field | What it holds |
|---|---|
| Step title | Shown at the top of the panel |
| What to do | The instructions. `**bold**` and `` `code` `` are rendered; `{name}` inserts a value captured by an earlier step; everything else is shown as typed |
| Highlight | One per line, a `data-tour` name or a CSS selector (`#case_name`). The first one visible on the page is outlined, so list the field inside a form first and the button that opens the form after it |
| "Take me there" link | A path on this server, such as `/case/ioc?cid={caseId}`; offered while the learner is on another page |
| Done when | See below |
| Fill buttons | A label, the field (a `data-tour` name or a CSS selector) and the value; up to 4 per step |
| Clean-up | Offer to delete the case, war room, catalogue vulnerability or (since `IRIS-NG-v2.52.0`) AI workflow whose id an earlier step captured |

**Done when** decides when the panel moves on:

| Choice | Done when | Captures |
|---|---|---|
| The learner clicks Next | Next is clicked | - |
| Something appears on the page | An element (a `data-tour` name or a CSS selector) becomes visible, such as a form opening | - |
| A page opens | The browser is on that path. `*` stands for any one path segment or any value of a query parameter; the parameters you list must match, others are ignored | A query parameter: `cid` as `caseId` |
| IRIS saves something (a request succeeds) | The page itself sends a request with that method and path (without its query; `*` stands for one segment) and it succeeds | Fields of the reply: `case_id`, or `data.alert_id` for the older routes that wrap their answer; digits pick a list element (`tutorials.0.ref`). A reply without the field does not complete the step |

A captured value is available to every later step as `{name}`, in the text, the highlights, the link,
the Fill values and the paths. The editor refuses a `{name}` that no earlier step captures (in the
text it is shown as typed), a link or path that does not start with a single `/`, and a request path
with a query.

**Try it** runs the tutorial as the editor holds it - saved or not - and never counts as completed.
It replaces any tutorial you are running. **Export** downloads the editor's tutorial as a file;
**Import** on the list loads one as a new draft. **Save** lists every problem at once.

Limits: 40 steps, a title of 120 characters, instructions of 1,500, 4 highlights, 4 Fill buttons and
4 captured values per step, 200 team tutorials, a 256 KB file.

### Names to point at

These controls carry a `data-tour` name, which a tutorial can point at (the built-in ones do):

| Name | Control |
|---|---|
| `case-new` | **Open a case** on the case queue |
| `case-form`, `case-create` | The new-case form and its **Create** button |
| `case-quick-add` | The button that adds an item in a case tab (Add IOC, Add event, Add task…) |
| `case-tab-summary`, `case-tab-notes`, `case-tab-assets`, `case-tab-iocs`, `case-tab-timeline`, `case-tab-graph`, `case-tab-tasks`, `case-tab-evidence` | The case tabs |
| `case-menu`, `case-report`, `case-edit`, `case-request-review`, `case-state` | The case's actions menu, its Generate report, Edit Case Details and Request review entries, and the state chip |
| `case-run` | **Run**, the lightning bolt in the case's header (since `IRIS-NG-v2.53.0`) |
| `ioc-form`, `event-form`, `task-form`, `event-date-parse` | The add-IOC, add-event and add-task forms, and the button that parses a pasted date |
| `switch-case` | The case switcher: the top bar's **Switch case**, and **Jump to a case** on Ctrl + K (since `IRIS-NG-v2.52.0`) |
| `profile-api-key`, `profile-api-renew` | Your API key on the profile page and its **Renew** button (since `IRIS-NG-v2.52.0`) |

Any other control is reached by a CSS selector, usually its `id`.

### The file format

A tutorial file is JSON in the format `iris-ng-tutorial/1`:

```json
{
  "format": "iris-ng-tutorial/1",
  "title": "Log a phishing report",
  "summary": "Open a case for a reported phishing mail.",
  "duration": "~3 min",
  "audience": "everyone",
  "steps": [
    {"title": "Open a case", "body": "On the case queue, click **Open a case**.",
     "anchor": ["case-new"], "goTo": "/overview",
     "waitFor": {"kind": "element", "anchor": ["case-form"]}},
    {"title": "Fill it in", "body": "Name it and click **Create**.",
     "anchor": ["case-create"],
     "fills": [{"label": "Case name", "anchor": "#case_name", "value": "Phishing report"}],
     "waitFor": {"kind": "request", "method": "POST", "path": "/api/v2/cases", "capture": {"caseId": "case_id"}}},
    {"title": "Done", "body": "Case #{caseId} is open.",
     "cleanup": [{"kind": "case", "var": "caseId"}]}
  ]
}
```

`audience` is `everyone` or `admins`; `waitFor.kind` is `element`, `page` or `request` (no `waitFor`
= Next); `cleanup` kinds are `case`, `war_room`, `vulnerability` and, since `IRIS-NG-v2.52.0`,
`ai_workflow` (which earlier releases refuse).

## Access

Every signed-in user runs the published tutorials meant for them; server administrators and holders of
`tutorials_manage` write and
edit them. Progress is kept per user on the server, so it follows you across browsers. Guests of the
[guest portal](Guest-Portal) never see tutorials. The routes are listed in the
[API Reference](API-Reference#added-in-iris-ng-v2130).
