# Pinned Apps - Student Dashboard Design

A student dashboard prototype that makes frequently used campus resources easier to reach. The project follows a design process from problem framing and eight exploratory sketches to a storyboard and an interactive HTML, CSS, and JavaScript interface.

**[Try the live prototype](https://watsoncsulahack.github.io/assignment4-pinned-apps-mvp/)** · **[Read the design case study](docs/design-case-study.md)**

## The problem

Finding career resources can be difficult when students must choose among many campus apps with unfamiliar names. CareerLink, BeachNexus, and Events & Orgs support related tasks but appear as separate destinations. The project began with Allan Rojas's experience navigating the CSULB Microsoft apps landing page and an informal conversation about awareness of campus services.

The design focuses on organizing the dashboard after sign-in. Students can pin important apps at the top, rearrange cards, and group related resources while keeping the familiar app-grid layout.

## From problem to prototype

| Stage | Work completed | Evidence |
| --- | --- | --- |
| Frame | Defined the problem, goal, risky assumptions, stakeholders, current journey, and target area | [Assignment 2: problem framing](docs/design-case-study.md#1-problem-definition-and-evidence) |
| Explore | Reviewed iOS and Nextcloud patterns; sketched eight alternatives; selected pinned apps for a focused change | [Assignment 3: exploration](docs/design-case-study.md#3-eight-concepts-and-the-selected-direction) |
| Specify | Drew a three-panel solution sketch and six-panel storyboard covering pinning, ordering, grouping, and unpinning | [Sketches and storyboard](docs/design-case-study.md#4-solution-sketch-and-storyboard) |
| Execute | Delivered a working visual prototype with browser-persisted organization | [Live demo](https://watsoncsulahack.github.io/assignment4-pinned-apps-mvp/) · [Assignment 4: prototype](docs/design-case-study.md#6-implementation-and-completion-scope) |

![Crazy 8s sheet exploring previews, quick access bars, pinning, grouping, a sidebar, sorting, and tags](docs/assets/crazy-8s.jpeg)

The selected direction prioritizes a small, familiar interaction: open an app's three-dots menu and pin it to a dedicated section. Grouping and rearrangement extend that idea in the storyboard and implementation.

## Try the interactions

1. Open an app's three-dots menu and choose **Pin app**. It moves to **Pinned apps**.
2. Pin additional apps. Drag near a card's left or right edge to reorder; drag over its center to create a group or add an app to a group.
3. Click a folder preview to see its apps in a popover. **Ungroup** returns them to individual cards.
4. Use **Unpin app** to return an individual app to **All apps**. Grouped apps must be ungrouped before unpinning.
5. Search by app name, or by a group's name or member app names. Dragging is disabled during search.
6. Reload to retain pins, groups, and ordering in the same browser. **Clear pins** removes pins while retaining groups and ordering.

The code also includes touch-and-hold drag handling and a responsive layout.

## Scope and evidence

**Design by Allan Rojas**, documented across Assignments 2-4. This is a completed course prototype. App cards use sample data; folder app buttons show a simulated opening message. Navigation links and category tabs are visual placeholders. There is no university sign-in, live service integration, backend, or cross-device synchronization.

The assignments document personal observations, one informal student conversation, and interface references. They do not supply a formal usability study or measured improvements in task time, adoption, or career outcomes. The [case study](docs/design-case-study.md#7-validation-and-next-steps) identifies what should be tested next.

## Run locally

No build step or package installation is needed. From this directory:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`. A consistent local origin keeps `localStorage` behavior predictable.

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard structure, navigation, search, app sections, and folder popover |
| `style.css` | Card grid, typography, menus, responsive layout, and interaction feedback |
| `app.js` | Sample catalog, pinning, search, drag ordering/grouping, popovers, and persistence |
| [`docs/design-case-study.md`](docs/design-case-study.md) | Design rationale, alternatives, storyboard mapping, limitations, and next steps |

This independent student concept references the CSULB/Microsoft dashboard experience. It is not an official university or Microsoft product.

