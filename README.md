# 🍕 Food Express — Client-Server Food Ordering System

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white) ![TCP](https://img.shields.io/badge/TCP-Port%205000-2563eb) ![Swing](https://img.shields.io/badge/GUI-Java%20Swing-ea580c) ![Platform](https://img.shields.io/badge/Platform-Windows-0078D4)

**Good food. Great mood.**

A Computer Networks mini project demonstrating a multithreaded Java TCP client-server application with a Swing desktop interface, JDBC and MySQL. Customers can browse food, place orders, track order status and obtain itemized receipts. Administrators manage the menu, orders, customers and sales analytics.

> [!IMPORTANT]
> **MySQL database connectivity is mandatory.** Cloning this repository alone is not enough. The server computer must have a running MySQL instance, the `food_ordering` schema, a configured database account and MySQL Connector/J. Follow the installation instructions below before launching the application. Remote clients connect to the Java server, not directly to MySQL.

## Zip file of the project
> **[Anand_CN_Project.zip](https://github.com/user-attachments/files/35530591/Anand_CN_Project.zip)


## Contents

- [Features](#features)
- [Architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Installation and database setup](#installation-and-database-setup)
- [Running the application](#running-the-application)
- [Administrator account](#administrator-account)
- [Networking and protocol](#networking-and-protocol)
- [Database design](#database-design)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Security and limitations](#security-and-limitations)

## Features

| Customer | Administrator |
| --- | --- |
| Registration and login | Role-based administrator login |
| Food cards with images and prices | Add food items and categories |
| Live search and dynamic category filters | Update prices and availability |
| Cart quantity controls and removal | View customers and orders |
| Server-calculated checkout | Update order status |
| Itemized receipts, printing and text export | Delivered-order sales statistics |
| Order history and status tracking | Seven-day sales and order status charts |
| Saved light/dark theme | Saved light/dark theme |

Networking features include TCP sockets, independent authenticated client sessions, a multithreaded server, request-response messaging and PowerShell connection monitoring. Orders and item prices are stored in MySQL using JDBC transactions.|

## System architecture

```mermaid
flowchart TD
    C[Customer Java Swing client] <-->|TCP port 5000| S[Multithreaded Java FoodServer]
    A[Admin Java Swing client] <-->|TCP port 5000| S
    S <--> D[JDBC / DAO layer]
    D <--> M[(MySQL food_ordering)]
    P[PowerShell network monitor] -.->|Observes TCP connections| S
```

The three-tier design separates presentation (Swing), application logic (Java server) and data storage (MySQL). The server authenticates users, checks roles and order ownership, validates orders, calculates prices and communicates with the database. Clients never need database credentials.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Java JDK 17 or newer | Compile targeting Java 17 |
| Java Swing / Graphics2D | Desktop GUI and charts |
| TCP / Socket / ServerSocket | Reliable byte-stream communication |
| Java thread pool | Concurrent client handling |
| MySQL Community Server | Persistent relational storage |
| MySQL Connector/J / JDBC | Database connectivity |
| PBKDF2 | Salted password hashing |
| Java Preferences | Local theme preference |
| VS Code | Development environment |
| PowerShell | TCP connection monitoring |
| Git / GitHub | Version control |

## Project structure

```text
FoodOrderingSystem/
├── src/
│   ├── client/
│   │   ├── FoodClient.java
│   │   ├── ServerConnection.java
│   │   ├── LoginPage.java
│   │   ├── RegisterPage.java
│   │   ├── MenuPage.java
│   │   ├── CartPage.java
│   │   ├── BillPage.java
│   │   └── OrderHistory.java
│   ├── admin/AdminDashboard.java
│   ├── server/FoodServer.java
│   ├── database/
│   │   ├── DBConnection.java
│   │   ├── UserDAO.java
│   │   ├── FoodDAO.java
│   │   ├── OrderDAO.java
│   │   └── AdminDAO.java
│   ├── model/
│   │   ├── CartItem.java
│   │   └── PasswordUtil.java
│   └── ui/
│       ├── Theme.java
│       ├── ImageUtil.java
│       ├── SalesChart.java
│       └── OrderStatusChart.java
├── assets/images/          # Local food and branding images
├── lib/                    # MySQL Connector/J JAR
├── sql/database.sql        # Schema and sample menu
├── monitoring/NetworkMonitor.ps1
├── screenshots/            # Actual application screenshots
├── CompileProject.bat
├── StartServer.bat
├── StartClient.bat
├── StartMonitor.bat
├── out/                    # Generated class files
└── README.md
```

This tree lists the principal files; additional source classes may exist.

## Installation and database setup

### 1. Prerequisites

Install [Java JDK](https://www.oracle.com/java/technologies/downloads/), [Git](https://git-scm.com/downloads), [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) and optionally [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) and [VS Code](https://code.visualstudio.com/download) with the [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack).

Check the Java installation in PowerShell:

```powershell
java -version
javac -version
```

Both commands must work. Use Java 17 or a newer compatible JDK; compilation targets Java 17 to avoid class-version errors.

### 2. Clone the repository

Copy the actual repository URL from GitHub's **Code** button and replace the placeholder below.

```powershell
git clone <REPOSITORY_URL>
cd <CLONED_FOLDER>
```

Run subsequent commands from the repository root so relative asset paths resolve.

### 3. Install MySQL Connector/J

Download the platform-independent archive from [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/). Extract it and copy the `mysql-connector-j-*.jar` file into `lib/`. If the repository already includes a compatible JAR, this step is unnecessary.

```powershell
Get-ChildItem lib\*.jar
```

The server needs this JAR on its runtime classpath. The Swing client does not connect to MySQL.

### 4. Create the database and sample menu (required)

Start the MySQL service. Open Workbench, connect as a MySQL administrator, open `sql/database.sql` and execute the entire script. It creates the four required tables and seeds a sample menu without dropping existing data.

Alternatively, from the repository root in PowerShell (if `mysql` is on PATH):

```powershell
mysql -u root -p -e "SOURCE sql/database.sql"
```

Verify the setup:

```sql
USE food_ordering;
SHOW TABLES;
SELECT food_id, food_name, category, price, available FROM food_items;
```

Expected tables: `users`, `food_items`, `orders`, `order_items`.

### 5. Create a dedicated database account (required)

Run the following as a MySQL administrator. Replace `YOUR_STRONG_LOCAL_PASSWORD` with your own strong password before executing. Do not commit that password to GitHub.

```sql
CREATE USER IF NOT EXISTS 'foodapp'@'localhost'
IDENTIFIED BY 'YOUR_STRONG_LOCAL_PASSWORD';

GRANT SELECT, INSERT, UPDATE, DELETE
ON food_ordering.* TO 'foodapp'@'localhost';
```

If `foodapp` already exists and you need to reset its password, use `ALTER USER 'foodapp'@'localhost' IDENTIFIED BY 'YOUR_STRONG_LOCAL_PASSWORD';` deliberately; `CREATE USER IF NOT EXISTS` does not reset existing passwords.

### 6. Configure JDBC connectivity (required)

The expected configuration in `src/database/DBConnection.java` is:

| Setting | Value |
| --- | --- |
| JDBC URL | `jdbc:mysql://localhost:3306/food_ordering` |
| Database user | `foodapp` |
| Password | Environment variable `FOOD_DB_PASSWORD` |
| MySQL port | `3306` |

The following is a compatible reference implementation if the existing class needs configuring:

```java
package database;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnection {
    public static Connection getConnection() throws SQLException {
        String password = System.getenv("FOOD_DB_PASSWORD");
        if (password == null || password.isEmpty()) {
            throw new SQLException("Set FOOD_DB_PASSWORD before starting the server");
        }
        return DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/food_ordering",
            "foodapp", password
        );
    }
}
```

If MySQL is hosted elsewhere or uses a different port, adjust the server-side JDBC URL and database grants accordingly. Never expose MySQL to client devices unnecessarily.

Verify the application account with `mysql -h localhost -P 3306 -u foodapp -p food_ordering` and run `SHOW TABLES;` inside the MySQL shell. Exit with `exit`.

### 7. Verify local images

The application expects the following files in `assets/images/`:

```text
login.jpg      register.jpg   pizza.jpg      burger.jpg
biryani.jpg    fries.jpg      coffee.jpg     dosa.jpg
paneer.jpg     gobi.jpg       friedrice.jpg  icecream.jpg
default.jpg
```

Use appropriately licensed images. Unrecognized food names use `default.jpg`; new mappings can be added in `ImageUtil.java`. `register.jpg` falls back to `login.jpg` in the registration page.

## Running the application

### Windows batch launchers

From the project root, run these in order (use separate windows for the long-running server and clients):

1. `CompileProject.bat` — compile source files.
2. `StartServer.bat` — enter the password created for `foodapp` when prompted.
3. `StartClient.bat` — open the login interface. Run again for additional clients.
4. `StartMonitor.bat` — optionally monitor TCP connections.

### Manual PowerShell commands

Compile:

```powershell
javac --release 17 -encoding UTF-8 -cp "lib/*" -d out src/ui/*.java src/model/*.java src/database/*.java src/server/*.java src/client/*.java src/admin/*.java
```

Start the server in one terminal. Read the password without displaying it in the terminal:

```powershell
$secret = Read-Host "MySQL foodapp password" -AsSecureString
$env:FOOD_DB_PASSWORD = [System.Net.NetworkCredential]::new('', $secret).Password
try {
    java -cp "out;lib/*" server.FoodServer
} finally {
    Remove-Item Env:FOOD_DB_PASSWORD -ErrorAction SilentlyContinue
    Remove-Variable secret -ErrorAction SilentlyContinue
}
```

Start the client in another terminal:

```powershell
java -cp out client.FoodClient
```

Start the optional monitor in a third terminal:

```powershell
powershell -ExecutionPolicy Bypass -File monitoring/NetworkMonitor.ps1
```

Only execute scripts you trust. The monitor observes connections; it does not capture packets.

## Administrator account

There is no default administrator password in the setup SQL. Register a new account through the application with an email you control, then run this SQL as the database administrator (replace the example email):

```sql
USE food_ordering;
UPDATE users SET role = 'ADMIN'
WHERE email = 'admin@example.com';
SELECT user_id, name, email, role FROM users
WHERE email = 'admin@example.com';
```

Log out and sign in again with the registered account. The server should route it to the administrator dashboard. Regular registrations remain `CUSTOMER` accounts. Passwords are hashed by the application; do not insert plaintext passwords into `password_hash`.

## Customer workflow

```mermaid
flowchart LR
    A[Register / Login] --> B[Browse and filter menu]
    B --> C[Add items to cart]
    C --> D[Place order]
    D --> E[Server validates and stores order]
    E --> F[View receipt]
    F --> G[Track order / order history]
```

Administrator order lifecycle:

`Pending` → `Confirmed` → `Preparing` → `Ready` → `Delivered`

Completed sales count delivered orders only. Weekly sales are grouped by original order date, not delivery or payment date.

## Networking and protocol

| Parameter | Configuration |
| --- | --- |
| Transport | TCP |
| Default server host | `127.0.0.1` |
| Server port | `5000` |
| Java APIs | `Socket`, `ServerSocket`, `BufferedReader`, `PrintWriter` |
| Concurrency | Fixed thread pool (20 workers in the supplied design) |
| Message framing | Newline-delimited text |
| Field separators | Pipe, comma and semicolon, depending on command |
| Encoding | Base64 for selected text fields in structured responses; not encryption |

### Application protocol

| Request | Purpose |
| --- | --- |
| `REGISTER\|name\|email\|password` | Register customer |
| `LOGIN\|email\|password` | Authenticate and return role |
| `GET_MENU` | Original available menu |
| `GET_MENU_CATEGORIES` | Structured menu with categories |
| `PLACE_ORDER\|1:2,3:1` | Order two units of ID 1 and one of ID 3 |
| `ORDER_HISTORY` | Customer's orders |
| `GET_STATUS\|orderId` | Current order status |
| `GET_BILL\|orderId` | Itemized receipt for an owned order |
| `ADMIN_GET_FOOD` | Admin food list |
| `ADMIN_ADD_FOOD\|name\|category\|price` | Add menu item |
| `ADMIN_UPDATE_PRICE\|id\|price` | Change price |
| `ADMIN_SET_AVAILABILITY\|id\|true` | Change availability |
| `ADMIN_GET_ORDERS` | Admin order list |
| `ADMIN_UPDATE_STATUS\|id\|status` | Update order status |
| `ADMIN_GET_CUSTOMERS` | Customer list |
| `ADMIN_GET_SALES` | Delivered-order sales totals |
| `ADMIN_WEEKLY_SALES` | Seven-day sales data |
| `ADMIN_ORDER_STATS` | Counts by status |
| `LOGOUT` | End session |

Example (illustrative IDs and prices):

```text
Client: PLACE_ORDER|1:2,3:1
Server: SUCCESS|105|440.00|Pending
```

```mermaid
sequenceDiagram
    participant C as Customer client
    participant S as Java server
    participant D as MySQL
    C->>S: LOGIN
    S->>D: Read user and password hash
    D-->>S: User record
    S-->>C: SUCCESS / role
    C->>S: GET_MENU_CATEGORIES
    S->>D: Query available food
    D-->>S: Menu data
    S-->>C: Menu response
    C->>S: PLACE_ORDER
    S->>D: Validate prices and save order transaction
    D-->>S: Commit / order ID
    S-->>C: Order confirmation
    C->>S: GET_BILL
    S->>D: Query owned order and purchase prices
    D-->>S: Receipt data
    S-->>C: Itemized bill
```

### Running clients on another computer (optional LAN demonstration)

Keep MySQL and the Java server on the server computer. On that computer run `ipconfig` and identify the LAN IPv4 address. On each client computer, copy/build the client project with its images and use the server LAN address (example only):

```powershell
java -Dfood.server=192.168.1.10 -cp out client.FoodClient
```

This assumes `ServerConnection.java` reads `System.getProperty("food.server", "127.0.0.1")`. If not, configure that property in the source and rebuild. Ensure the server listens on a LAN-accessible interface and Windows Firewall permits TCP 5000 on the trusted private network only. Do not open MySQL port 3306 to clients or forward the Java port to the public internet.

From the client, verify `Test-NetConnection -ComputerName 192.168.1.10 -Port 5000`, replacing the address with the actual server IP.

## Database design

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    FOOD_ITEMS ||--o{ ORDER_ITEMS : references
    USERS {
        int user_id PK
        varchar name
        varchar email UK
        varchar password_hash
        varchar role
    }
    FOOD_ITEMS {
        int food_id PK
        varchar food_name
        varchar category
        decimal price
        boolean available
    }
    ORDERS {
        int order_id PK
        int user_id FK
        decimal total_amount
        timestamp order_date
        varchar status
    }
    ORDER_ITEMS {
        int item_id PK
        int order_id FK
        int food_id FK
        int quantity
        decimal unit_price
    }
```

`order_items.unit_price` preserves the purchase price even if the administrator changes the menu price later. Food names on receipts are read from current menu records. Order data is persisted through JDBC transactions and foreign keys.

## Testing

| Test | Expected result |
| --- | --- |
| Register valid / duplicate email | Success / duplicate rejected |
| Login with wrong password | Access denied |
| Search and filter food | Matching available items only |
| Change cart quantity | Estimated total updates |
| Checkout | Order and line items committed |
| View receipt and history | Correct owned order details |
| Customer sends admin request | Access denied |
| Customer requests another user's receipt | Access denied |
| Admin changes availability | Menu updates after refresh |
| Admin marks order Delivered | Sales and status charts update after refresh |
| Multiple client processes | Independent sessions |
| Switch theme and restart | Saved theme restored |
| Server stopped | Connection error |

These are expected test results, not a published automated test report.

### PowerShell network validation

```powershell
Get-NetTCPConnection -LocalPort 5000 -State Listen
Test-NetConnection -ComputerName 127.0.0.1 -Port 5000
Get-NetTCPConnection -LocalPort 5000 -State Established
netstat -ano | findstr :5000
```

Run several client instances and compare established connections. Local loopback traffic is still TCP communication.

### Verify database totals

```sql
USE food_ordering;
SELECT o.order_id, o.total_amount, SUM(oi.quantity * oi.unit_price) AS calculated_total
FROM orders o JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id, o.total_amount
HAVING o.total_amount <> SUM(oi.quantity * oi.unit_price);
```

Expected: no rows for consistent orders.

## Troubleshooting

| Error | Resolution |
| --- | --- |
| `java` or `javac` not recognized | Install JDK and configure PATH |
| `UnsupportedClassVersionError` | Recompile using `--release 17` and use Java 17+ |
| `No suitable driver` | Place Connector/J JAR in `lib/` and use server classpath `out;lib/*` |
| `Access denied for user 'foodapp'` | Check MySQL account, password and grants; restart server with correct password |
| `Unknown database 'food_ordering'` | Execute `sql/database.sql` |
| MySQL communications link failure | Start MySQL and verify JDBC host/port |
| `Connection refused` on port 5000 | Start Java server; verify host and port |
| `Address already in use` | Stop duplicate server or identify conflicting process |
| Images not visible | Verify names/extensions and launch from repository root |
| Charts show zero sales | Mark orders Delivered and refresh; check order dates |
| Receipt cannot be retrieved | Restart updated server; verify login and order ownership |
| Order response lost | Check order history before retrying to avoid duplicate orders |

## Security and limitations

- This is an educational desktop project, not a production ordering or payment platform.
- Passwords are salted and hashed at rest; TCP messages (including login credentials) are **not encrypted**. Use demo credentials and trusted local networks only.
- Database secrets belong in environment variables, never source code, screenshots or committed configuration files.
- Base64 is a transport encoding, not a security mechanism.
- Sales charts refresh on demand; no real-time payment integration is implemented.
- PowerShell monitors TCP connections, not packet contents.
- Theme preferences are local to the application environment, not individual database accounts.
- A dropped checkout response may leave order outcome uncertain; check history before retrying.

## Future scope

TLS encryption, idempotent checkout, online payments, kitchen dashboard, mobile client, food recommendations, feedback and automated integration tests.

## Contributing

Fork the repository, create a feature branch, test customer/admin and database flows, then submit a pull request. Do not include passwords, private database exports or customer personal information.

## Credits and license

Developed as a Computer Networks mini project. Third-party food images must be used according to their respective licenses. No project license is asserted here; the repository owner should add a `LICENSE` file if they intend to grant reuse rights.
# FoodExpress
