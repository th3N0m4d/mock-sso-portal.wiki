

## ✅ Step-by-Step Breakdown (with Commentary)

### **Step 1: Initialize Express with TypeScript**

We set up a basic server using `express`, `dotenv`, and `node-fetch`. TypeScript ensures type safety. This server acts as your backend for login and protected routes.

### **Step 2: Load Environment Variables**

You should define secrets like:

```ini
# .env
KEYCLOAK_CLIENT_ID=vite-frontend
KEYCLOAK_CLIENT_SECRET=your-secret
KEYCLOAK_REALM=vite-demo
KEYCLOAK_BASE_URL=http://localhost:8080
```

This keeps credentials secure and separate from your code.

### **Step 3: Middleware**

* `express.json()` parses incoming JSON.
* `cors()` enables frontend access from Vite (`localhost:5173`). Adjust as needed for prod.

### **Step 4: `/auth/login` Route**

* This route accepts a `username` and `password`, then:

  * Calls Keycloak's token endpoint
  * Sends back the `accessToken` + `refreshToken`
* ✅ **Why use Express here?** It keeps the client blind to `client_secret`, which you should never expose in the frontend.

### **Step 5: Protected Route Example**

* `/me` is a placeholder route that expects an `Authorization: Bearer <token>` header.
* In a real app, you’d verify the token using either:

  * Keycloak's **introspection endpoint**
  * Or locally via **JWT validation** (`jose`, `jsonwebtoken`, etc.)

### **Step 6: Server Listening**

Simple server listener to confirm everything’s running.

---

## 📌 To-Do Next

1. **Create `.env` and fill out credentials**
2. **Install dependencies:**

   ```bash
   cd server
   npm init -y
   npm install express dotenv cors node-fetch
   npm install --save-dev typescript ts-node @types/node @types/express
   ```
3. **Add a `tsconfig.json`** (if you don't have one yet)
4. **Run server with:**

   ```bash
   npx ts-node src/index.ts
   ```

Let me know if you want the next part: token validation + middleware for `/me`.
