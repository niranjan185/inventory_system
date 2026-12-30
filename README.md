# Inventory management system

A React dashboard and Spring Boot API for managing products, recording inventory movements and reviewing low-stock events. The backend also provides alerts, notifications and password recovery.

## Explore the implementation

- [API controllers](inventory-backend/src/main/java/com/inventory/inventory_system/controller) handle products, movements, alerts and account operations.
- [Frontend source](inventory-frontend/src) contains the React interface.
- [API reference](inventory-backend/API_DOCUMENTATION_UPDATED.md) and [email setup](inventory-backend/EMAIL_SETUP_GUIDE.md) cover the backend integrations.

## Local setup

Use Java 17, Maven, MySQL, Node.js and npm. Prepare a dedicated development database. Review `inventory-backend/src/main/resources/application.properties` and override the datasource URL, username, password and JWT secret with local values. Keep real credentials outside Git.

From the repository root, start the API.

```sh
cd inventory-backend
mvn spring-boot:run
```

In a second terminal, start the client.

```sh
cd inventory-frontend
npm install
npm run dev
```

Open the URL printed by Vite. Check that the client targets your local API before signing in. Use a test product to compare a stock movement with the resulting inventory level.
