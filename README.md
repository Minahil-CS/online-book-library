# Athenaeum — Online Book Library

A responsive, web-based **Online Book Library** built with pure **HTML, CSS, and JavaScript**. Designed with an editorial layout, real-time search, multi-filter controls, book borrowing/returning workflows, and `localStorage` persistence—without requiring a backend server or external frameworks.

---

## Key Features

- **Live Library Metrics:** Real-time counters for Total Collection, Available Now, Checked Out, and Categories.
- **Instant Search & Filtering:** Search across book titles, authors, and ISBNs; filter by category pills, saved/bookmarked items, or availability status.
- **Flexible Sorting:** Sort books by Newest, Title (A–Z), or Highest Rated.
- **Full Book Management (CRUD):** Add new books, edit existing details, delete entries, and track borrower name and due dates when checking out or returning books.
- **Persistent Storage:** Automatically saves changes and user preferences in browser `localStorage`.
- **Theme Support:** Switch smoothly between light and dark modes with responsive layouts across desktop and mobile screens.

---

## Tech Stack

- **HTML5:** Semantic structure, accessible forms, and interactive modals.
- **CSS3:** Custom properties (CSS variables), responsive grid/flex layouts, editorial card styling, and light/dark themes.
- **JavaScript (ES6+):** State management, dynamic DOM rendering, search/filter/sort logic, validation, and `localStorage` sync.

---

## Project Structure

```text
athenaeum-online-book-library/
├── index.html      # Application markup, styles, and client-side logic
└── README.md       # Project documentation
````
Getting Started
Clone the repository:

Bash
git clone [https://github.com/Minahil-CS/athenaeum-online-book-library.git](https://github.com/Minahil-CS/athenaeum-online-book-library.git)
Navigate into the project folder:

Bash
cd athenaeum-online-book-library
Run the app:
Open index.html directly in any modern web browser, or serve it with a local static server such as VS Code Live Server.

Future Improvements
Export and import the library catalog as JSON or CSV files.

Add reading progress tracking and custom shelves.

Connect an external book API (such as Open Library) for auto-filling metadata by ISBN.
