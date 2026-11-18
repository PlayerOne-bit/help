# React Web Fundamentals — Beginner to Practical

> A practical beginner guide to React with Vite, JavaScript, CSS, API fetching, page navigation, and animations.
>
> **Stack:** React + Vite + JavaScript + CSS + React Router  
> **Goal:** Build a small multi-page website that loads data from an API and has responsive styling and simple animations.

---

## 0. What React Does

React is a JavaScript library for building user interfaces (UI).

Instead of manually changing HTML every time data changes, you describe what the UI should look like. React updates the page when your data/state changes.

A website can be divided into reusable **components**:

```text
App
├── Navbar
├── HomePage
│   ├── Hero
│   └── ProductList
│       └── ProductCard (reused many times)
└── Footer
```

### React terms

| Term | Simple meaning |
|---|---|
| Component | Reusable UI piece, usually a function |
| JSX | HTML-like syntax written inside JavaScript |
| Props | Data passed from a parent component to a child |
| State | Data that can change and cause UI to update |
| Hook | React function such as `useState` or `useEffect` |
| Render | React displays a component's UI |
| Router | Controls which page/component is displayed for a URL |

---

# 1. Create a React Project

Install Node.js (LTS) first. Then open a terminal:

```bash
npm create vite@latest react-fundamentals -- --template react
cd react-fundamentals
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### Common commands

```bash
npm run dev       # Run development server
npm run build     # Create production build
npm run preview   # Preview production build locally
```

---

# 2. Understand the Project Files

Typical starter structure:

```text
react-fundamentals/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
└── index.html
```

- `main.jsx` — starts React and mounts it into the HTML page.
- `App.jsx` — the main component; your app's UI begins here.
- `index.css` — global styles (body, fonts, default rules).
- `App.css` — styles for app/components (you can split styles into more files).
- `public/` — static files you want served directly.

## `main.jsx`

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

React finds the HTML element with `id="root"` and renders your `App` inside it.

---

# 3. Components and JSX

A component is a function that returns UI. Component names must start with a capital letter.

```jsx
function Welcome() {
  return <h1>Hello, React!</h1>;
}

export default Welcome;
```

Use the component inside another component:

```jsx
function App() {
  return (
    <main>
      <Welcome />
      <p>My first React page.</p>
    </main>
  );
}
```

### JSX rules

- Return one parent element (or use a fragment `<>...</>`).
- Use `className` instead of HTML's `class`.
- Close tags: `<img />`, `<input />`.
- Put JavaScript expressions inside `{}`.
- JSX comments: `{/* comment */}`.

```jsx
const userName = "Alex";

function Greeting() {
  return <h1>Hello, {userName}!</h1>;
}
```

---

# 4. Props — Pass Data Into Components

Props let a parent component send values to a child component.

```jsx
function UserCard({ name, role }) {
  return (
    <article className="user-card">
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}

function App() {
  return (
    <>
      <UserCard name="Alex" role="Developer" />
      <UserCard name="Jamie" role="Designer" />
    </>
  );
}
```

`name` and `role` are props. The component receives them and displays them.

### Props are read-only

A component should not directly change the props it receives. If it needs to change something, use state or ask the parent to update it through a callback.

---

# 5. State — Data That Changes

Use `useState` when the UI needs to react to changing data.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Add 1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </section>
  );
}
```

### How to read this

```jsx
const [count, setCount] = useState(0);
```

- `count` — current state value.
- `setCount` — function to update it.
- `0` — initial value.

**Don't mutate state directly.** Use the setter:

```jsx
// Incorrect
count = count + 1;

// Correct
setCount(count + 1);

// Often safer when based on the previous value
setCount((previous) => previous + 1);
```

### Common UI state examples

```jsx
const [isMenuOpen, setIsMenuOpen] = useState(false);
const [searchText, setSearchText] = useState("");
const [selectedTab, setSelectedTab] = useState("all");
const [items, setItems] = useState([]);
```

---

# 6. Events — Respond to User Actions

React event handlers use camelCase.

```jsx
function ButtonExample() {
  function handleClick() {
    alert("Button clicked!");
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

Do not call the function immediately:

```jsx
// Wrong: runs during render
<button onClick={handleClick()}>Click</button>

// Correct: React calls it after a click
<button onClick={handleClick}>Click</button>

// Correct when passing an argument
<button onClick={() => handleClick("hello")}>Click</button>
```

### Input events

```jsx
import { useState } from "react";

function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search..."
      />
      <p>You typed: {query}</p>
    </div>
  );
}
```

This is called a **controlled input**: React state holds its value.

---

# 7. Conditional Rendering

Show different UI depending on a condition.

```jsx
function LoginStatus({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <p>Welcome back!</p> : <p>Please log in.</p>}
    </div>
  );
}
```

Use `&&` when you only want to display something if true:

```jsx
{isLoggedIn && <button>Logout</button>}
```

Loading/error/empty states are common conditions when working with APIs:

```jsx
if (loading) return <p>Loading...</p>;
if (error) return <p>Something went wrong.</p>;
if (items.length === 0) return <p>No data found.</p>;

return <ItemList items={items} />;
```

---

# 8. Lists — Render Arrays

Use `.map()` to turn an array into UI.

```jsx
const fruits = ["Apple", "Banana", "Mango"];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li key={fruit}>{fruit}</li>
      ))}
    </ul>
  );
}
```

### Why `key`?

A key helps React identify each item when the list changes. Use a stable ID when available—not the array index for lists that can be reordered, added, or removed.

```jsx
{users.map((user) => (
  <UserCard key={user.id} name={user.name} role={user.role} />
))}
```

---

# 9. Styling With CSS

## 9.1 CSS file

Import a CSS file in a component:

```jsx
import "./HomePage.css";
```

```css
/* HomePage.css */
.hero {
  padding: 4rem 2rem;
  background: #f2f5ff;
  border-radius: 1rem;
}

.hero h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

## 9.2 CSS class names

```jsx
function Hero() {
  return (
    <section className="hero">
      <h1>Build something useful.</h1>
      <p>Learning React step by step.</p>
    </section>
  );
}
```

## 9.3 Global styles

Put general styles in `src/index.css`:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  color: #202124;
  background: #f7f8fa;
}

button,
input {
  font: inherit;
}

img {
  max-width: 100%;
}
```

## 9.4 Layout: Flexbox

Good for rows or columns of items.

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
```

Useful properties:
- `display: flex`
- `justify-content` — alignment along the main axis
- `align-items` — alignment along the cross axis
- `gap` — space between children
- `flex-wrap: wrap` — allow items to wrap

## 9.5 Layout: Grid

Good for cards, galleries, and dashboard layouts.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}
```

Responsive grid:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```

## 9.6 Responsive design

Use media queries when layout needs to change at smaller widths.

```css
.nav-links {
  display: flex;
  gap: 1rem;
}

@media (max-width: 700px) {
  .nav-links {
    flex-direction: column;
  }

  .hero {
    padding: 2rem 1rem;
  }
}
```

Start with a mobile-friendly layout, then adjust for larger screens—or design desktop first and make sure the mobile experience still works.

---

# 10. Directing Different Pages (React Router)

A multi-page React website usually uses client-side routing. The URL changes and React displays a different page component without a full page reload.

Install React Router:

```bash
npm install react-router
```

## 10.1 Suggested folder structure

```text
src/
├── components/
│   ├── Navbar.jsx
│   └── Footer.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Products.jsx
│   └── NotFound.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## 10.2 Set up routes

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from "react-router";
import Navbar from "./components/Navbar";
import Home from "./pages/Home";
import About from "./pages/About";
import Products from "./pages/Products";
import NotFound from "./pages/NotFound";

export default function App() {
  return (
    <BrowserRouter>
      <Navbar />

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/products" element={<Products />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

> Depending on your React Router version/setup, imports may be from `react-router` or `react-router-dom`. Follow the installed version's documentation. The examples here use the current `react-router` package style.

## 10.3 Link between pages

Use `Link` rather than a normal anchor for internal React navigation.

```jsx
// Navbar.jsx
import { Link } from "react-router";

export default function Navbar() {
  return (
    <nav className="navbar">
      <Link to="/">My Website</Link>

      <div className="nav-links">
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/products">Products</Link>
      </div>
    </nav>
  );
}
```

### Create page components

```jsx
// pages/Home.jsx
export default function Home() {
  return <h1>Home Page</h1>;
}
```

```jsx
// pages/About.jsx
export default function About() {
  return <h1>About Page</h1>;
}
```

```jsx
// pages/Products.jsx
export default function Products() {
  return <h1>Products Page</h1>;
}
```

```jsx
// pages/NotFound.jsx
export default function NotFound() {
  return <h1>404 — Page not found</h1>;
}
```

## 10.4 Route parameters

For a detail page such as `/products/25`:

```jsx
import { Route, Routes } from "react-router";
import ProductDetail from "./pages/ProductDetail";

<Routes>
  <Route path="/products/:id" element={<ProductDetail />} />
</Routes>
```

Inside the detail component:

```jsx
import { useParams } from "react-router";

export default function ProductDetail() {
  const { id } = useParams();

  return <h1>Product ID: {id}</h1>;
}
```

The `id` comes from the URL. You can use it to fetch that specific product from your API.

## 10.5 Nested layouts

Use a layout for pages that share a sidebar, navbar, or footer. Nested routes can render inside an `Outlet`.

```jsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div className="dashboard">
      <aside>Dashboard sidebar</aside>
      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

Conceptually:

```text
DashboardLayout
├── Sidebar
└── Outlet
    ├── DashboardHome
    ├── Customers
    └── Settings
```

---

# 11. Fetching Data From an API

An API is a way for your frontend to request data from a server.

Example public API used in this tutorial: `https://jsonplaceholder.typicode.com`

## 11.1 Simple fetch

```jsx
async function getPosts() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts");

  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  const posts = await response.json();
  return posts;
}
```

- `fetch(url)` sends the request.
- `response.ok` checks whether the HTTP response was successful.
- `response.json()` reads JSON from the response.
- `async/await` makes asynchronous code easier to read.

## 11.2 Fetch inside `useEffect`

```jsx
import { useEffect, useState } from "react";

export default function PostsPage() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadPosts() {
      try {
        setLoading(true);
        setError("");

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/posts"
        );

        if (!response.ok) {
          throw new Error(`Request failed: ${response.status}`);
        }

        const data = await response.json();
        setPosts(data);
      } catch (err) {
        setError(err.message || "Could not load posts.");
      } finally {
        setLoading(false);
      }
    }

    loadPosts();
  }, []);

  if (loading) return <p>Loading posts...</p>;
  if (error) return <p className="error">{error}</p>;

  return (
    <section>
      <h1>Posts</h1>

      {posts.map((post) => (
        <article key={post.id} className="post-card">
          <h2>{post.title}</h2>
          <p>{post.body}</p>
        </article>
      ))}
    </section>
  );
}
```

### What does `useEffect` do here?

```jsx
useEffect(() => {
  // Effect code
}, []);
```

The empty dependency array means this effect runs after the component mounts (in development, Strict Mode may run an extra setup/cleanup cycle to help detect issues).

Use `useEffect` for side effects such as:
- fetching data
- subscriptions
- timers
- interacting with browser APIs

Do not use it for every calculation or to derive one state value from another unnecessarily.

---

# 12. API Requests: GET, POST, PUT/PATCH, DELETE

Typical CRUD API actions:

| HTTP method | Purpose | Example |
|---|---|---|
| GET | Read | Get products |
| POST | Create | Add a product |
| PUT | Replace/update | Update an entire record |
| PATCH | Partially update | Change a product's name |
| DELETE | Remove | Delete a product |

## 12.1 GET

```jsx
const response = await fetch("http://localhost:5000/api/products");
const data = await response.json();
```

## 12.2 POST — Create

```jsx
async function createProduct(product) {
  const response = await fetch("http://localhost:5000/api/products", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(product),
  });

  if (!response.ok) {
    throw new Error("Could not create product");
  }

  return response.json();
}

// Example call:
createProduct({ name: "Keyboard", price: 1500 });
```

## 12.3 PUT/PATCH — Update

```jsx
async function updateProduct(id, changes) {
  const response = await fetch(`http://localhost:5000/api/products/${id}`, {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(changes),
  });

  if (!response.ok) {
    throw new Error("Could not update product");
  }

  return response.json();
}
```

## 12.4 DELETE

```jsx
async function deleteProduct(id) {
  const response = await fetch(`http://localhost:5000/api/products/${id}`, {
    method: "DELETE",
  });

  if (!response.ok) {
    throw new Error("Could not delete product");
  }
}
```

### Important: backend and frontend ports

Example development setup:

```text
React/Vite:  http://localhost:5173
Backend API: http://localhost:5000
```

These are different origins. Your backend may need to configure **CORS** to allow the frontend origin. CORS is configured on the server—not fixed by adding random headers to frontend requests.

Never place private API secrets in frontend code. Anything shipped to the browser can be inspected.

---

# 13. Make API Calls Easier With a Small API Helper

Instead of writing fetch options everywhere, create a reusable helper.

```js
// src/services/api.js
const API_BASE_URL = "http://localhost:5000/api";

export async function apiRequest(path, options = {}) {
  const response = await fetch(`${API_BASE_URL}${path}`, {
    headers: {
      "Content-Type": "application/json",
      ...options.headers,
    },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`API error: ${response.status}`);
  }

  // Some endpoints (e.g. DELETE) may return no body.
  if (response.status === 204) {
    return null;
  }

  return response.json();
}
```

Use it:

```jsx
import { apiRequest } from "../services/api";

const products = await apiRequest("/products");
```

For authentication, send the access token only when needed, and handle token expiration/unauthorized responses appropriately. Do not hard-code credentials.

---

# 14. Search and Filter API Data on the Frontend

You may have a list of products and want to filter it by text.

```jsx
import { useState } from "react";

function ProductSearch({ products }) {
  const [search, setSearch] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <>
      <input
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        placeholder="Search products..."
      />

      {filteredProducts.map((product) => (
        <div key={product.id}>{product.name}</div>
      ))}
    </>
  );
}
```

For large datasets, search/filter/sort/pagination may need to happen on the backend instead.

---

# 15. Forms — Add Data to Your API

Example form with state and validation:

```jsx
import { useState } from "react";

export default function AddProductForm() {
  const [name, setName] = useState("");
  const [price, setPrice] = useState("");
  const [message, setMessage] = useState("");

  async function handleSubmit(event) {
    event.preventDefault(); // prevent browser reload
    setMessage("");

    if (!name.trim() || Number(price) <= 0) {
      setMessage("Enter a name and a valid price.");
      return;
    }

    try {
      const response = await fetch("http://localhost:5000/api/products", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          name: name.trim(),
          price: Number(price),
        }),
      });

      if (!response.ok) {
        throw new Error("Save failed.");
      }

      setMessage("Product added!");
      setName("");
      setPrice("");
    } catch (error) {
      setMessage(error.message);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Product name
        <input value={name} onChange={(e) => setName(e.target.value)} />
      </label>

      <label>
        Price
        <input
          type="number"
          min="0"
          step="0.01"
          value={price}
          onChange={(e) => setPrice(e.target.value)}
        />
      </label>

      <button type="submit">Save Product</button>
      <p>{message}</p>
    </form>
  );
}
```

- `event.preventDefault()` stops the default form reload.
- Validate in the frontend for user experience.
- Always validate again on the backend for security and correctness.

---

# 16. CSS Animations and Transitions

## 16.1 Transition — animate a state/style change

```css
.button {
  background: #2563eb;
  color: white;
  transform: translateY(0);
  transition: background 180ms ease, transform 180ms ease;
}

.button:hover {
  background: #1d4ed8;
  transform: translateY(-2px);
}
```

Transitions are useful for hover, focus, color, opacity, and small movement changes.

## 16.2 Keyframes — repeating or multi-step animation

```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(12px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in {
  animation: fadeIn 400ms ease both;
}
```

Use it:

```jsx
<div className="fade-in">
  <h1>Welcome!</h1>
</div>
```

## 16.3 Animate a menu with a class

```jsx
import { useState } from "react";

function Menu() {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen((value) => !value)}>
        Toggle menu
      </button>

      <div className={`menu ${open ? "menu-open" : ""}`}>
        <a href="#profile">Profile</a>
        <a href="#settings">Settings</a>
      </div>
    </div>
  );
}
```

```css
.menu {
  opacity: 0;
  transform: translateY(-8px);
  pointer-events: none;
  transition: opacity 200ms ease, transform 200ms ease;
}

.menu-open {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}
```

For production menus, also consider keyboard access, focus handling, and whether hidden content should remain in the accessibility tree.

## 16.4 Animate cards

```css
.card {
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgb(0 0 0 / 12%);
}
```

## 16.5 Respect reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### When should you use an animation library?

Start with CSS transitions/keyframes for simple effects. If you need complex sequences, scroll-triggered animation, draggable elements, or orchestrated page transitions, consider a library such as Motion (formerly Framer Motion). Learn the basic CSS approach first.

---

# 17. A Practical Multi-Page Project: Mini Product Catalog

We'll build a small catalog with:
- Home page
- Products page
- About page
- Product cards
- API fetch
- Search
- Loading and error UI
- Card hover animation
- Navigation

## 17.1 Install router

```bash
npm install react-router
```

## 17.2 Folder structure

```text
src/
├── components/
│   ├── Navbar.jsx
│   └── ProductCard.jsx
├── pages/
│   ├── Home.jsx
│   ├── Products.jsx
│   ├── About.jsx
│   └── NotFound.jsx
├── services/
│   └── api.js
├── App.jsx
├── index.css
└── main.jsx
```

## 17.3 `App.jsx`

```jsx
import { BrowserRouter, Routes, Route } from "react-router";
import Navbar from "./components/Navbar";
import Home from "./pages/Home";
import Products from "./pages/Products";
import About from "./pages/About";
import NotFound from "./pages/NotFound";

export default function App() {
  return (
    <BrowserRouter>
      <Navbar />

      <div className="container">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/products" element={<Products />} />
          <Route path="/about" element={<About />} />
          <Route path="*" element={<NotFound />} />
        </Routes>
      </div>
    </BrowserRouter>
  );
}
```

## 17.4 `components/Navbar.jsx`

```jsx
import { Link, NavLink } from "react-router";

export default function Navbar() {
  return (
    <header className="navbar">
      <Link to="/" className="brand">MiniStore</Link>

      <nav>
        <NavLink to="/">Home</NavLink>
        <NavLink to="/products">Products</NavLink>
        <NavLink to="/about">About</NavLink>
      </nav>
    </header>
  );
}
```

`NavLink` can apply an active class to the current link:

```css
nav a.active {
  color: #2563eb;
  font-weight: 700;
}
```

## 17.5 `services/api.js`

```js
const API_BASE_URL = "https://fakestoreapi.com";

export async function getProducts() {
  const response = await fetch(`${API_BASE_URL}/products`);

  if (!response.ok) {
    throw new Error("Failed to load products");
  }

  return response.json();
}
```

## 17.6 `components/ProductCard.jsx`

```jsx
export default function ProductCard({ product }) {
  return (
    <article className="product-card">
      <div className="product-image">
        <img src={product.image} alt={product.title} loading="lazy" />
      </div>

      <h2>{product.title}</h2>
      <p className="price">${product.price.toFixed(2)}</p>
      <p className="description">{product.description}</p>
    </article>
  );
}
```

## 17.7 `pages/Products.jsx`

```jsx
import { useEffect, useState } from "react";
import { getProducts } from "../services/api";
import ProductCard from "../components/ProductCard";

export default function Products() {
  const [products, setProducts] = useState([]);
  const [search, setSearch] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    let ignore = false;

    async function load() {
      try {
        const data = await getProducts();
        if (!ignore) setProducts(data);
      } catch (err) {
        if (!ignore) setError(err.message);
      } finally {
        if (!ignore) setLoading(false);
      }
    }

    load();

    // Avoid updating state if this component is gone.
    return () => {
      ignore = true;
    };
  }, []);

  const filteredProducts = products.filter((product) =>
    product.title.toLowerCase().includes(search.toLowerCase())
  );

  if (loading) return <p>Loading products...</p>;
  if (error) return <p className="error">{error}</p>;

  return (
    <section>
      <h1>Products</h1>

      <input
        className="search"
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        placeholder="Search products..."
      />

      {filteredProducts.length === 0 ? (
        <p>No products found.</p>
      ) : (
        <div className="product-grid">
          {filteredProducts.map((product) => (
            <ProductCard key={product.id} product={product} />
          ))}
        </div>
      )}
    </section>
  );
}
```

## 17.8 `pages/Home.jsx`

```jsx
import { Link } from "react-router";

export default function Home() {
  return (
    <section className="hero">
      <p className="eyebrow">Welcome to MiniStore</p>
      <h1>Find something you like.</h1>
      <p>Explore our demo products and practice React.</p>
      <Link className="button" to="/products">Browse products</Link>
    </section>
  );
}
```

## 17.9 `pages/About.jsx`

```jsx
export default function About() {
  return (
    <section>
      <h1>About MiniStore</h1>
      <p>This demo is built to practice React components, routing, API requests, and CSS.</p>
    </section>
  );
}
```

## 17.10 `pages/NotFound.jsx`

```jsx
import { Link } from "react-router";

export default function NotFound() {
  return (
    <section>
      <h1>404 — Not Found</h1>
      <Link to="/">Return home</Link>
    </section>
  );
}
```

## 17.11 `index.css`

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, Arial, sans-serif;
  background: #f6f7fb;
  color: #202124;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(1100px, 92%);
  margin: 2rem auto;
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem 4%;
  background: white;
  border-bottom: 1px solid #e5e7eb;
}

.brand {
  font-size: 1.3rem;
  font-weight: 800;
}

.navbar nav {
  display: flex;
  gap: 1rem;
}

.navbar nav a {
  color: #5b6472;
}

.navbar nav a.active {
  color: #2563eb;
  font-weight: 700;
}

.hero {
  padding: 4rem 2rem;
  background: white;
  border-radius: 1rem;
}

.hero h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  margin: 0.5rem 0;
}

.eyebrow {
  color: #2563eb;
  font-weight: 700;
}

.button {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.8rem 1.1rem;
  border-radius: 0.6rem;
  color: white;
  background: #2563eb;
  transition: transform 180ms ease, background 180ms ease;
}

.button:hover {
  background: #1d4ed8;
  transform: translateY(-2px);
}

.search {
  display: block;
  width: 100%;
  margin: 1rem 0;
  padding: 0.8rem;
  border: 1px solid #d1d5db;
  border-radius: 0.6rem;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 1rem;
}

.product-card {
  padding: 1rem;
  background: white;
  border-radius: 0.8rem;
  box-shadow: 0 2px 10px rgb(0 0 0 / 4%);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 25px rgb(0 0 0 / 10%);
}

.product-image {
  height: 180px;
  display: grid;
  place-items: center;
  background: #fff;
}

.product-image img {
  max-height: 100%;
  max-width: 100%;
  object-fit: contain;
}

.product-card h2 {
  font-size: 1rem;
}

.price {
  font-weight: 800;
  color: #2563eb;
}

.description {
  color: #626b78;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.error {
  padding: 1rem;
  color: #b91c1c;
  background: #fee2e2;
  border-radius: 0.5rem;
}

@media (max-width: 600px) {
  .navbar {
    align-items: flex-start;
    flex-direction: column;
  }

  .navbar nav {
    flex-wrap: wrap;
  }

  .hero {
    padding: 2rem 1rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Run it:

```bash
npm run dev
```

Visit:
- `/` — Home
- `/products` — API product list
- `/about` — About
- `/anything-else` — 404 page

---

# 18. Common Beginner Mistakes

### 1. Updating state directly

```jsx
// Incorrect
items.push(newItem);

// Correct: create a new array
setItems((current) => [...current, newItem]);
```

### 2. Forgetting `key` when rendering lists

```jsx
items.map((item) => <div key={item.id}>{item.name}</div>)
```

### 3. Fetching without loading or error UI

Always think about:
- What does the user see while loading?
- What if the API is unavailable?
- What if the API returns an empty array?
- What if the request returns an error?

### 4. Using `useEffect` for everything

Use state for interactive data. Use effects for outside-world side effects, such as network requests or subscriptions—not for every derived value.

### 5. Forgetting to check `response.ok`

`fetch()` does not automatically throw for HTTP statuses like 404 or 500.

```jsx
if (!response.ok) {
  throw new Error("Request failed");
}
```

### 6. Making every component huge

Split reusable UI into components. A page can coordinate data and state while components display individual pieces.

### 7. Using `href` for internal routes

Use React Router's `<Link to="/products">` for internal navigation. Normal `<a href>` can cause a full page reload.

### 8. Ignoring mobile screens

Test small screen widths. Use flexible widths, Flexbox, Grid, and media queries.

### 9. Putting secrets in React

Frontend code is public to the browser. API keys that must be secret, passwords, and private server credentials belong on a backend—not in React.

---

# 19. React Learning Checklist

## Fundamentals
- [ ] I can create a Vite React project.
- [ ] I understand JSX.
- [ ] I can create and reuse components.
- [ ] I understand props.
- [ ] I can use `useState`.
- [ ] I can respond to events.
- [ ] I can render arrays using `.map()` and keys.
- [ ] I can show conditional UI.

## Pages and design
- [ ] I can create multiple pages with React Router.
- [ ] I can use links and route parameters.
- [ ] I can create a shared layout/navbar.
- [ ] I can style components with CSS.
- [ ] I can use Flexbox and Grid.
- [ ] I can make a layout responsive.
- [ ] I can create CSS transitions and keyframe animations.

## API
- [ ] I can fetch data from an API.
- [ ] I can display loading, error, and empty states.
- [ ] I understand GET, POST, PATCH/PUT, and DELETE.
- [ ] I can submit a form to an API.
- [ ] I can search/filter fetched data.
- [ ] I know what CORS is and why the backend configures it.
- [ ] I do not expose private secrets in frontend code.

---

# 20. Practice Projects (Do These in Order)

### Project 1 — Profile Website
- Home, About, Skills, Contact pages
- Navigation links
- Responsive layout
- Hover transitions

### Project 2 — API Explorer
- Fetch posts/users from a public API
- Loading and error states
- Search
- Detail page with route parameter

### Project 3 — CRUD Dashboard
- List records
- Add form
- Edit form
- Delete button
- Search and filter
- Connect to your own backend

### Project 4 — Authentication UI
- Login and register forms
- Validation and error display
- Protected page UI
- Connect to a backend authentication API
- Understand token/session handling and avoid storing secrets

### Project 5 — Full Stack Mini App
Choose a small real idea (inventory, appointment, task manager):
- React frontend
- Backend REST API
- Database
- CRUD
- Authentication/authorization
- Responsive design
- Loading/error feedback

---

# Quick Mental Model

```text
User clicks / types
       |
       v
React event handler
       |
       v
Update state OR send API request
       |
       v
Server returns data
       |
       v
React state is updated
       |
       v
React renders the updated UI
```

**Keep practicing by building small pieces.** Learn a concept, use it in a small feature, and then combine features into a project. You do not need to memorize every React function; learn what problem each one solves and how to find the documentation when needed.
