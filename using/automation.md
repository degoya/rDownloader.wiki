# Automation

An automation is a rule of the form **"when this happens, if this holds, do that"**, edited in a
visual editor under **Automation** (sidebar, or <kbd>6</kbd>).

![Automation: the Create automation card with New automation beside the list card of three automations, each with its trigger, version and last run, two switched on and one off](images/screenshots/17-automation.png)

## Triggers

Thirteen, covering the whole lifecycle:

| Trigger | Fires when |
| --- | --- |
| Links arrived | Something reached the LinkGrabber |
| Download resolved | A link was resolved to a downloadable address |
| Download started | |
| Download finished | |
| Download failed | |
| Package finished | |
| Package failed | |
| Unpacking finished | |
| Script finished | |
| Upload finished | |
| Storage threshold | A storage root crossed its free-space threshold |
| Subscription item | A subscription accepted an item |
| Usenet download beyond repair | A Usenet download was stopped because more PAR2 blocks are missing than its volumes can repair ([Usenet](usenet#a-download-that-cannot-be-repaired-stops-early)) |

## Conditions

Conditions reuse the **routing-rule vocabulary**: source, domain, extension, name, category,
state, failure code, size, kind — combined with `all`, `any` and `not`, nested as deeply as you
need.

An invalid condition is **refused while you write it**, not at trigger time. The operator list
narrows with the field, so a size compared with `contains` cannot be built at all.

## Actions

Up to **ten per automation**:

- call a configured [webhook](notifications),
- run a script from the post-processing scripts directory,
- move the package to a category,
- pause the package,
- resume the package.

**An action cannot name a URL, a path or a secret.** It picks from what is already configured, so
an automation cannot make the service fetch or write anything else.

## The editor

Nested `all`/`any`/`not` is shown in reading order.

**Duplicate** on an automation creates a switched-off copy under a free name and opens it in the
editor, for a rule that differs from an existing one in a detail.

### Dry run

A dry run evaluates the automation **as it stands in the form** — saved or not, switched on or
not — against a **real package**, and reports whether the trigger matches and whether the
condition holds, **without changing anything**. Use it before saving a rule or switching it on.

## Versioning and runs

- **Every save writes a new version**, and a run holds the version it started under. Editing a
  rule never changes what an in-flight run is judged by.
- **The version history** opens from the clock button on an automation's row: every saved
  version, newest first, with its date, trigger, condition and actions, and a *changed* mark on
  what it changed against the version before. **Restore** puts an older version's trigger,
  condition and actions back in force by saving them as a new version — name and on/off switch
  stay as they are, and the versions in between stay in the history.
- The same event starts the same automation **at most once**.
- A run interrupted by a restart is **picked up again**.
- Failures back off and end as a recorded failure, visible in the run history.

### At-least-once, deliberately

A webhook that was delivered but interrupted while answering **is retried**, so a receiver can see
the same call twice and should use the idempotency key to drop the repeat. The alternative would
be losing actions to a badly timed restart.

## Isolation

A failing automation cannot affect the download that triggered it.

## Backing automations up

Automations can be written to a file and read back on another installation. The file references
categories and targets by name and carries no credentials.

## Related pages

- [Notifications](notifications) — the webhook targets an action can call
- [Storage, categories and rules](storage-categories-and-rules) — the condition vocabulary
- [Post-processing](post-processing) — the scripts directory an action runs from
- [The download queue](download-queue)
