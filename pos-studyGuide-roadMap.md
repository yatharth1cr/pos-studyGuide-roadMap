# OCC POS (Oru Cutting Cafe Point of Sale) — Interview Roadmap & Study Guide

This document is a comprehensive study guide and interview preparation document tailored specifically to the technologies, design choices, and business logic implemented in the **OCC POS** system. Every concept is explained in clear, simple language with real examples directly from the codebase.

---

# 1. Project Overview

### What is OCC POS?
OCC POS is an enterprise-grade, cloud-native Point of Sale (POS) system designed for busy restaurants (like Oru Cutting Cafe). It replaces slow, manual restaurant workflows (like paper-based ordering and waiters running back and forth) with an instant, digital self-ordering and production queue system.

### Why was it built?
Traditional restaurant systems have massive issues:
1. **High Labor Costs:** Servers spend too much time taking orders instead of serving food.
2. **Kitchen Delay & Errors:** Waiters write down orders wrong, or take too long to hand tickets to the kitchen, causing cold food and angry customers.
3. **Slow Table Turnover:** Checking out customers and settling cash takes too long, slowing down seating capacity during rush hour.
4. **Rigid Systems:** Proprietary POS terminals are expensive, hard to update, and cannot be managed remotely.

**The Solution:**
A mobile-first system where customers scan a table QR code and self-order directly from their phone browser. The order instantly flashes on the **Kitchen Display System (KDS)** and floor **Captain Dashboards** in real-time.

```
[Customer Scans QR] ──> [Browses Menu / Self-Orders] 
                            │ (via WebSockets / REST API)
                            ▼
[Kitchen KDS Panel] <── [Socket.IO Hub] ──> [Captain Floor Panel]
(Real-time Tickets)                           (Table Map & Billing)
```

### The Tech Stack Selection (The "Why")
* **Next.js 16 & React 19:** Combines Server-Side Rendering (SSR) for fast initial menu loading (ideal for customers on poor mobile networks) with highly interactive Client Components for cart state.
* **MongoDB Atlas (Database-per-Restaurant Multi-Tenancy):** We use a strict database-per-tenant isolation strategy. Each restaurant gets a dedicated database (`tenant_<restaurant_name>`). This ensures absolute data security and compliance (no restaurant can access another's sales).
* **Socket.IO:** Powers two-way communication between customers, floor captains, and chefs. When a customer orders or calls for a waiter, the alert is sent in less than 100ms.
* **Zustand:** An ultra-lightweight, zero-boilerplate frontend state manager to track shopping cart items and customer table sessions.
* **AWS EC2, S3, & CloudFront:** Deployed on virtual servers (EC2) behind an Nginx reverse proxy, static media stored in S3, and cached globally on CloudFront to keep load times under 1 second.

---

# 2. React

### React Core Concepts
* **JSX:** A syntax extension that allows us to write HTML-like structures inside JavaScript. Under the hood, Babel compiles JSX to `React.createElement()` calls.
* **Functional Components:** JavaScript functions that accept `props` and return JSX. They are stateless by nature unless integrated with React Hooks.
* **Props vs. State:** 
  * `props` are read-only variables passed down from a parent component (like a menu item's name).
  * `state` is a local data store managed *inside* the component that triggers a UI re-render when changed (like the quantity of a cart item).

### Key Hooks Used in OCC POS
* **`useState`:** Manages local state.
  ```tsx
  const [isNoteOpen, setIsNoteOpen] = useState(false);
  ```
* **`useEffect`:** Handles side-effects (e.g., subscribing to socket events, fetching api data, or timing alerts).
  ```tsx
  useEffect(() => {
    socket.on('order_updated', handleOrderUpdate);
    return () => { socket.off('order_updated', handleOrderUpdate); }; // Cleanup to prevent memory leaks
  }, [socket]);
  ```
* **`useMemo`:** Caches (memoizes) the *result* of a heavy calculation so it isn't run on every render unless its dependencies change.
  * *Project Example:* Recalculating order subtotals and tax rates.
  ```tsx
  const taxAmount = useMemo(() => {
    return cartItems.reduce((sum, item) => sum + (item.price * item.quantity), 0) * (taxPercent / 100);
  }, [cartItems, taxPercent]);
  ```
* **`useCallback`:** Caches the *function definition itself* to prevent child components from unnecessarily re-rendering when parent state updates.
  ```tsx
  const handleItemSelect = useCallback((item: MenuItem) => {
    addToCart(item, [], 1);
  }, [addToCart]);
  ```
* **`useRef`:** References a mutable value that does *not* trigger a re-render when changed, or accesses raw DOM nodes directly.
  * *Project Example:* Managing audio buzzer elements on the Captain's panel.
  ```tsx
  const buzzerAudioRef = useRef<HTMLAudioElement | null>(null);
  const playBuzzer = () => { buzzerAudioRef.current?.play(); };
  ```

### Advanced Optimization
* **Virtual DOM & Reconciliation:** React maintains a lightweight copy of the real DOM (Virtual DOM). When state changes, React builds a new virtual representation, compares it with the old one (Reconciliation / Diffing Algorithm), and applies only the absolute minimum required changes to the real DOM, boosting speed.
* **Avoiding Re-renders:** 
  * Use **Zustand selectors** to retrieve only the specific fields needed by a component.
  * Wrap components in `React.memo` if they render identical outputs with identical props.
  * Prevent **State Lifting** if state is only needed in a single subtree; instead, co-locate state.

---

# 3. Next.js (App Router)

OCC POS leverages **Next.js 16** with the App Router model.

### Key File System Routing Concepts
* **Layouts (`layout.tsx`):** Wraps sibling and nested pages. They preserve state and do not re-render on navigation (e.g., the top navigation bar or POS sidebar).
* **Nested Layouts:** Creating sub-layouts (like `/admin/layout.tsx` for admin-only sidebar maps, nested inside `/layout.tsx` global HTML structure).
* **Loading (`loading.tsx`):** Automatically renders a skeleton loader while page data loads.
* **Error (`error.tsx`):** Acts as a React Error Boundary that displays a user-friendly error fallback if a nested route fails.

### Server vs. Client Components
By default in App Router, all components are **Server Components (RSC)**.

| Server Components (Default) | Client Components (`"use client"`) |
| :--- | :--- |
| Rendered entirely on the server. | Rendered on the server, then hydrated (made interactive) in the browser. |
| Zero JavaScript sent to the client browser (smaller bundle sizes). | Sends JavaScript to client for event handlers and browser APIs. |
| Can query databases directly (Mongoose / MongoDB) securely. | Must fetch databases via REST APIs or Server Actions. |
| *Example:* Loading the restaurant menu catalog. | *Example:* Cart quantity counters, Socket connection handlers. |

### Rendering Strategies
* **SSR (Server-Side Rendering):** Next.js generates HTML on the server for *every* incoming request. We use SSR for ordering flows and menus so inventory, item availability, and current pricing are instantly correct.
* **CSR (Client-Side Rendering):** Traditional React app behavior. Next.js serves a blank shell and client JS builds the layout. Used for dashboards.
* **SSG (Static Site Generation):** Generates static HTML files at build-time. Fast, but bad for dynamic inventories.
* **ISR (Incremental Static Regeneration):** Updates static pages in the background after *N* seconds.

### Next.js Middleware (`src/middleware.ts`)
Middleware runs at the edge *before* a request completes. In OCC POS, our middleware intercepts staff panels (`/admin`, `/captain`, `/kitchen`) to:
1. Extract the `token` cookie.
2. Verify it using standard Web-Crypto libraries (`jose` is used instead of `jsonwebtoken` because standard Node modules aren't supported in edge middleware).
3. Confirm the user's role matches the requested route path (Role-Based Access Control).
4. Inject tenant routing headers (`x-tenant-db`, `x-restaurant-id`) downstream.
```typescript
// From src/middleware.ts
const secret = new TextEncoder().encode(env.JWT_SECRET);
const { payload } = await jose.jwtVerify(token, secret);
const requestHeaders = new Headers(request.headers);
requestHeaders.set('x-tenant-db', payload.tenantDb as string);
return NextResponse.next({ request: { headers: requestHeaders } });
```

---

# 4. TypeScript

We use strict mode TypeScript to catch bugs at compile-time instead of crash errors in production.

### Essential Types
* **Interfaces:** Defines the structure of an object. Highly extendable through declaration merging.
  ```typescript
  interface CartItem {
    menuItemId: string;
    name: string;
    price: number;
    quantity: number;
  }
  ```
* **Types:** Excellent for union types or aliases.
  ```typescript
  type OrderStatus = 'DRAFT' | 'CONFIRMED' | 'PREPARING' | 'READY' | 'SERVED' | 'COMPLETED' | 'CANCELLED';
  ```
* **Enums:** Groups named constants.
  ```typescript
  enum UserRole {
    ADMIN = 'ADMIN',
    CAPTAIN = 'CAPTAIN',
    KITCHEN = 'KITCHEN'
  }
  ```
* **Generics (`<T>`):** Allows writing reusable functions/classes that work with dynamic types.
  ```typescript
  interface ApiResponse<T> {
    success: boolean;
    data: T;
    error?: string;
  }
  ```
* **Unknown vs. Any vs. Never:**
  * `any` disables all type safety checks (should be avoided).
  * `unknown` requires type checking (e.g., `typeof val === "string"`) before performing operations, making it type-safe.
  * `never` represents values that can never occur (e.g., functions that throw runtime errors or exhaustive checks in switch cases).

---

# 5. JavaScript (Advanced)

### Execution Context & Call Stack
JavaScript is a single-threaded language. When JS code runs, it creates an **Execution Context**. The **Call Stack** works on a LIFO (Last In, First Out) basis to keep track of which function is currently executing.

### The Event Loop (Microtasks vs. Macrotasks)
Async actions are pushed out of the call stack to the browser/Node APIs. Once resolved, they enter queues:
1. **Microtasks (Highest Priority):** Promises (`.then`, `await`) and `MutationObserver`.
2. **Macrotasks (Lower Priority):** `setTimeout`, `setInterval`, network I/O, user clicks.
*The Event Loop executes all microtasks completely before executing the next macrotask.*

```
[ Call Stack ]  <─── (Pushes resolved items) ───┐
      │                                         │
      ▼ (Async operations)                      │  [ Event Loop ]
   [ APIs ]                                     │
      │                                         │
      ▼                                         │
 [ Microtask Queue (Promises) ] ── (Priority) ──┤
 [ Macrotask Queue (setTimeout) ] ──────────────┘
```

### Closures
A closure is the combination of a function bundled together with references to its surrounding state (the lexical environment). It allows an inner function to access variables of its outer function even after the outer function has returned.

### Debouncing vs. Throttling
* **Debouncing:** Delays execution of a function until *N* milliseconds of inactivity have passed (e.g., waiting for a user to stop typing inside the menu search bar before executing an API call).
* **Throttling:** Limits the execution of a function to once every *N* milliseconds (e.g., updating the scroll position of the KDS active orders list).

### Garbage Collection & Memory Leaks
JavaScript automatically manages memory using the **Mark-and-Sweep** garbage collection algorithm. A memory leak occurs when variables or connections remain referenced in memory when no longer needed.
* *POS Example:* Forgetting to close Socket.IO listener callbacks (`socket.off`) in React components, keeping components alive in memory.

---

# 6. Node.js

### Architecture
Node.js uses a single-threaded event loop but leverages **libuv** (written in C++) under the hood. Libuv maintains a thread pool (typically 4 threads) to run blocking operations like File System I/O, database access, and cryptographic operations asynchronously without freezing JavaScript execution.

### Streams vs. Buffers
* **Buffer:** A temporary holding space in memory for raw binary data.
* **Stream:** Processes data in small, continuous chunks sequentially instead of loading an entire file into memory.
  * *POS Example:* Streaming spreadsheet exports of menu items directly to the client browser to prevent server memory exhaustion.

### Scaling Node: Worker Threads vs. Cluster Module
* **Worker Threads:** Runs CPU-intensive tasks on separate threads in the *same* Node process (sharing memory).
* **Cluster Module:** Spawns duplicate Node.js processes (one per CPU core) that share the same network port.
  * *OCC POS usage:* We use **PM2** in cluster mode to automatically load-balance Next.js instances across all cores of our AWS EC2 virtual machine.

---

# 7. Express.js / API Routes

In OCC POS, Next.js API Routes (`/src/app/api/...`) take the place of Express.js.

### Request Lifecycle
```
[Client Request] 
      │
      ▼
[Nginx Reverse Proxy] (SSL decryption & Rate Limiter)
      │
      ▼
[Next.js Edge Middleware] (JWT auth cookie check)
      │
      ▼
[withErrorHandler Wrapper] (Dynamic tenant database connection builder)
      │
      ▼
[API Route Handler] (Extracts request payload)
      │
      ▼
[Service Layer] (Enforces pricing & inventory calculations)
      │
      ▼
[Repository Layer] (Queries isolated tenant DB)
      │
      ▼
[MongoDB Atlas Database]
```

### REST Principles
1. **Stateless:** Every HTTP request contains all context needed by the server; no session state is kept on the server.
2. **Client-Server Separation:** Decoupled interfaces.
3. **Uniform Interface:** Standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`).
4. **Idempotency:** A request can be made multiple times without changing the state of the resource after the first call (e.g., `PUT` and `DELETE` are naturally idempotent, `POST` is not).

### Common HTTP Status Codes
* **`200 OK`**: Successful operation.
* **`201 Created`**: Resource created successfully (e.g., order placed).
* **`400 Bad Request`**: Validation error (e.g., out-of-stock items).
* **`401 Unauthorized`**: Authentication missing or expired.
* **`403 Forbidden`**: Role mismatch (e.g., Captain attempting to enter Super Admin routes).
* **`404 Not Found`**: Resource does not exist.
* **`409 Conflict`**: State mismatch (e.g., optimistic lock failure on double-order updates).
* **`500 Internal Server Error`**: Unexpected backend failure.

---

# 8. Authentication

### Stateless JWT (JSON Web Tokens)
Authentication for staff uses signed JSON Web Tokens. Inside the cookie, we save:
* `userId`: Unique database ID of the user.
* `role`: Staff role (`ADMIN`, `CAPTAIN`, `KITCHEN`).
* `tenantDb`: Sanitized database name (`tenant_occ_koramangala`).

### Session Protection (The "Why")
To protect against **Cross-Site Scripting (XSS)** and **Cross-Site Request Forgery (CSRF)**:
* JWTs are served inside **HttpOnly** cookies, meaning client-side JavaScript cannot read the token (stopping hackers from stealing session keys).
* **SameSite=Strict** is enforced, telling the browser to never attach the auth cookie to external or third-party website requests.
* **Secure** flag is set, ensuring cookies are only sent over encrypted HTTPS connections.

### Password Security
Passwords are never saved as raw text. We use **`bcryptjs`** with **10 salt rounds** to hash the passwords. Salt adds random data to the password before hashing, rendering lookup table attacks (Rainbow Tables) useless.

---

# 9. MongoDB

### NoSQL Document-based Database
Why MongoDB over PostgreSQL for a POS?
1. **Flexible Customizations:** Menu items have highly dynamic custom choices (e.g., "Add Cheese", "Less Sugar", "Veg vs. Non-Veg"). Storing this structure in SQL would require a spiderweb of joins (`menu_items`, `options`, `modifiers`, `option_groups`). In MongoDB, these are easily stored as embedded arrays (subdocuments) inside the `MenuItem` document.
2. **Read Velocity:** Reading the menu catalog requires zero joins, leading to sub-millisecond query responses.

### Schema Design: Embedding vs. Referencing
* **Embedding (Denormalization):** Placing related data inside the parent document. 
  * *Project Example:* Customization options inside `MenuItem` because options are closely coupled to the item and updated together.
* **Referencing (Normalization):** Referencing other documents by their `ObjectId`.
  * *Project Example:* Referencing `CategoryId` in `MenuItem` because categories are independent concepts managed separately.

### Indexes & Performance
Without indexes, MongoDB performs a **COLLSCAN** (Collection Scan), reading every document to find a match. We build compound indexes to enable fast **IXSCAN** (Index Scans):
* `{ restaurantId: 1, status: 1 }` in the Order collection, which speeds up KDS retrievals.
* `{ restaurantId: 1, tableId: 1, sessionId: 1 }` in the Order collection to validate customer session requests in under 5ms.

### ACID Transactions
We use MongoDB multi-document transactions when completing an order to ensure consistency:
1. Update order status to `COMPLETED`.
2. Deduct quantities from inventory.
3. Release the table to `AVAILABLE`.
*If any of these operations fail, the database rolls back all three actions to prevent mismatched states.*

---

# 10. Mongoose

Mongoose is an Object Document Mapper (ODM) that provides schema validation and queries for MongoDB.

### Schema to Model
* **Schema:** Defines structure, rules, and validators.
* **Model:** Wraps the schema to execute database queries (`find`, `create`).

### Advanced Mongoose Tricks
* **Populate:** Resolves Referenced ObjectIds into full documents.
  ```typescript
  Order.findOne({ _id: orderId }).populate('tableId', 'tableNumber');
  ```
* **Virtuals:** Dynamic properties that are calculated on the fly and are *not* stored in the database.
  ```typescript
  userSchema.virtual('isAdmin').get(function() {
    return this.role === 'ADMIN';
  });
  ```
* **Mongoose Hooks (Middleware):** Runs functions before (`pre`) or after (`post`) operations.
  ```typescript
  userSchema.pre('save', async function(next) {
    if (this.isModified('password')) {
      this.password = await bcrypt.hash(this.password, 10);
    }
    next();
  });
  ```
* **`.lean()` Optimization:**
  By default, Mongoose returns massive documents full of internal change tracking, methods, and getters. Adding `.lean()` returns raw, plain JavaScript objects, improving query execution speeds by 5x and cutting RAM usage.
  ```typescript
  // Read-only menu items route
  const menuItems = await MenuItem.find({ isAvailable: true }).lean();
  ```

---

# 11. REST APIs

### Idempotency Key Implementation
In online systems, a customer might click the "Order Now" button multiple times due to a laggy connection. To prevent charging the customer twice or placing double kitchen tickets, we use an **idempotency key**:
1. The frontend generates a unique UUID for the order.
2. The payload is sent as `idempotencyKey`.
3. The `OrderService` queries the database for existing orders with that key.
4. If found, it skips order creation and simply returns the original order receipt.
```typescript
// From src/services/order.service.ts
if (data.idempotencyKey) {
  const existingOrder = await OrderRepository.find(connection, { idempotencyKey: data.idempotencyKey });
  if (existingOrder.length > 0) {
    return existingOrder[0]; // Avoid duplicate write, return original
  }
}
```

### Standard API Structuring
* **Filtering & Sorting:** `GET /api/orders?status=PREPARING&sort=-createdAt`
* **Pagination:** Sending limits and offsets:
  ```typescript
  const skip = (page - 1) * limit;
  const items = await Order.find().skip(skip).limit(limit);
  ```

---

# 12. Real-Time Communication

We use **Socket.IO v4** to power the live dashboard updates.

### Namespaces vs. Rooms
* **Namespace:** Creating separate socket endpoints. We run a single root namespace.
* **Rooms:** Logical channels that sockets can join or leave. We segment connections dynamically:
  * Staff members join `restaurant_[restaurantId]_[role]` (e.g., `restaurant_koramangala_kitchen`).
  * Customers join `order_[orderId]` to get status changes.

### Scaling WebSockets: The Redis Adapter
WebSockets maintain a persistent TCP connection between a client and a specific server instance. If we scale out to multiple EC2 nodes or run multiple PM2 processes:
1. Customer connects to Server Instance A.
2. Kitchen connects to Server Instance B.
3. Customer places an order on Server A.
*How does Server B know to notify the kitchen?*

We use the **Socket.IO Redis Adapter**. When Server A receives an event, it publishes it to Redis. Redis broadcasts the event to all other server instances, ensuring Server B pushes the kitchen ticket to the connected chef.

```
[ Customer ] ──> [ Server Instance A ] ──── (Pub) ───┐
                                                     ▼
                                              [ Redis Server ] (Pub/Sub)
                                                     │
                                                     ▼
[ Kitchen  ] <── [ Server Instance B ] ──── (Sub) ───┘
```

---

# 13. QR Ordering Architecture

### QR Provisioning Flow
Instead of hardcoding dynamic links into table plates, the system generates secure, signed table mappings:
1. Admin generates a table in the database. Mongoose sets a unique cryptographically signed table UUID token (`qrCodeToken`).
2. The table QR code contains the URL: `https://occpos.com/table/session?token=XYZ`.
3. When scanned, the backend validates `token` and checks the database:
   * If table status is `AVAILABLE`, it generates a new table session and creates a temporary `accessToken` stored in the customer's browser.
   * If the table status is `OCCUPIED` (already eating), it permits joining the active session, allowing diners to add items to a shared cart.
   * If the status is `CLEANING` or `RESERVED`, access is blocked.

---

# 14. POS Business Logic

### Order States Lifecycle
```
[DRAFT] ──> [CONFIRMED] ──> [PREPARING] ──> [READY] ──> [SERVED] ──> [COMPLETED]
```
1. **DRAFT:** Cart items selected, unpaid.
2. **CONFIRMED:** Order accepted by staff or paid.
3. **PREPARING:** Food is cooking in the kitchen.
4. **READY:** Chef hits "Complete" on KDS. Sends WebSocket alert.
5. **SERVED:** Captain delivers food to the table.
6. **COMPLETED:** Bill settled, table released.

### Stock Allocation Control
To prevent two customers from ordering the same remaining mutton biryani at the same time:
* When a customer places an order, we check stock availability.
* The stock quantity is decremented immediately.
* If the order is cancelled, stock is replenished.

---

# 15. Database Design

### Normalized vs. Denormalized
We normalize most database structures to maintain relational safety:
* A `User` holds a `restaurantId` reference.
* A `MenuItem` holds a `categoryId` reference.

**However, we explicitly denormalize `receiptSnapshot` inside the Order model.**
* *Why?* If the restaurant updates the name of "Chicken Tikka" to "Spicy Chicken Tikka" or edits its price, or changes the GST rate from 5% to 18%, past orders should *never* change. We copy a static snapshot of the items, prices, and tax rates at the exact millisecond of purchase.

### Soft Deletes
We never run raw `deleteOne` or `deleteMany` commands on operational data. We use a soft-delete pattern by adding `isArchived: true` to models. This preserves audits, sales analytics, and ledger integrity.

---

# 16. State Management (Zustand)

### Why Zustand?
1. **Zero Boilerplate:** No actions, dispatchers, reducers, or wrappers required like Redux.
2. **Small Bundle Size:** Weighs under 1KB compared to Redux Toolkit (~30KB).
3. **Persistent Middleware:** Keeps state after refresh.
   ```typescript
   export const useStore = create<StoreState>()(
     persist(
       (set, get) => ({
         cart: [],
         addToCart: (item, selectedCustomizations, quantity) => { ... }
       }),
       { name: 'occ-pos-store' } // Saved in LocalStorage
     )
   );
   ```

### Performance Optimization: Selectors
Without selectors, every component reading the store updates on *any* store change. We use selectors to read only the sub-state needed:
```tsx
// This component only re-renders when cart length changes!
const cartLength = useStore((state) => state.cart.length);
```

---

# 17. API Design

We decouple execution using a layered software architecture:

```
[ API Controllers ] ──> [ Service Layer ] ──> [ Repositories ] ──> [ Mongoose Schema ]
```
1. **API Router / Controller (`src/app/api/...`):** Standardizes HTTP requests, checks validation schemas (Zod), and handles errors.
2. **Service Layer (`src/services/...`):** Implements core business logic, pricing summaries, and state machine controls.
3. **Repository Layer (`src/repositories/...`):** Decouples database calls from business logic. Makes it easy to change databases without rewriting services.

---

# 18. System Design

```
                     ┌───────────────────┐
                     │  Client Browser   │
                     └─────────┬─────────┘
                               │ (HTTPS)
                               ▼
                     ┌───────────────────┐
                     │  Route 53 (DNS)   │
                     └─────────┬─────────┘
                               │
                               ▼
                     ┌───────────────────┐
                     │ CloudFront (CDN)  │
                     └─────────┬─────────┘
                               │
            ┌──────────────────┴──────────────────┐
            ▼ (Static Assets Cache)               ▼ (Dynamic API Calls)
     ┌──────────────┐                       ┌──────────────┐
     │  S3 Bucket   │                       │ Nginx Proxy  │
     └──────────────┘                       └──────┬───────┘
                                                   │ (Port 3000)
                                                   ▼
                                            ┌──────────────┐
                                            │ PM2 Cluster  │
                                            └──────┬───────┘
                                                   │
                                    ┌──────────────┴──────────────┐
                                    ▼                             ▼
                           ┌────────────────┐             ┌──────────────┐
                           │ MongoDB Atlas  │             │ ElastiCache  │
                           │  (Data Tier)   │             │   (Redis)    │
                           └────────────────┘             └──────────────┘
```

* **Horizontal Scaling:** Adding more EC2 server instances behind an AWS Application Load Balancer (ALB).
* **Vertical Scaling:** Upgrading server hardware resources (CPU, RAM).
* **CDN (CloudFront):** Serves cached, static frontend code and images directly from edge locations close to the user, saving server CPU bandwidth.

---

# 19. AWS (Amazon Web Services)

* **EC2 (Elastic Compute Cloud):** Virtual machines running Linux where we run our Node.js app server.
* **S3 (Simple Storage Service):** Houses menu item images.
* **CloudFront:** Global Content Delivery Network caching S3 assets.
* **Route 53:** Resolves the restaurant domains.
* **NGINX:** Set up as a reverse proxy on the EC2 machine. It routes external port 80/443 traffic internally to the Next.js process running on port 3000, handles SSL verification (Let's Encrypt), and caps rate limits.

---

# 20. DevOps & Pipelines

### CI/CD Deployment Flow (AWS CodePipeline)
1. **GitHub Trigger:** Developer pushes to the `main` branch.
2. **AWS CodeBuild:** Installs dependencies (`npm ci`), runs type checks (`npm run typecheck`), and compiles a production standalone bundle.
3. **AWS CodeDeploy:** Pulls the built ZIP bundle onto the EC2 host.
4. **PM2 Process Reload:** Runs a deployment script (`scripts/start.sh`) executing `pm2 reload ecosystem.config.js` for a zero-downtime release.

### Ecosystem File (`ecosystem.config.js`)
Enables PM2 clustering.
```javascript
module.exports = {
  apps: [{
    name: 'occ-pos',
    script: '.next/standalone/server.js', // Built standalone build target
    instances: 'max', // Spawns server threads to match active CPU core count
    exec_mode: 'cluster', // Enables clustering mode
    env: { NODE_ENV: 'production' }
  }]
};
```

---

# 21. Security

* **XSS Protection:** Escape inputs and store session details in HttpOnly cookies, rendering scripts unable to access credentials.
* **CSRF Mitigation:** Cookie security parameters set to `SameSite=Strict`.
* **NoSQL Injection:** Avoid using raw object filters (like `req.body.username`) inside database requests. Mongoose schemas force parameter type-casting, which neutralizes MongoDB query operator injections (e.g., passing `{ "$gt": "" }` to bypass login checks).
* **Helmet:** Adds HTTP response headers that restrict iframe embeddings (preventing clickjacking) and configure content security rules.

---

# 22. Performance Optimization

* **Standalone Next.js Bundles:**
  Setting `output: 'standalone'` in `next.config.ts` causes Next.js to pack only the files absolutely needed for production execution, cutting bundle sizes from over 1GB to under 60MB.
* **Image Compression Pipeline:**
  The admin upload API validates binary signature magic bytes, strips metadata, uses **`Sharp`** to resize images to a maximum width of 800px, converts files to `.webp` format, and uploads them to AWS S3.
* **Database Optimization:**
  We use Mongoose compound indexes, lean queries, and connection pool sizing defaults (`maxPoolSize=50`) to keep response times down.

---

# 23. Testing

* **Unit Tests (Jest):** Tests isolated logical calculations (e.g., pricing calculations).
* **Integration Tests (React Testing Library):** Tests interface interactions (e.g., adding item to cart and seeing the subtotal update in the UI).
* **API Testing (Postman):** Verifies correct REST API response codes and schema shapes.

---

# 24. AI-Assisted Development

Interviewers often ask how developers work with AI tools. Prepare to explain this professionally:
* **LLM Usage:** Leveraged AI (like Antigravity and ChatGPT) to automate boilerplate code, build initial migration scripts, and write complex regex validators (like database naming sanitization schemas).
* **Verification:** Never push AI-generated code straight to production. Treat AI output as a draft: run type checks (`npm run typecheck`), review database execution plans, and enforce security policies (like validating image uploads for magic bytes).

---

# 25. Behavioral & Project Deep Dive (Most Asked Interview Questions)

### Q1: Can you describe the most challenging bug you encountered and how you fixed it?
> **Answer:** "During multi-tenant testing, we faced a database connection leak. Since we use a database-per-restaurant isolated structure, our API dynamically creates a Mongoose connection whenever a tenant makes a request. 
>
> In high-concurrency environments, Mongoose connection limits on our MongoDB Atlas cluster were quickly exhausted because idle connections stayed open forever.
>
> To fix this, I implemented an **Idle Connection Reaper** in our connection manager (`src/lib/tenant-db.ts`). It runs a background check every minute, checking the `lastUsed` timestamp of connection cache instances. Any connection that remains idle for over 10 minutes is closed and evicted from memory. I also used `.unref()` on the `setInterval` timer so it doesn't block Node.js process termination during script runs."

### Q2: What is an architectural decision you made that you had to change later?
> **Answer:** "Initially, we designed the system using a shared-database multi-tenant structure, separating restaurants using a simple `restaurantId` filter on every query. 
> 
> However, as we targeted enterprise customers, data security requirements became strict; clients demanded absolute assurance that their transaction records were logically isolated. 
> 
> We refactored the backend into a dynamic database-per-restaurant connection router. I built a dynamic Connection Manager that resolves the tenant database name (e.g., `tenant_occ_koramangala`) from incoming JWT tokens or header signatures, and compiles schemas on-demand on the active connection. This shift ensured data security at the database layer while preserving a single codebase."

### Q3: How did you handle bulk uploads of menu items without freezing the server?
> **Answer:** "We built an Excel/CSV menu import utility. Initially, we sent the raw file to our server and parsed it there. During load testing, uploading menus with thousands of items caused server memory spikes and timeouts.
> 
> To solve this, I moved the file parsing logic entirely to the client browser using **SheetJS (`xlsx`)**. The customer's browser handles the CPU-heavy spreadsheet parsing, sending only clean, structured JSON payloads to the `/api/menu-items/bulk-import` route. We also implemented a **Dry Run** mode so users can validate items and catch validation errors (like duplicate slugs) in their browser before committing writes to the database."
