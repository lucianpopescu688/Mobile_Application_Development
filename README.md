# Service Buddy — Vehicle Maintenance Tracker (Android & Spring Boot)

Offline-first mobile application built in **Kotlin** (**MVVM**, **Room** SQLite, **Retrofit**) paired with a **Java / Spring Boot WebSocket** synchronization backend for managing multi-vehicle maintenance schedules and legal document renewals.

## Architecture

- **`native/ServiceBuddy/` — Android Client (`Kotlin`):**
  - **MVVM + Repository Pattern:** `EventViewModel`, `EventsRepository`, Fragment-based navigation (`EventListFragment`, `AddEventFragment`, `EditEventFragment`).
  - **Offline-First Persistence:** Local **Room** database (`AppDatabase`, `MaintenanceEventDao`) ensuring full CRUD support without network connectivity.
  - **REST Synchronization:** **Retrofit** client (`MaintenanceApi`, `RetrofitClient`) syncing local changes when connectivity is restored.
- **`native/Server/demo/` — Real-Time Backend (`Java`, `Spring Boot`):**
  - **WebSocket Broadcasts & REST API:** `WebSocketConfig` and `MyWebSocketHandler` pushing live event updates across connected clients.
- **`idea/README.md`:** Detailed product specification, domain model, and architecture notes.
