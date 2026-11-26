# Pinned Apps: helping students organize campus resources

**Designer:** Allan Rojas  
**Context:** Course design project, Assignments 2-4  
**Deliverable:** Interactive student dashboard prototype  
**[Open the live prototype](https://watsoncsulahack.github.io/assignment4-pinned-apps-mvp/)** · [Back to the repository](../README.md)

## 1. Problem definition and evidence

The project started with a practical difficulty: after signing into the CSULB Microsoft apps landing page, it was hard to identify which app provided a particular campus resource. Career-related tasks were distributed across CareerLink, BeachNexus, and Events & Orgs. A large app list and unfamiliar names made the next step unclear.

Assignment 2 frames this as a discoverability problem with possible consequences for access to employment opportunities, networking, and workshops. These consequences are the motivation for the project, rather than measured findings. Its description of underuse is not accompanied by usage analytics.

The starting evidence was Allan's own experience and one informal conversation with a student who did not know ChatGPT Edu was included with her university account. That conversation illustrated a broader awareness gap; it was not a structured interview study.

![Campus app-grid example included in Assignment 2](assets/existing-dashboard.png)

*The assignment identifies this example as already customized to bring frequently used apps toward the top. It illustrates the density and naming problem; it is not an untouched default dashboard or a controlled before-and-after comparison.*

### Goal, assumptions, and stakeholders

The long-term goal was to help students find and use career-related resources more easily. The scoped design target was the app landing page after sign-in.

| Element | Documented framing |
| --- | --- |
| Primary users | Students navigating campus applications |
| Stakeholders | Students, the Career Development Center, and IT support |
| Risky assumption | Students want a university networking resource when established alternatives such as LinkedIn exist |
| Communication assumption | University email reaches students, including those who prefer personal email |
| Learning questions | How do students use career services, what platforms do they prefer, and where do access problems arise? |
| Design hypothesis | A persistent place for selected apps could make repeat access easier |

### Current journey

The assignment maps the journey as deciding on a task, signing in and completing two-factor authentication, choosing the relevant campus app, and interacting with the destination service. It also describes switching to familiar external platforms when the campus route becomes frustrating.

Two pain points appear: sign-in friction and difficulty choosing an app. The project selected the second for intervention. The prototype begins after sign-in and does not change authentication.

## 2. Reference patterns

Assignment 3 reviews two existing interface approaches as lightning demos.

| Reference | Patterns observed | Relevance |
| --- | --- | --- |
| iOS home screen | Persistent dock, prominent frequently used apps, movable grid, folders | Keep important destinations accessible and allow personal organization |
| Nextcloud dashboard | Essential-app quick links and cards with recent updates | Reduce repeated navigation and surface useful information |

These were design references, rather than a comparative usability evaluation. Rich preview cards remained an alternative; the selected prototype emphasizes pinning and organization.

## 3. Eight concepts and the selected direction

The Crazy 8s exercise produced eight alternatives:

| Concept | Idea explored |
| --- | --- |
| App preview card | Show useful updates on the landing page |
| Top quick-access bar | Reserve a strip for essential apps |
| Pinned apps | Bring selected apps into a dedicated section |
| Grouped apps | Bundle related destinations |
| Sidebar drawer | Put app navigation along the side |
| Sort-by menu | Reorder apps using familiar sort controls |
| Bottom quick-access bar | Place essential shortcuts below the grid |
| Tags | Filter apps through thematic labels |

![Original Crazy 8s exploration showing eight alternatives](assets/crazy-8s.jpeg)

Allan selected **pinned apps** because it offered a simple organizational change with minimal disruption to the existing interface. It retained recognizable cards and the grid while giving students control over which resources appeared first.

This choice sets a boundary: pinning helps students return to resources they already recognize. On its own, it does not explain unfamiliar names, unify services, or establish awareness of resources students have never discovered.

## 4. Solution sketch and storyboard

The three-panel solution sketch specifies the central loop: open the app menu, pin the app into a section at the top, and use the same menu to unpin it.

![Three-panel sketch of the pin and unpin interaction](assets/solution-sketch.jpeg)

The six-panel storyboard expands the flow to multiple pins, drag rearrangement, grouping, and returning an app to the regular grid.

![Six-panel storyboard showing the home screen, pinning, arranging, grouping, and unpinning](assets/storyboard.jpeg)

### Storyboard to implementation

| Storyboard intent | Current prototype | Difference or constraint |
| --- | --- | --- |
| Find an app in the home grid | Sample campus app cards and search | No live university catalog |
| Open an app's three-dots menu | Per-card pin action | Menu controls stay present rather than appearing only on hover |
| Move selected apps to the top | Dedicated Pinned apps section | Pinned cards are excluded from the remaining All apps grid |
| Add new pins first | Pins follow the shared saved app order | Pin recency does not determine placement |
| Arrange multiple pins | Edge-based drag reorder and animated reflow | Dragging is disabled during search |
| Group related apps | Center drop creates a folder or adds an app | A group is pinned if it or any member is pinned |
| Open a group | Folder preview opens a member-app popover | Member buttons simulate opening with a message |
| Unpin and return to the grid | Individual apps can be unpinned | Groups must be ungrouped first; the storyboard's group menu option is not implemented |

These differences keep the original intent and delivered behavior reviewable together.

## 5. Visual and interaction execution

The prototype preserves a familiar dashboard structure: a navigation sidebar, a clear page title, search, category tabs, and card grids. Pinned apps sit above the remaining apps, creating a visible priority while retaining the app-card model.

The interface uses a light neutral background, white panels, muted borders, blue accents, colored letter icons, and consistent spacing. Group cards preview up to four member icons. Drag targets and group creation receive visual feedback; cards animate into new positions. At narrower widths, the sidebar moves above the main content.

The three-dots menu exposes pinning without a permanent full-size control on every card. An empty-state message explains how to start pinning. Folder popovers provide a compact view of related apps. These are implemented interface choices; their usability still needs evaluation with students.

## 6. Implementation and completion scope

Assignment 4 records the published prototype URL. The implementation uses HTML, CSS, and plain JavaScript with no build step or backend.

Pins, groups, and ordering persist in browser `localStorage` using `csulb.pinnedApps`, `csulb.appGroups`, and `csulb.appOrder`. Search matches app names and group/member names. The code includes mouse drag and touch-and-hold handlers, group previews, folder popovers, empty-state text, and a clear-pins action.

This completes the course artifact from framing through interactive visual execution. It is not a deployed change to the university portal. The sample catalog contains 14 apps; account navigation and category tabs are placeholders, and there is no real authentication, app launch integration, usage analytics, or account synchronization.

## 7. Validation and next steps

The assignments contain no formal usability sessions, task-completion results, timing measurements, or adoption data. The project demonstrates design reasoning and a working prototype; measured improvement in student outcomes remains to be established.

Proposed next steps, rather than work already completed:

1. **Test the core task.** Ask students to find CareerLink, pin related resources, and return after a reload. Observe success, time, and confusion against the existing experience.
2. **Test discoverability.** Evaluate finding the pin action, distinguishing grouping from reordering, and understanding what Clear pins preserves.
3. **Check recovery and consistency.** Evaluate pin order, grouped-app unpinning, ungrouping, and empty search results; reconcile differences with the storyboard.
4. **Review accessibility.** Add accessible names to icon-only controls, keyboard alternatives to dragging, focus handling, and screen-reader feedback. Verify contrast and reduced-motion behavior before making compliance claims.
5. **Address first-time discovery.** Explore task-oriented descriptions for unfamiliar career apps and test whether these help students select a destination.
6. **Evaluate real integration.** Work with university stakeholders on sign-in context, a live catalog, launch destinations, account-based persistence, privacy, and support needs.

The central scope tradeoff: a small organizational feature provides a concrete response to repeat-access friction, while resource awareness requires additional design and validation.

## Source materials

| Artifact | Content retained |
| --- | --- |
| Assignment 2 | Problem, goals, assumptions, stakeholders, journey, target focus, and dashboard example |
| Assignment 3 | Lightning demos, eight alternatives, selected direction, solution sketch, and storyboard |
| Assignment 4 | Submitted live prototype URL |
| [Current source](../app.js) | Implemented interactions and persistence behavior |

This case study synthesizes the supplied Assignments 2-4. Sketches are extracted from Assignment 3; the dashboard example is extracted from Assignment 2. iOS and Nextcloud are references discussed in the original assignment. The original assignment PDFs are not included in this repository.
