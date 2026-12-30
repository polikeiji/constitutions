# Tree shape: the grouped top level

A project may gather what it runs under one top-level folder and the records of what was
tested under another, in place of the flat top level [tree-shape.md](tree-shape.md) lays out.

## The grouped top level

```text
docs/
  technical/             everything tree-shape.md puts at the top for what the project runs
    environments/
    local-development/
    <application>/       the same sections as in the flat tree, less what moved to qa/
    <batch-process>/
    devops/
    cloud/
    saas/
  qa/                    the records of what was tested, and how
    test-reports/        UI test reports, one folder per surface
    unit-tests/          one page per application: the suites that need no deployed environment
    integration-tests/   the suites run against a deployed environment
    <agent>-evaluation/  one folder per evaluated agent: its cases, harness and judge
  security/              one document per security scan in use, and the reports of its runs
  specs/ adrs/ constitutions/ legal/ business-plan/   organised by document type, as in the flat tree
  design-handoffs/
  <reference-data>/
```

`technical/` and `qa/` are the suggested names, and a project that picks others uses them
everywhere these documents say `technical/` or `qa/`. Every path another document gives for
a folder that moved gains its group's name: `docs/test-reports/` is `docs/qa/test-reports/`.

## Why group

A reader arriving at the top of the site sees a handful of categories instead of twenty-odd
folders, and the folders kept by document type stop being lost among the applications. The
flat tree stays the default: grouping pays once the application and area folders crowd the
top level, and before that it only adds a level to every path.

`technical/` is not a document type. It holds the same folders the flat tree puts at the top,
one level down, and inside it the application is still the noun a reader arrives with, so
the reasons tree-shape.md gives for having no `guides/`, `architecture/` or `api/` at the top
hold unchanged inside the group.

`qa/` is a group by kind, and that is deliberate: it collects records whose kind is what a
reader searches by, the test the flat tree already applies to `test-reports/`. A reviewer
asking what was tested, and how, finds every suite and every report in one place rather than
one application folder at a time.

`security/` stays at the top, in neither group. `qa/` records whether the product does what
it should, while security also covers the cloud account, the pipelines and the dependencies.
What the folder holds is in [scan-documents.md](../security/scan-documents.md). A project
that grouped its tree while scans were still filed under `qa/` moves them to `security/`, and
records the move where it recorded the grouping.

## Recorded once, never mixed

A project chooses grouping in an ADR, because it moves every path the links and the docs
build cite, and a reader meeting the second shape needs to know it was chosen. A project
does not mix the two shapes. An application left at the top beside a `technical/` holding
the rest gives every lookup two places to try, which is what a tree shape exists to prevent.

## What moves to `qa/`

- **An application's `tests.md`** becomes `qa/unit-tests/<application>.md` for the suites
  that run without a deployed environment, and pages under `qa/integration-tests/` for those
  run against one, which often reach more than one application.
  [applications.md](applications.md) rules 9 to 12 govern these pages as they govern
  `tests.md`.
- **The evaluation-pipeline design** in an application's `agents/` becomes
  `qa/<agent>-evaluation/`, beside the cases, harness and judge it describes.
  [agents.md](agents.md) rules 9 to 12 govern it there.
- **UI test reports** keep their surface folders under `qa/test-reports/`; see
  [ui-test-reports.md](ui-test-reports.md).

The application's folder `README.md` links each page that moved out of it, so a reader who
arrives at the application still finds its tests from there. A page whose name the tree
fixes keeps that status after the move: `qa/unit-tests/<application>.md` splits into sibling
files past the budget, as [file-organization.md](file-organization.md) rule 5 splits
`tests.md`.

## Depth

In a grouped tree, file-organization.md rule 5 counts its two levels from the group folder:
`docs/technical/<application>/software-design/` and `docs/qa/test-reports/<surface>/` are the
deepest. The group adds a category, not a subject; counting it would push every section
folder past the cap and leave no room for the sections the flat tree permits.
