

```bash
docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:24.0.1 \
  start-dev
```

This will expose Keycloak at:
📍 `http://localhost:8080`

* Admin console: `http://localhost:8080/admin`
* Auth server (used by your app): `http://localhost:8080/auth`

  > In newer versions of Keycloak, the `/auth` part is optional and has been deprecated. So the full URL might just be `http://localhost:8080/realms/<your-realm>`. Adjust accordingly based on the version.

You can now go to the admin panel, create a realm, client, and configure SSO.