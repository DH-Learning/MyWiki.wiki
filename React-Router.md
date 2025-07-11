# What is Routing in React?
Routing in React allows you to create single-page applications (SPA) with multiple views (pages) by mapping URLs to components. Instead of loading a new HTML page, React dynamically swaps components based on the route.

## Why Use React Router?
* SPA Navigation: Allows for seamless transitions between views without full page reloads.

* URL State Representation: You can share URLs for specific views (e.g., /products/12).

* Browser History Management: It uses the HTML5 history API for navigation.

* Nested Routing: Supports complex apps with subroutes.

* Dynamic Routing: Generate routes based on data (like product IDs).

* Code Splitting: Load components lazily with dynamic import().

## Core Concepts in React Router or How to Use it?
### Installation
`npm install react-router-dom`

### Basic Setup
```
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Components Overview
| Component           | Purpose                                |
| ------------------- | -------------------------------------- |
| `BrowserRouter`     | Wraps your app to enable routing.      |
| `Routes`            | A container for `Route`s.              |
| `Route`             | Maps a URL path to a React component.  |
| `Link`              | Navigation without reloading the page. |
| `useNavigate()`     | Programmatic navigation.               |
| `useParams()`       | Get dynamic route parameters.          |
| `useLocation()`     | Get the current location object.       |
| `useSearchParams()` | Read/set query parameters in URL.      |

### How React Routing Works Internally
* React Router uses the History API (pushState, replaceState) to manipulate URLs.

* It watches the URL changes and re-renders the matching component.

* Instead of full-page reloads, it does component swapping based on the current route.

* Keeps track of navigation state in memory and integrates well with browser navigation (back/forward).

## Examples
### Dynamic Routes
`<Route path="/user/:userId" element={<UserProfile />} />`  
Inside `UserProfile`
```
import { useParams } from 'react-router-dom';

const UserProfile = () => {
  const { userId } = useParams();
  return <div>User ID: {userId}</div>;
};
```
### Nested Routes
```
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="settings" element={<Settings />} />
  <Route path="profile" element={<Profile />} />
</Route>
```
In `Dashboard.jsx:`
```
import { Outlet } from 'react-router-dom';

function Dashboard() {
  return (
    <>
      <h1>Dashboard</h1>
      <Outlet /> {/* Renders nested route */}
    </>
  );
}
```

### Programmatic Navigation
```
import { useNavigate } from 'react-router-dom';

const Login = () => {
  const navigate = useNavigate();

  const handleLogin = () => {
    // ...login logic
    navigate('/dashboard');
  };

  return <button onClick={handleLogin}>Login</button>;
};
```

### Route Protection (Authentication)
```
const ProtectedRoute = ({ children }) => {
  const isAuthenticated = // check auth state
  return isAuthenticated ? children : <Navigate to="/login" />;
};
```
Usage:
`<Route path="/admin" element={<ProtectedRoute><Admin /></ProtectedRoute>} />`  

### Query Parameters
```
const [searchParams, setSearchParams] = useSearchParams();
const filter = searchParams.get("filter");

setSearchParams({ filter: 'active' });
```
### 404 Not Found Page
`<Route path="*" element={<NotFound />} />`  

## Tips and Best Practices
* Keep routes modular (create a routes.js config if large app).
* Use useNavigate for redirects after form submits or logic.
* Lazy-load routes using React.lazy() and <Suspense>.
* Use nested routing wisely to manage layout hierarchies.

# What is createBrowserRouter?
It's a function from react-router-dom that lets you define your routes as objects, with support for:
* Loaders (fetch data before rendering)
* Actions (handle form submissions)
* Error elements (route-level error handling)