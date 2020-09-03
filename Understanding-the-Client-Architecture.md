## Core Components
A detail of the core React Components used to build our client interface.

_Note this list is non-exhaustive, and excludes auxiliary/fragmented components._

### BuildSnapshotContainer
The component responsible for fetching commit-build information and generating BuildSnapshots as its children.
### BuildSnapshot
The component used to display build information for an individual commit.
For details of the exact information displayed, see the [documentation for our REST API](www.google.com).

The BuildSnapshot can occupy two [states](https://reactjs.org/docs/hooks-state.html).
#### Collapsed
Only the Header portion is displayed. The header mostly displays commit information.
#### Open
The Component is extended, and the Tray portion is exposed. The tray portion contains commit commit meta data, as well as the bulk of the information on individual buildbots that built the commit.
### Header
Barebones Navigation Element, providing external links to information about BuildBot and our project.

## Data Retrieval

The client will retrieve BuildBot data via a GET Request to the REST API. This request will be performed as the BuildSnapshotContainer is [mounted](https://reactjs.org/docs/hooks-effect.html).