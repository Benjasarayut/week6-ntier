---

### 2. ไฟล์ `docs/ANALYSIS.md`
(เอาไว้ในโฟลเดอร์ `docs/` เนื้อหาเน้นวิเคราะห์ปัญหาที่เราแก้ไปครับ)

```markdown
# Analysis Report: N-Tier Architecture Implementation

## 1. Introduction
The objective of this lab was to transition a monolithic application into an **N-Tier Architecture**. This involved separating the static file serving (Nginx), business logic (Node.js), and database (PostgreSQL) into distinct layers.

## 2. Architecture Analysis

### Tier 1: Web Server (Nginx)
* **Responsibility:** Handling incoming HTTPS requests, offloading SSL encryption, serving static assets (`style.css`, `index.html`), and proxying API requests to the backend.
* **Configuration:** Configured a `server` block listening on port 443 with SSL certificates. A `location /api` block forwards traffic to `localhost:3000`.

### Tier 2: Application Server (Node.js)
* **Responsibility:** Executes business rules and processes API requests.
* **Implementation:** The backend connects to the database using a Connection Pool to manage resources efficiently. It exposes RESTful endpoints for the frontend.

### Tier 3: Database (PostgreSQL)
* **Responsibility:** Stores persistent data.
* **Schema:** A `tasks` table containing fields for `title`, `status`, `priority`, and timestamps.

## 3. Implementation Challenges & Solutions

During the implementation, several critical issues were encountered and resolved:

### 🔴 Issue 1: CSS Not Loading (404 Error)
* **Problem:** Accessing `localhost:3000` showed raw HTML without styles.
* **Analysis:** In an N-Tier setup, the Node.js server is designed to serve only API data (JSON), not static files.
* **Solution:** Configured Nginx to serve the `public/css` and `public/js` directories directly. Accessing the app via `https://taskboard.local` resolved the styling issue.

### 🔴 Issue 2: Database Connection Failure
* **Problem:** The application crashed with `db.query is not a function`.
* **Analysis:** The `database.js` module was not exporting the query function correctly for the connection pool.
* **Solution:** Rewrote the database configuration to export a wrapper function:
    ```javascript
    module.exports = {
        query: (text, params) => pool.query(text, params),
        pool
    };
    ```

### 🔴 Issue 3: Task Movement Logic (Optimistic UI Failure)
* **Problem:** Moving a task from "In Progress" to "Done" caused it to bounce back to "To Do".
* **Analysis:**
    1.  **Hydration:** The repository returned raw JSON, but the controller expected a Task model instance with methods like `toJSON()`.
    2.  **Logic Flaw:** The `moveToNextStatus` function picked the first available status index, which incorrectly selected "To Do" (backward movement) instead of "Done".
* **Solution:**
    * Implemented full data hydration (`new Task(row)`) in the Service layer.
    * Hardcoded the one-way status flow (`To Do` -> `In Progress` -> `Done`) to prevent invalid backward transitions.
    * Switched to `taskRepository.update()` for reliable status updates.

## 4. Final Result Verification

### System Status
* **HTTPS:** Secure connection established.
* **Database:** Successfully connected (Green indicator).
* **Task Management:** Tasks can be created, moved, and deleted without errors.

### Screenshots

**1. Complete N-Tier UI (https://taskboard.local)**
![Final Dashboard](../image_e9d7c0.png)
*(Replace this with your actual screenshot path)*

**2. API & Data Flow Verification**
![Backend Logs](../image_ea319f.png)
*(Replace this with your actual screenshot path)*

## 5. Conclusion
The implementation successfully demonstrates the benefits of N-Tier architecture: improved security (via Reverse Proxy), separation of concerns, and maintainability. All critical bugs regarding database connectivity and business logic were identified and resolved.