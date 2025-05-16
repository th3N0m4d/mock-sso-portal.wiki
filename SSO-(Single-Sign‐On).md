To enable **SSO (Single Sign-On)** in a **React + Vite + TypeScript** project, you’ll typically integrate with an **identity provider (IdP)** such as **Keycloak**, **Auth0**, **Okta**, or **Azure AD**, depending on your enterprise context.

Here’s a **high-level plan**, followed by a **step-by-step guide** using **Keycloak** as the IdP (since you're already using it):

---

## 🧠 **High-Level Architecture**

1. **Frontend (React + Vite):**

   * Handles UI and routes.
   * Uses an auth wrapper to protect private routes.
   * Talks to Keycloak via OAuth2/OpenID Connect.

2. **Keycloak (IdP):**

   * Manages users, roles, and tokens.
   * Issues access/ID tokens.
   * Supports Google/Facebook SSO federation.

3. **API Backend (Optional):**

   * Verifies JWTs (optional for mock project).
   * Authorizes based on user roles.

---

## 🛠️ Step-by-Step: SSO in React + Vite with Keycloak

### 1. **Install Keycloak JS Adapter**

```bash
npm install keycloak-js
```

### 2. **Create a Keycloak Config**

```ts
// src/keycloak.ts
import Keycloak from "keycloak-js";

const keycloak = new Keycloak({
  url: "http://localhost:8080/auth", // Keycloak base URL
  realm: "your-realm",
  clientId: "your-client-id",
});

export default keycloak;
```

### 3. **Initialize Keycloak on App Load**

```ts
// src/main.tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import keycloak from './keycloak';

keycloak.init({ onLoad: 'login-required' }).then((authenticated) => {
  if (authenticated) {
    ReactDOM.createRoot(document.getElementById('root')!).render(<App />);
  } else {
    keycloak.login(); // fallback
  }
});
```

### 4. **Protect Routes via Role Checks**

```ts
// src/components/ProtectedRoute.tsx
import { Navigate } from 'react-router-dom';
import keycloak from '../keycloak';

const ProtectedRoute = ({ children, roles }: { children: JSX.Element; roles?: string[] }) => {
  const isLoggedIn = keycloak.authenticated;

  if (!isLoggedIn) return <Navigate to="/unauthorized" />;

  if (roles && !roles.some(role => keycloak.hasRealmRole(role))) {
    return <Navigate to="/forbidden" />;
  }

  return children;
};

export default ProtectedRoute;
```

### 5. **Use It in Your Routing**

```tsx
// src/App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import ProtectedRoute from './components/ProtectedRoute';
import Dashboard from './pages/Dashboard';
import AdminPanel from './pages/AdminPanel';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
        <Route path="/admin" element={<ProtectedRoute roles={['admin']}><AdminPanel /></ProtectedRoute>} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## 🔗 Enable Google/Facebook SSO in Keycloak

1. In Keycloak Admin Console:

   * Go to your realm → **Identity Providers**
   * Choose **Google** or **Facebook**
   * Enter the **Client ID/Secret**
   * Set `Redirect URI` to:

     ```
     http://localhost:8080/auth/realms/<realm>/broker/<provider>/endpoint
     ```
   * Save, test, and verify it appears on login screen.

---

## ✅ Bonus: Role-Based UI

```ts
const isAdmin = keycloak.hasRealmRole("admin");

{isAdmin && <button onClick={deleteUser}>Delete User</button>}
```

---

## 📦 Extras You Can Showcase

* ✅ Lazy loading + route guards
* ✅ Type-safe `useKeycloak()` hook
* ✅ CI/CD pipeline with auth tests
* ✅ Theming the Keycloak login page (branding)
* ✅ Offline token refresh / silent reauth
* ✅ Local + social login on same screen

---

## 🔁 Next Steps

Want help with:

* Dockerizing Keycloak for local testing?
* Integrating Auth0 instead of Keycloak?
* CI/CD pipeline example?
* Role-based unit tests?

Let me know what you'd like to tackle next.
