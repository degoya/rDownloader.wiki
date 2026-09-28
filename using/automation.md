# Automation

An automation is a rule of the form **"when this happens, if this holds, do that"**. They are
configured in the application, not compiled in, and edited in a visual editor under **Automation**
(sidebar, or <kbd>6</kbd>).

![Automation: three automations with their trigger, version and last run, two switched on and one off](images/screenshots/17-automation.png)

## Triggers

Twelve, covering the whole lifecycle:

| Trigger | Fires when |
| --- | --- |
| Links arrived | Something reached the LinkGrabber |
| Download resolved | A link was resolved to a downloadable address |
| Download started | |
| Download finished | |
| Download failed | |
| Package finished | |
| Package failed | |
| Unpack step finished | |
| Script step finished | |
| Upload step finished | |
| Storage threshold changed | A storage root crossed its free-space threshold |
| Subscription accepted an item | |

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

**An action cannot name a URL, a path or a secret.** It picks from what is already configured —
which is what keeps an automation from becoming a way to make the service fetch or write anything
you like.

## The editor

Built from the **server's own vocabulary** rather than a second hand-kept list, so the editor and
the engine cannot drift apart. Nested `all`/`any`/`not` is shown in reading order rather than on a
canvas.

**Duplicate** on an automation copies it under a free name and opens the copy in the editor, for a
rule that differs from an existing one in a detail.

### Dry run

A dry run evaluates a trigger against a **real package** and reports, per automation, whether the
trigger matches and whether the condition holds — **without changing anything**. Use it before
letting a rule loose on the queue.

## Versioning and runs

- **Every save writes a new version**, and a run holds the version it started under. Editing a
  rule never changes what an in-flight run is judged by.
- The same event starts the same automation **at most once**.
- A run interrupted by a restart is **picked up again**.
- Failures back off and end as a recorded failure, visible in the run history.

### At-least-once, deliberately

The idempotency is on the **run**, not on the individual action. A webhook that was delivered but
interrupted while answering **is retried** — so a receiver can see the same call twice, and should
use the idempotency key to drop the repeat. The alternative, at-most-once, would mean losing
actions to a badly timed restart.

## Isolation

The engine subscribes to the **event bus** rather than hooking into the queue. A failing
automation therefore cannot affect the download that triggered it.

## Backing automations up

Automations can be written to a file and read back on another installation. The file references
categories and targets by name and carries no credentials.

## Related pages

- [Notifications](notifications) — the webhook targets an action can call
- [Storage, categories and rules](storage-categories-and-rules) — the condition vocabulary
- [Post-processing](post-processing) — the scripts directory an action runs from
- [The download queue](download-queue)
