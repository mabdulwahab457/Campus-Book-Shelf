# Campus Book Shelf

**Course:** Web Technologies (CSC 336)  
**Assignment:** Lab Assignment 3  
**Student name:** [Enter your full name]  
**Registration number:** [Enter your registration number]

Campus Book Shelf is a React + JavaScript project created with Vite. Its six sample books have a title, author, category, price in rupees, page count and description.

## Run on Windows

1. Extract the project ZIP. In VS Code, choose **File → Open Folder** and select the inner `campus-book-shelf` folder containing `package.json`.
2. Choose **Terminal → New Terminal**. Check Node and npm with `node -v` and `npm.cmd -v`. Use Node 22.12+ in the 22.x line, or Node 24 LTS.
3. Install the included versions and start Vite.

   ```powershell
   npm.cmd ci
   npm.cmd run dev
   ```

4. Open the Local URL printed in the terminal (usually `http://localhost:5173`). Keep the terminal running. Stop it with Ctrl+C.
5. If PowerShell reports that scripts are disabled, run the `npm.cmd` commands shown above. No execution-policy change is needed.

## Pages

| Page | Route | What it shows |
| --- | --- | --- |
| Home | `/` | Live clock and featured books loaded with a simulated delay |
| Books | `/books` | Searchable catalogue and category filter |
| Details | `/books/:id` | One book's cover, author, description, price and page count |
| Saved | `/saved` | Books saved in this browser |
| About | `/about` | Catalogue overview with counts by subject |
| Not Found | `*` | 404 message, Home button and a catalogue suggestion |

## Lab tasks in the code

| Task | Where to look |
| --- | --- |
| 1. Setup and page structure | `src/pages`, `src/components`, and `src/data/books.js` |
| 2. React Router | `src/main.jsx` wraps the app in BrowserRouter. `src/App.jsx` defines nested routes. Navbar uses NavLink, Layout renders Outlet, and Details uses useParams and useNavigate. |
| 3. State and effects | Books uses useState for search and category. Home uses useEffect for the loading delay and live clock. Both timers are cleared on unmount. |
| 4. Focus, context and storage | Books uses useRef to focus the input. SavedProvider shares saved IDs through SavedContext. The useLocalStorage hook loads and writes those IDs under the same key. |
| 5. Memoization | Books uses useMemo for search and category filtering. SavedProvider uses useCallback for the toggle handler. BookCard uses React's memo with stable book objects, a saved boolean and the stable handler. |

To recreate the initial scaffold, use `npm.cmd create vite@latest campus-book-shelf -- --template react` from a parent folder where that project directory does not already exist. Open the generated folder and use `npm.cmd install react-router-dom`. The supplied ZIP already includes the completed files and exact dependency lockfile.

## Test and capture

1. On Home, observe the clock and the featured books. Capture **Home**.
2. Click **Books** and capture the full list. Click **Go to Search** and confirm the input gains focus. Type `react` and select **Web Development**. Try **Design** with the same text to get zero results. Clear search and select **All**.
3. Open **React from Scratch** and capture **Details**. Use **Back to Books**.
4. Save **React from Scratch** and **Algorithms Made Visual**, then open **Saved**. Refresh, verify both books remain, and capture **Saved**. Click a saved button again to confirm it removes the book.
5. Open **About** and capture it. Append `/wrong-page` to the local site URL and capture **Not Found**. Try **Go to Home**.
6. On Windows, use Win+Shift+S to capture a region. Save all six images with distinct names. F12 → Console lets you check for errors.

Before submission, fill in your name and registration number above. Zip the updated `campus-book-shelf` folder without `node_modules` or `dist`. Submit the project ZIP and the six page screenshots.
