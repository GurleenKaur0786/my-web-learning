# My Web Development Learning Diary 🚀

> **Gurleen Kaur** · MERN Stack Course · DMN - Digital Marketing Nurture · Started: June 22, 2026

This repository is my daily learning diary for the MERN Stack course. Every folder is a snapshot of that day — notes, code, and experiments — committed the same day I studied it.

---

## 👩‍💻 About Me

| Field | Detail |
|---|---|
| Name | Gurleen Kaur |
| Course | MERN Stack (Full Stack Web Development) |
| Institute | DMN — Digital Marketing Nurture |
| Started | June 22, 2026 |
| Goal | Job-ready Full Stack Developer |

---

## 📅 Weekly Progress

---

### 🗓️ Week 1 — HTML & CSS Fundamentals (June 22 – June 26)

**Theme:** Building the skeleton — structure and styling from scratch.

| Date | Folder | Topic |
|---|---|---|
| June 22 | `june-22/` | HTML Tags & Multimedia |
| June 23 | `june-23/` | Anchor Tags & Forms |
| June 24 | `june-24/` | CSS & Page Layouts |
| June 25 | `june-25/` | Internal & External CSS |
| June 26 | `june-26/` | Background Images, Web Fonts & Shadows |

---

#### 📌 June 22 — HTML Tags & Multimedia

**What I learned:**
- HTML document structure: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`
- Semantic tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
- Text tags: `<h1>`–`<h6>`, `<p>`, `<span>`, `<strong>`, `<em>`, `<br>`, `<hr>`
- Multimedia: `<img>` with `src`, `alt`, `width`, `height`; `<video>` with `controls`, `autoplay`, `loop`; `<audio>` with `controls`
- `<figure>` and `<figcaption>` for accessible media
- Why `alt` text matters for accessibility and SEO

**Key takeaway:** Semantic HTML isn't just about structure — it helps screen readers, search engines, and future developers understand your page.

---

#### 📌 June 23 — Anchor Tags & Forms

**What I learned:**
- `<a>` tag: `href`, `target="_blank"`, `rel="noopener noreferrer"` (why it's important for security)
- Linking: external URLs, internal page sections (`#id`), email (`mailto:`), phone (`tel:`)
- Form elements: `<form>`, `<input>` (types: text, email, password, number, checkbox, radio, file, submit), `<textarea>`, `<select>` + `<option>`, `<button>`
- Form attributes: `action`, `method` (GET vs POST), `name`, `id`, `placeholder`, `required`, `disabled`, `readonly`
- Label association with `<label for="id">`
- Basic form validation using HTML5 attributes: `required`, `minlength`, `maxlength`, `pattern`, `type="email"`

**Key takeaway:** Forms are how users talk to your backend — getting them right (validation, accessibility, labels) matters from day one.

---

#### 📌 June 24 — CSS & Page Layouts

**What I learned:**
- How CSS works: rules, selectors, declarations (`property: value`)
- Selector types: element, class (`.`), id (`#`), universal (`*`), grouping (`,`), descendant (` `), child (`>`)
- The CSS Box Model: `content` → `padding` → `border` → `margin`
- `box-sizing: border-box` and why it makes layout math easier
- Display types: `block`, `inline`, `inline-block`, `none`
- Units: `px`, `%`, `em`, `rem` — when to use which
- Basic layout with `width`, `max-width`, `height`, `overflow`

**Key takeaway:** The box model is the foundation of every layout — once you internalize it, most CSS bugs become obvious.

---

#### 📌 June 25 — Internal & External CSS

**What I learned:**
- Three ways to add CSS: inline (`style=""`), internal (`<style>` in `<head>`), external (`.css` file + `<link>`)
- Why external CSS is best practice (separation of concerns, caching, reusability)
- CSS specificity rules: inline > id > class > element
- Specificity calculation: `(0,1,0,0)` for id, `(0,0,1,0)` for class, `(0,0,0,1)` for element
- Pseudo-classes: `:hover`, `:focus`, `:active`, `:nth-child()`, `:first-child`, `:last-child`
- Pseudo-elements: `::before`, `::after`, `::placeholder`
- The `!important` rule and why to avoid it

**Key takeaway:** Understanding specificity saves hours of debugging — if your styles aren't applying, specificity is usually why.

---

#### 📌 June 26 — Background Images, Web Fonts & Shadows

**What I learned:**
- Background properties: `background-color`, `background-image: url()`, `background-size` (cover, contain, px/%), `background-position`, `background-repeat`, `background-attachment: fixed` (parallax effect)
- Shorthand: `background: color url() repeat position / size`
- Google Fonts: how to embed via `<link>` in HTML or `@import` in CSS
- `@font-face` for self-hosted custom fonts
- `font-family` stack: web font + fallback + generic (`sans-serif`)
- `box-shadow`: `offset-x offset-y blur spread color` — multiple shadows with commas
- `text-shadow`: same syntax, applied to text
- `filter` property basics: `drop-shadow()`, `blur()`

**Key takeaway:** Background images + shadows are what separate flat pages from visually polished ones.

---

### 🗓️ Week 2 — Advanced CSS & JavaScript Basics (June 29 – July 3)

**Theme:** Making pages dynamic — layout power tools and JavaScript fundamentals.

| Date | Folder | Topic |
|---|---|---|
| June 29 | `june-29/` | CSS Flexbox & Grid Layout |
| June 30 | `june-30/` | CSS Positioning |
| July 1 | `july-01/` | CSS Animations |
| July 2 | `july-02/` | JavaScript Data Types |
| July 3 | `july-03/` | JS Functions, Event Handling, Async/Await & Fetch API |

---

#### 📌 June 29 — CSS Flexbox & Grid Layout

**What I learned:**

**Flexbox** (one-dimensional layout):
- `display: flex` on the container
- Main axis vs cross axis
- `flex-direction`: row (default), column, row-reverse, column-reverse
- `justify-content`: flex-start, flex-end, center, space-between, space-around, space-evenly
- `align-items`: stretch, flex-start, flex-end, center, baseline
- `flex-wrap`: nowrap (default), wrap
- `gap` between flex items
- Child properties: `flex-grow`, `flex-shrink`, `flex-basis`, shorthand `flex: 1`
- `align-self` to override for individual items

**Grid** (two-dimensional layout):
- `display: grid` on the container
- `grid-template-columns`: e.g. `repeat(3, 1fr)`, `200px auto 1fr`
- `grid-template-rows`
- `gap` (row-gap and column-gap)
- `grid-column: span 2` to make items span multiple columns
- `place-items: center` shorthand for centering

**When to use which:**
- Flexbox → nav bars, card rows, centering things, one-directional layouts
- Grid → page layouts, galleries, dashboards, two-dimensional structures

**Key takeaway:** Flexbox and Grid together can build any layout — no need for floats or hacks ever again.

---

#### 📌 June 30 — CSS Positioning

**What I learned:**
- `position: static` — default, follows normal document flow
- `position: relative` — offset from its own normal position, doesn't remove from flow
- `position: absolute` — removed from flow, positioned relative to nearest non-static ancestor
- `position: fixed` — stays fixed to the viewport (use for sticky navbars, floating buttons)
- `position: sticky` — hybrid: relative until scroll threshold, then fixed
- Offset properties: `top`, `right`, `bottom`, `left`
- `z-index`: controls stacking order (higher = on top); only works on positioned elements
- Stacking context: what creates a new one (transform, opacity, z-index on positioned elements)

**Key takeaway:** `absolute` inside a `relative` container is the most common pattern — once you get that, overlays, tooltips, and dropdowns make sense.

---

#### 📌 July 1 — CSS Animations

**What I learned:**
- `transition`: smooth change between two states — `transition: property duration timing-function delay`
  - e.g. `transition: all 0.3s ease-in-out`
  - Triggered by state changes like `:hover`, `:focus`
- `@keyframes`: define a named animation with percentage steps
  ```css
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(-10px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  ```
- `animation` shorthand: `name duration timing-function delay iteration-count direction fill-mode`
  - `animation-iteration-count: infinite` for looping
  - `animation-fill-mode: forwards` to keep the final state
- `transform` functions: `translate()`, `rotate()`, `scale()`, `skew()` — hardware-accelerated, smooth
- `will-change: transform` hint for browser optimization

**Key takeaway:** Use `transform` and `opacity` for animations — they don't trigger layout reflow and are GPU-accelerated.

---

#### 📌 July 2 — JavaScript Data Types

**What I learned:**
- **Primitive types** (immutable, stored by value):
  - `string`: `"hello"`, `'world'`, `` `template ${literal}` ``
  - `number`: integers and floats, `NaN`, `Infinity`
  - `boolean`: `true` / `false`
  - `null`: intentional absence of value
  - `undefined`: variable declared but not assigned
  - `symbol`: unique identifier (ES6)
  - `bigint`: for very large integers (ES2020)
- **Reference types** (stored by reference):
  - `object`: `{ key: value }` — key-value pairs
  - `array`: `[1, 2, 3]` — ordered list (special object)
  - `function`: callable object
- `typeof` operator — common gotchas: `typeof null === 'object'` (historical bug)
- Type coercion: `==` vs `===` — always use `===`
- Truthy and falsy values: `0`, `""`, `null`, `undefined`, `NaN`, `false` are falsy
- Variable declarations: `var` (function-scoped, avoid), `let` (block-scoped, reassignable), `const` (block-scoped, not reassignable)

**Key takeaway:** Always use `const` by default, `let` when you need to reassign — never `var`.

---

#### 📌 July 3 — JS Functions, Event Handling, Async/Await & Fetch API

**What I learned:**

**Functions:**
- Function declaration: `function greet(name) { return "Hi " + name; }`
- Function expression: `const greet = function(name) { ... }`
- Arrow function: `const greet = (name) => "Hi " + name`
- Default parameters: `function greet(name = "World") { ... }`
- Rest parameters: `function sum(...nums) { ... }`
- Higher-order functions: `map()`, `filter()`, `reduce()`, `forEach()`

**Event Handling:**
- `element.addEventListener('event', callback)`
- Common events: `click`, `input`, `change`, `submit`, `keydown`, `mouseover`, `DOMContentLoaded`
- Event object: `e.target`, `e.preventDefault()`, `e.stopPropagation()`
- Event bubbling and capturing

**Promises & Async/Await:**
- Callback hell → Promises → Async/Await
- `Promise`: `.then()`, `.catch()`, `.finally()`
- `async function` always returns a Promise
- `await` pauses execution until Promise resolves
- Error handling: `try { } catch(err) { }`

**Fetch API:**
- `fetch(url)` returns a Promise
- `response.json()` to parse JSON response
- Sending POST: `fetch(url, { method: 'POST', headers: {...}, body: JSON.stringify(data) })`

**Key takeaway:** Async/Await is just cleaner syntax over Promises — understanding both is essential for working with APIs.

---

### 🗓️ Week 3 — React, MERN Stack & EMS Project Days 1–4 (July 6 – July 11)

**Theme:** Entering the MERN world — React, Node, Express, MongoDB, and building a real project.

| Date | Folder | Topic |
|---|---|---|
| July 6 | `july-06/` | React & MERN Stack Basics |
| July 8 | `EMS-Day1/` | EMS Project Day 1 — Frontend & Backend Setup |
| July 9 | `EMS-Day2/` | EMS Project Day 2 — Authentication |
| July 10 | `EMS-Day3/` | EMS Project Day 3 — Admin Dashboard |
| July 11 | `EMS-Day4/` | EMS Project Day 4 — Department Feature |

---

#### 📌 July 6 — React & MERN Stack Basics

**What I learned:**

**MERN Stack overview:**
- **M**ongoDB — NoSQL database (documents instead of tables)
- **E**xpress.js — backend web framework for Node.js
- **R**eact — frontend UI library (component-based)
- **N**ode.js — JavaScript runtime on the server

**React fundamentals:**
- What is a Single Page Application (SPA) vs Multi Page Application (MPA)
- Component-based architecture — UI as a tree of reusable components
- JSX — JavaScript + XML-like syntax that compiles to `React.createElement()`
- Virtual DOM — React's diffing algorithm for efficient updates
- Vite vs Create React App — why Vite is faster (ES modules, no bundling in dev)
- Project setup: `npm create vite@latest`
- Understanding `package.json`, `node_modules`, `src/`, `public/`

**Key takeaway:** React's power is components — once you think in components, building complex UIs becomes manageable.

---

#### 📌 July 8 — EMS Project Day 1: Frontend & Backend Setup

**What I built:**

**Frontend (Vite + React + Tailwind CSS):**
- `npm create vite@latest ems-frontend -- --template react`
- Installed and configured Tailwind CSS v3
- Set up folder structure: `src/components/`, `src/pages/`, `src/context/`, `src/utils/`
- Created placeholder `App.jsx` with React Router setup

**Backend (Node.js + Express):**
- `npm init -y` and installed: `express`, `mongoose`, `dotenv`, `cors`, `bcryptjs`, `jsonwebtoken`
- Created Express app in `server.js`
- Folder structure: `routes/`, `controllers/`, `models/`, `middleware/`
- Set up `.env` for `PORT`, `MONGO_URI`, `JWT_SECRET`
- Configured CORS to allow requests from frontend
- Connected to MongoDB Atlas using Mongoose

**Key takeaway:** Setting up the project structure properly from day one saves a lot of refactoring later.

---

#### 📌 July 9 — EMS Project Day 2: Authentication

**What I built:**

**Backend:**
- `User` Mongoose model: `name`, `email`, `password` (hashed), `role` (admin/employee)
- `POST /api/auth/login` — validates credentials, returns JWT
- Password hashing with `bcryptjs`: `bcrypt.hash()` on save, `bcrypt.compare()` on login
- JWT generation: `jwt.sign({ id, role }, secret, { expiresIn: '1d' })`
- Auth middleware: `jwt.verify()` to protect routes, attaches `req.user`

**Frontend:**
- Login page UI with Tailwind CSS
- `AuthContext` using React Context API — stores `user`, `token`, `login()`, `logout()`
- Storing JWT in `localStorage`
- Axios instance with `Authorization: Bearer <token>` header interceptor
- Admin dashboard (layout only) and Employee dashboard (layout only)

**Key takeaway:** JWT is stateless — the server doesn't store sessions, the client proves identity on every request by sending the token.

---

#### 📌 July 10 — EMS Project Day 3: Admin Dashboard Components

**What I built:**

**Admin Dashboard UI:**
- `Sidebar` component — navigation links with React Router `<NavLink>` for active styling
- `Navbar` component — top bar with user greeting and logout button
- `SummaryCard` component — reusable card showing a count with icon and label (employees, departments, etc.)
- `DashboardSummary` — renders a grid of `SummaryCard`s
- `DepartmentList` component — fetches and displays departments in a table

**Protected Routes:**
- `PrivateRoute` component wrapping `<Outlet />` — redirects to `/login` if no token
- `AdminRoute` — additionally checks `user.role === 'admin'`
- React Router v6 nested routes with layout routes

**Key takeaway:** Route protection in React is just conditional rendering — if no auth, redirect; if wrong role, redirect.

---

#### 📌 July 11 — EMS Project Day 4: Department Feature

**What I built:**

**Backend — Department API:**
- `Department` Mongoose model: `name` (required, unique), `description`, `createdAt`
- `GET /api/departments` — fetch all departments
- `POST /api/departments` — create new department (admin only)
- `DELETE /api/departments/:id` — delete by ID (admin only)
- All routes protected with auth middleware

**Frontend — Department Management:**
- `AddDepartment` component — controlled form with `useState`, calls `POST /api/departments`
- Department list table with department name, description, and delete button
- API calls using Axios with the auth token from context
- State refresh after adding/deleting — re-fetch department list

**Key takeaway:** Every CRUD operation maps to an HTTP method — GET (read), POST (create), PUT/PATCH (update), DELETE (delete). Keep it RESTful.

---

### 🗓️ Week 4 — Backend Deep Dive & EMS Day 5 (July 13 – July 18)

**Theme:** Going deeper — MongoDB internals, Express patterns, JWT mastery, React hooks.

| Date | Folder | Topic |
|---|---|---|
| July 13 | `july-13/` | MongoDB Concepts In Depth |
| July 14 | `EMS-Day5/` | EMS Project Day 5 — Edit Department |
| July 16 | `july-16/` | Express.js & REST API Concepts |
| July 17 | `july-17/` | JWT Authentication In Depth |
| July 18 | `july-18/` | React Fundamentals & Hooks |

---

#### 📌 July 13 — MongoDB Concepts In Depth

**What I learned:**

**Core concepts:**
- Document model: JSON-like BSON documents instead of rows
- Collections = tables, Documents = rows (but flexible schema)
- `_id` field: auto-generated `ObjectId` — unique across the collection

**Mongoose:**
- Schema definition: `new Schema({ field: { type, required, default, unique } })`
- Model: `mongoose.model('Department', DepartmentSchema)`
- CRUD: `.find()`, `.findById()`, `.create()`, `.findByIdAndUpdate()`, `.findByIdAndDelete()`
- Query chaining: `.find().sort().limit().select()`
- `populate()` — joins documents across collections (like SQL JOIN)
  - e.g. Employee has `department: ObjectId` → `Employee.find().populate('department')`

**Relationships:**
- Embedding vs Referencing — when to embed (small, rarely changing data) vs reference (large, shared data)
- One-to-many: Employee belongs to one Department

**Indexes:**
- `{ unique: true }` on schema field creates a unique index
- `Schema.index({ field: 1 })` for query performance
- Why indexes speed up reads but slow down writes

**Key takeaway:** MongoDB is flexible, but that freedom means YOU enforce your data structure via Mongoose schemas.

---

#### 📌 July 14 — EMS Project Day 5: Edit Department

**What I built:**

**Backend:**
- `PUT /api/departments/:id` — update department by ID
- Finds document with `findByIdAndUpdate(id, update, { new: true })` — `new: true` returns updated doc

**Frontend:**
- `EditDepartment` component — same form as AddDepartment but pre-filled
- Fetches existing department data with `GET /api/departments/:id` on mount
- Pre-fills form fields using `useEffect` + `useState`
- On submit: calls `PUT /api/departments/:id`, navigates back to list on success
- React Router `useParams()` to get department ID from URL
- `useNavigate()` to redirect after successful update

**Key takeaway:** Edit forms are just Add forms with pre-filled data — the pattern is: fetch on mount, populate state, submit to PUT instead of POST.

---

#### 📌 July 16 — Express.js & REST API Concepts

**What I learned:**

**Express fundamentals:**
- `app.use()`, `app.get()`, `app.post()`, `app.put()`, `app.delete()`
- Request object: `req.params`, `req.query`, `req.body`, `req.headers`
- Response methods: `res.json()`, `res.status()`, `res.send()`, `res.redirect()`

**Routing:**
- `express.Router()` for modular route files
- Mounting routers: `app.use('/api/departments', departmentRouter)`
- Route parameters: `/departments/:id`

**Middleware:**
- Middleware = function that runs between request and response
- `app.use(express.json())` — parses JSON body
- `app.use(cors())` — enables Cross-Origin requests
- Custom middleware signature: `(req, res, next) => { ...; next(); }`
- Error-handling middleware: `(err, req, res, next) => { ... }` (4 params)
- Middleware order matters — defined top to bottom

**Controller pattern:**
- Separate business logic into `controllers/` files
- Route file just maps URL + method to controller function
- Easier to test and maintain

**REST conventions:**
| Method | Path | Action |
|---|---|---|
| GET | `/departments` | List all |
| GET | `/departments/:id` | Get one |
| POST | `/departments` | Create |
| PUT | `/departments/:id` | Replace |
| PATCH | `/departments/:id` | Partial update |
| DELETE | `/departments/:id` | Delete |

**Key takeaway:** Consistent REST conventions make your API predictable — any developer can guess your endpoints without reading docs.

---

#### 📌 July 17 — JWT Authentication In Depth

**What I learned:**

**JWT Structure:**
- Three base64url-encoded parts separated by `.`: `header.payload.signature`
- **Header**: `{ "alg": "HS256", "typ": "JWT" }`
- **Payload**: `{ "id": "...", "role": "admin", "iat": 1720000000, "exp": 1720086400 }`
- **Signature**: `HMACSHA256(base64(header) + "." + base64(payload), secret)`
- Decode at [jwt.io](https://jwt.io) — the payload is readable, NOT encrypted (don't put passwords in it)

**How it works:**
1. Client logs in → server verifies credentials → server signs JWT with secret → sends to client
2. Client stores token (localStorage or cookie)
3. Client sends token in `Authorization: Bearer <token>` header on every request
4. Server verifies signature with secret → trusts the payload → processes request

**Security considerations:**
- `localStorage` — vulnerable to XSS attacks
- `HttpOnly Cookie` — not accessible to JS, safer but needs CSRF protection
- Short expiry (`15m`) + Refresh tokens (longer expiry, stored in HttpOnly cookie)
- Never store sensitive data in payload — it's only Base64, not encrypted

**Token expiry:**
- `jwt.sign(payload, secret, { expiresIn: '1d' })`
- Expired token → 401 Unauthorized → redirect to login

**Key takeaway:** JWT proves identity without server-side sessions — the secret is what makes the signature unforgeable.

---

#### 📌 July 18 — React Fundamentals & Hooks

**What I learned:**

**Components:**
- Functional components: `const MyComponent = ({ prop }) => { return <JSX />; }`
- Props: read-only data passed from parent to child
- Props drilling problem → solved by Context API or state management libs

**Hooks:**

`useState`:
```js
const [count, setCount] = useState(0);
// setCount(count + 1) — triggers re-render
```

`useEffect`:
```js
useEffect(() => {
  // runs after render
  fetchData();
  return () => { /* cleanup */ }; // runs before unmount or before next effect
}, [dependency]); // runs when dependency changes; [] = run once on mount
```

`useContext`:
```js
const { user, logout } = useContext(AuthContext);
// reads from nearest Provider above in the tree
```

`useRef`:
- Holds a mutable value that doesn't trigger re-render
- DOM access: `ref.current` → the actual DOM element

`useNavigate` / `useParams` (React Router):
```js
const navigate = useNavigate(); // navigate('/path')
const { id } = useParams();    // from URL /path/:id
```

**Component lifecycle (with hooks):**
- Mount → `useEffect(() => {}, [])` runs
- Update → `useEffect(() => {}, [dep])` runs when dep changes
- Unmount → cleanup function in `useEffect` runs

**Key takeaway:** `useEffect` with an empty dependency array `[]` = componentDidMount. With dependencies = componentDidUpdate for those values. Cleanup return = componentWillUnmount.

---

## 🏗️ Current Project — Employee Management System (EMS)

> Started July 8, 2026 · Full Stack MERN Application

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite), Tailwind CSS, React Router v6 |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose ODM |
| Auth | JWT (JSON Web Tokens) |
| HTTP Client | Axios |

### Features Built

- [x] User authentication — Login with JWT, protected routes
- [x] Admin dashboard — Sidebar, Navbar, Summary statistics cards
- [x] Employee dashboard — Role-based view
- [x] Department management — Add, List, Edit, Delete departments
- [ ] Employee CRUD — Add, Edit, Delete, Search, Filter employees *(in progress)*
- [ ] Leave management module
- [ ] Payroll module

### Day-by-Day EMS Progress

| Day | Date | What Was Built |
|---|---|---|
| Day 1 | July 8 | Vite + React + Tailwind frontend; Express + MongoDB backend scaffolding |
| Day 2 | July 9 | Login page, AuthContext, JWT generation + middleware, Admin & Employee dashboards |
| Day 3 | July 10 | Sidebar, Navbar, Summary cards, Department list, Protected routes (role-based) |
| Day 4 | July 11 | AddDepartment form, Department Mongoose model, full CRUD REST API |
| Day 5 | July 14 | EditDepartment feature — pre-filled form, PUT API route, useParams + useNavigate |

### Project Folder Structure

```
my-web-learning/
│
├── june-22/          # HTML Tags and Multimedia
├── june-23/          # Anchor Tags and Forms
├── june-24/          # CSS and Page Layouts
├── june-25/          # Internal and External CSS
├── june-26/          # Background Images, Web Fonts, Shadows
│
├── june-29/          # CSS Flexbox and Grid Layout
├── june-30/          # CSS Positioning
├── july-01/          # CSS Animations
├── july-02/          # JavaScript Data Types
├── july-03/          # JS Functions, Events, Async/Await, Fetch API
│
├── july-06/          # React and MERN Stack Basics
├── EMS-Day1/         # EMS — Frontend + Backend Setup
├── EMS-Day2/         # EMS — Auth (Login, JWT)
├── EMS-Day3/         # EMS — Admin Dashboard + Protected Routes
├── EMS-Day4/         # EMS — Department Feature (CRUD)
│
├── july-13/          # MongoDB Concepts In Depth
├── EMS-Day5/         # EMS — Edit Department Feature
├── july-16/          # Express.js and REST API Concepts
├── july-17/          # JWT Authentication In Depth
└── july-18/          # React Fundamentals and Hooks
```

> Each folder contains a `notes.md` with detailed notes from that day.

---

## 🎯 Goals

- [x] Update this diary every single day
- [ ] Complete the MERN Stack course
- [x] Build Employee Management System
- [ ] Build 2+ real-world portfolio projects
- [ ] Get job-ready as a Full Stack Developer

---

*Updated daily. Follow along my journey!* 🚀
