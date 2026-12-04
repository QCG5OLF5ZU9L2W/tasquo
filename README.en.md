# Tasquo

**The practice's inbox with work preparation.** Everything someone has to handle lands in one list – paper from
the scanner, fax, e-mail, KIM, phone calls. For each item a language model prepares the tasks it finds in the
document; a person reviews, decides and closes them.

*[Deutsche Fassung](README.md)*

> Nothing gets lost, nothing gets forgotten.

## Status

**Specification only, nothing built yet.** Building starts once a step is defined and agreed.

## What Tasquo is

- A **standalone Nextcloud app**, self-hosted, multilingual.
- An **abstract inbox**: Tasquo knows no source by name. **Every source is its own plugin** – for example johp
  (documents), johm (e-mail), johv (phone), KIM, VisitPlan (free appointment slots), the back-check.
- **Simple in daily use:** one list; a small triangle expands each item; everything inside is collapsible;
  configuration sits behind a menu.
- **Context-dependent:** the work area shows only the tasks found in the document – with the supporting passage,
  a prepared draft and the facts from the practice systems.
- **Fault- and outage-tolerant:** every item always has a visible state; if something fails, the practice keeps
  working as today.

## What Tasquo is not

Not an archive, not a document management system, not a replacement for the practice management system or the
appointment planner, and it makes no medical assessments.

## Documents

The specification is written in German: [AGENTS.md](AGENTS.md) (goals, principles, decisions),
[PFLICHTENHEFT.md](PFLICHTENHEFT.md) (requirements), [PLUGINS.md](PLUGINS.md) (sources as plugins),
[CHANGELOG.md](CHANGELOG.md).

## License

GNU Affero General Public License, version 3 (`AGPL-3.0`), see [LICENSE](LICENSE).
