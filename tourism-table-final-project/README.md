# Belize Tourism Arrivals — CMPS2212 Observer Pattern Final Project

A web application that displays tourism arrival data for Belize (2021–2025), demonstrating the **Observer Pattern** through a clean separation of concerns between data logic and UI rendering.

---

## 📁 Project Structure

```
tourism-table-final-project/
├── index.html           # Main HTML file with table structure and controls
├── styles.css           # Styling for the entire application
├── data.json            # Raw tourism data (276 records)
├── js/
│   ├── main.js          # Composition root — wires everything together
│   ├── eventEmitter.js  # Pub/Sub event bus (Observer Pattern core)
│   ├── dataService.js   # Data/logic layer (Subject in Observer pattern)
│   └── ui.js            # View layer (Observer in Observer pattern)
└── README.md            # This file
```

---

## 🏗️ Architecture: The Observer Pattern

This project implements the **Observer Pattern** (also known as Pub/Sub or Publish-Subscribe):

- **Subject (Publisher)**: `dataService.js` — owns all data, performs filtering/sorting/pagination, and publishes events when state changes
- **Observer (Subscriber)**: `ui.js` — listens to events from the service and re-renders the DOM accordingly
- **Event Bus**: `eventEmitter.js` — the communication channel between Subject and Observer

The key principle: **the Service never touches the DOM, and the UI never filters/sorts data**. They communicate only through events.

```
User Input → UI Layer → Service Methods → State Change → Events Emitted → UI Renders
```

---

## 📄 File-by-File Explanation

### `index.html`

The static HTML template containing:

- **Controls Panel**: Search input, district/purpose/year filter dropdowns, and a reset button
- **Status Bar**: Shows how many rows are being displayed vs total
- **Data Table**: A `<table>` with sortable column headers (`data-sort-column` attributes) and an empty `<tbody>` populated dynamically
- **Pagination Controls**: First, Previous, Next, Last buttons with page info display
- **Row Detail Modal**: A hidden dialog that appears when clicking a row (extra credit feature)

All interactive elements use `data-role` attributes so JavaScript can find them without coupling to specific IDs.

**Key elements**:
- `[data-role="search"]` — Country search input
- `[data-role="filter-district"]`, `[data-role="filter-purpose"]`, `[data-role="filter-year"]` — Filter dropdowns
- `[data-role="sort-header"]` — Clickable table headers with `data-sort-column` specifying which column to sort by
- `[data-role="pagination"]` — Pagination navigation container
- `[data-role="row-detail"]` — Hidden modal for row details (extra credit)

---

### `styles.css`

Provides all visual styling including:
- Responsive layout and typography
- Table formatting with alternating row colors
- Sort indicator arrows on column headers (`.is-sort-asc`, `.is-sort-desc`)
- Purpose badges with color coding
- Pagination button states (enabled/disabled)
- Modal overlay and panel styling for row details
- Error state styling (`.is-error`)

---

### `data.json`

Contains 276 tourism arrival records with the following schema:

```json
{
  "id": 1,              // Unique identifier
  "year": 2025,         // Year of arrival (number)
  "month": "September", // Month name (string)
  "country": "Guatemala", // Origin country
  "district": "Stann Creek", // Belize district visited
  "purpose": "Business",    // Travel purpose
  "arrivals": 54,     // Number of visitors
  "avgStayNights": 4.1      // Average nights stayed
}
```

Districts: Belize, Cayo, Corozal, Orange Walk, Stann Creek, Toledo

Purposes: Leisure, Business, Family Visit, Conference, Education

Countries include: United States, Canada, Mexico, United Kingdom, France, Germany, Guatemala, Honduras, El Salvador, Netherlands, Australia

---

### `js/eventEmitter.js`

**Purpose**: Provides the core pub/sub mechanism for the Observer Pattern.

**Functions**:

| Function | Description |
|----------|-------------|
| `createEventEmitter()` | Factory function that returns an event bus object with `on`, `off`, and `emit` methods |
| `on(eventName, listener)` | Subscribe to an event. Multiple listeners per event are supported |
| `off(eventName, listener)` | Unsubscribe a specific listener from an event |
| `emit(eventName, payload)` | Publish an event, calling all registered listeners with the payload |

**Design notes**:
- Uses a plain object (`Object.create(null)`) as the internal listener registry
- Creates a snapshot of listeners before iteration, so adding/removing listeners during emit doesn't cause issues
- Wraps each listener call in try/catch so one failing listener doesn't prevent others from running
- Returns a frozen object to prevent external modification

**Events used in this project**:
- `data:loading` — Emitted when data fetch starts
- `data:loaded` — Emitted once data is successfully loaded
- `data:loadFailed` — Emitted if fetch fails
- `view:changed` — Emitted whenever visible rows change (after any search/filter/sort/page change)
- `row:selected` — Emitted when a row is clicked (extra credit)
- `row:deselected` — Emitted when the detail modal is closed (extra credit)

---

### `js/dataService.js`

**Purpose**: The **Subject** in the Observer Pattern. This file owns all application state, performs all data transformations, and emits events when state changes. It has ZERO knowledge of the DOM.

#### State Shape

```javascript
{
  status: 'idle' | 'loading' | 'ready' | 'error',
  allRows: Array<Row>,  // Full dataset, never mutated after load
  view: {
    searchTerm: '',           // Search text matched against country field
    filters: {
      district: '',           // '' means "no filter"
      purpose: '',
      year: '',               // Stored as string from <select>
    },
    sortColumn: null,         // e.g., 'arrivals'
    sortDirection: 'asc',     // 'asc' or 'desc'
    page: 1,                  // Current page (1-based)
    pageSize: 20,             // Fixed at 20 rows per page
  },
  selectedRowId: null,        // For extra credit row detail feature
}
```

#### Pure Helper Functions (no side effects)

| Function | Parameters | Purpose |
|----------|------------|---------|
| `applySearch(rows, searchTerm)` | Row array + search string | Filters rows where `country` contains the search term (case-insensitive). Returns original array if search is empty. |
| `applyFilters(rows, filters)` | Row array + filters object | Filters rows using AND logic — all non-empty filter criteria must match. Handles string comparison for `year` since select inputs emit strings. |
| `applySort(rows, sortColumn, sortDirection)` | Row array + column name + direction | Sorts rows by the specified column. Numeric columns use subtraction; strings use `localeCompare`. Special handling for months using `MONTH_ORDER` constant for calendar ordering. Always clones input array first. |
| `applyPagination(rows, page, pageSize)` | Row array + page number + page size | Slices out the chunk of rows for the current page. Pages are 1-based. |
| `computePageCount(rowCount, pageSize)` | Total rows + page size | Calculates total number of pages. Always returns at least 1. |
| `clampPage(page, pageCount)` | Current page + max pages | Ensures page stays within valid range [1, pageCount]. Prevents showing "page 7 of 3" after filters reduce results. |

#### Core Computation

| Function | Purpose |
|----------|---------|
| `recomputeAndEmit()` | **THE central method.** Executes the full pipeline: `allRows → search → filter → count → clamp page → sort → paginate → emit 'view:changed'`. Called after ANY view parameter changes. Does nothing if status isn't 'ready'. |

#### Public API Methods

| Method | Parameters | Purpose |
|--------|------------|---------|
| `load()` | None | Fetches `data.json`, populates `allRows`, transitions status through loading→ready/error. Emits `data:loading`, then `data:loaded`+`view:changed` or `data:loadFailed`. |
| `setSearch(term)` | Search string | Updates search term, resets to page 1, triggers recomputation |
| `setFilter(key, value)` | Filter key + value | Updates a single filter (district/purpose/year), validates key, resets to page 1, triggers recomputation |
| `setSort(column)` | Column name | Toggles sort direction if same column clicked; sets new column with 'asc' if different. Does NOT reset page. |
| `setPage(page)` | Page number | Sets current page directly (clamping happens in recomputeAndEmit) |
| `resetView()` | None | Resets all search/filters/sort to defaults while keeping loaded data |
| `selectRow(id)` | Row ID | Finds row in `allRows` by ID, emits `row:selected` (extra credit) |
| `clearSelection()` | None | Clears selection if active, emits `row:deselected` (extra credit) |

**Important design decisions**:
- All setter methods reset to page 1 EXCEPT `setSort()` — users expect their page position to persist when re-sorting
- `allRows` is NEVER mutated after loading — every helper returns a NEW array
- State is completely private (closure pattern) — exposed only through method calls and event payloads

---

### `js/ui.js`

**Purpose**: The **Observer** in the Observer Pattern. This file handles ALL DOM manipulation. It never filters, sorts, or paginates data — it only renders what the service gives it through event payloads.

#### DOM Element Cache

On mount, all relevant DOM elements are queried once and stored in the `els` object for fast access. Elements are found using `data-role` attributes rather than IDs, providing flexibility in HTML structure.

#### Formatting Helpers

| Function | Purpose |
|----------|---------|
| `formatNumber(n)` | Converts numbers to locale-formatted strings with thousands separators (e.g., `12345` → `"12,345"`) |

#### Renderer Functions

| Function | Parameters | Purpose |
|----------|------------|---------|
| `buildRowElement(row)` | Single row object | Creates a `<tr>` with 7 `<td>` cells: year, month, country, district, purpose (wrapped in badge span), arrivals (formatted), avgStayNights. Sets `data-row-id` for click handlers. |
| `renderTable(visibleRows)` | Array of rows | Clears tbody, renders either an "empty row" message or builds all rows into a DocumentFragment for efficient single-append rendering. |
| `renderSortIndicators(sortColumn, sortDirection)` | Column name + direction | Removes all sort classes from headers, then adds `is-sort-asc` or `is-sort-desc` to the active header. |
| `renderPagination(page, pageCount)` | Current page + total pages | Updates page info text ("Page X of Y"), enables/disables navigation buttons based on current position. |
| `renderStatus(totalFiltered, totalAll, visibleCount)` | Three counts | Builds status message showing visible rows vs filtered vs total. Uses formatted numbers. Removes error class. |
| `showStatus(message, opts)` | Message + options | Sets status text and optionally toggles error styling. |

#### Extra Credit Renderers

| Function | Parameters | Purpose |
|----------|------------|---------|
| `showDetail(row)` | Row object | Populates modal fields with row data, makes modal visible, highlights matching table row with `is-selected` class |
| `hideDetail()` | None | Hides modal, removes row highlight |

#### DOM Event Handlers

| Handler | Triggered By | Action |
|---------|--------------|--------|
| `onSearchInput(domEvent)` | Search input (every keystroke) | Calls `dataService.setSearch()` with current value |
| `onFilterChange(domEvent)` | Filter dropdown change | Maps `data-role` to filter key, calls `dataService.setFilter()` |
| `onSortHeaderClick(domEvent)` | Table header click | Finds closest `<th>` with `data-sort-column`, calls `dataService.setSort()` |
| `onResetClick()` | Reset button click | Clears all input values in DOM, calls `dataService.resetView()` |
| `onPageFirst/Prev/Next/Last()` | Pagination button clicks | Calls `dataService.setPage()` with calculated page number |
| `onRowClick(domEvent)` | Table body click | Finds clicked row's `data-row-id`, calls `dataService.selectRow()` (extra credit) |
| `onDetailClose()` | Close button click | Calls `dataService.clearSelection()` |
| `onDetailBackdropClick(domEvent)` | Modal backdrop click | Closes modal if click was on backdrop itself |
| `onEscapeKey(domEvent)` | Escape key press | Closes modal if visible |

#### Subscription Wiring

| Function | Purpose |
|----------|---------|
| `subscribe(eventName, handler)` | Wrapper around `eventBus.on()` that tracks subscriptions for cleanup |
| `wireSubscriptions()` | Connects all event handlers: `data:loading` → show loading message, `data:loadFailed` → show error, `view:changed` → render everything, `row:selected` → show detail modal, `row:deselected` → hide detail modal |

#### Lifecycle Methods

| Method | Purpose |
|--------|---------|
| `mount()` | Queries all DOM elements, attaches event listeners, wires up service subscriptions |
| `unmount()` | Removes all event listeners and unsubscribes from service events (cleanup) |

**Pagination tracking**: Two module-level variables (`currentPage`, `currentPageCount`) track the current pagination state so the pagination button handlers know what page to navigate to. These update on every `view:changed` event.

---

### `js/main.js`

**Purpose**: The composition root — creates all components and wires them together. Should not need modification.

```javascript
// Create the event bus (communication channel)
const eventBus = createEventEmitter();

// Create the data service (injects event bus + data URL)
const dataService = createDataService(eventBus, './data.json');

// Create the UI (injects event bus, data service, and DOM root)
const ui = createUI(eventBus, dataService, document.body);

// Mount the UI (attaches DOM listeners + event subscriptions)
ui.mount();

// Load the data (triggers the entire flow)
dataService.load();
```

**Dependency injection pattern**: Neither the service nor the UI creates the event bus — it's injected from outside. This makes both components independently testable.

---

## 🔄 Data Flow Example

When a user types "Canada" in the search box:

1. Browser fires `input` event on search element
2. `onSearchInput()` handler calls `dataService.setSearch("Canada")`
3. Service updates `state.view.searchTerm`, resets page to 1
4. Service calls `recomputeAndEmit()`:
   - Filters `allRows` through `applySearch()` → only Canada rows remain
   - Applies any active filters
   - Clamps page number
   - Applies current sort
   - Paginates to current page
   - Emits `view:changed` with filtered, sorted, paginated rows
5. UI's `view:changed` subscription fires:
   - `renderTable()` rebuilds the table body
   - `renderPagination()` updates page controls
   - `renderStatus()` shows "Showing X of Y rows (filtered from Z total)"
   - `renderSortIndicators()` refreshes sort arrows

---

## ✅ Features Implemented

- **Search**: Case-insensitive country name search
- **Filters**: District, purpose, and year filters (AND logic)
- **Sorting**: Click any column header to sort ascending/descending
- **Pagination**: 20 rows per page with navigation controls
- **Reset**: Clear all filters and search in one click
- **Row Detail Modal** (Extra Credit): Click any row to see full details in a modal dialog
- **Keyboard Support**: Press Escape to close the modal
- **Accessibility**: ARIA attributes on modal, semantic HTML structure

---

## 🚀 Running the Project

Since this project uses ES modules (`type="module"` in the script tag), it must be served over HTTP — you cannot simply open `index.html` directly due to CORS restrictions on `fetch()`.

**Option 1: Python**
```bash
cd tourism-table-final-project
python -m http.server 8000
```

**Option 2: Node.js**
```bash
npx serve tourism-table-final-project
```

**Option 3: VS Code**
Install the "Live Server" extension, right-click `index.html`, and select "Open with Live Server".

Then navigate to `http://localhost:8000` (or the port shown).

---

## 📚 Key Concepts Demonstrated

1. **Observer Pattern**: Decoupled communication via events
2. **Separation of Concerns**: Data logic separate from presentation
3. **Dependency Injection**: Components receive dependencies rather than creating them
4. **Closure Pattern**: Private state encapsulated in closures
5. **Event Delegation**: Single listeners on parent elements handle child events
6. **DocumentFragment**: Efficient batch DOM updates
7. **Pure Functions**: Predictable helpers with no side effects
