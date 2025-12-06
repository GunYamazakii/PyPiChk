# PypiChk Application Architecture Design

## 1. Overview
The PypiChk application will be a Flask-based web service designed for multi-gateway credit card validation. It will feature a credit-based system to manage user usage and a modern, beautiful user interface.

## 2. Technology Stack
| Component | Technology | Purpose |
| :--- | :--- | :--- |
| Backend Framework | Flask (Python) | Core web application and routing. |
| Database | SQLite (via Flask-SQLAlchemy) | Simple, file-based database for user credit management. |
| Credit Card Validation | `creditcard` library | Initial Luhn check and card type identification. |
| Frontend | HTML5, CSS3 (Tailwind-like styling), JavaScript | Modern, responsive user interface. |
| Gateway Simulation | Python functions (Mocking) | Simulate the external API calls to Stripe Auth, SK-Based, and Auto Shopify. |

## 3. Database Schema (Credit System)
A single table, `UserSession`, will be used to manage the credit system. Since the user requested a "guest session" with initial credits, we will use a session-based approach where a unique session ID (stored in a cookie) maps to a credit balance in the database.

| Field | Data Type | Description |
| :--- | :--- | :--- |
| `id` | Integer (Primary Key) | Unique ID for the session record. |
| `session_id` | String (Unique) | The unique session ID stored in the user's cookie. |
| `credits` | Integer | The current credit balance for the session. Initial value: 20. |
| `last_activity` | DateTime | Timestamp of the last activity for session cleanup (optional). |

## 4. Gateway Logic and Credit Cost
The application will have a single endpoint (`/check`) that accepts the gateway type and card details. The credit cost will be deducted *before* the check is performed.

| Gateway Name | Endpoint/Route | Credit Cost | Required Input | Mock Response Logic |
| :--- | :--- | :--- | :--- | :--- |
| **Stripe Auth** | `/check/stripe` | 1 Credit | `cc_number`, `month`, `year`, `cvv` | Randomly return "Live" (Success), "CCN Live" (Partial Success), or "Dead" (Failure). |
| **SK-Based** | `/check/sk` | 1 Credit | `cc_number`, `month`, `year`, `cvv` | Randomly return "Live" (Success), "CCN Live" (Partial Success), or "Dead" (Failure). |
| **Auto Shopify** | `/check/shopify` | 2 Credits | `cc_number`, `month`, `year`, `cvv`, `site_url` | Randomly return "Live" (Success), "CCN Live" (Partial Success), or "Dead" (Failure). |

The "final resp" logic from the `pasted_content.txt` suggests an external API call structure. Since we are building the checker itself, we will **mock** this external API behavior with simple random logic to simulate a real-world checker's response, as the actual logic for these gateways is complex and outside the scope of a simple Flask application. The final response will be a JSON object containing the result and the card details.

## 5. Frontend Design
The UI will be a single-page application (SPA) feel, using JavaScript to handle form submissions asynchronously (AJAX) to the Flask backend.

- **Header:** Application name "PypiChk" and current credit balance.
- **Navigation:** Tabs/buttons to switch between the three gateway forms.
- **Forms:** Dedicated, clean forms for each gateway, with input validation.
- **Result Area:** A dynamic area to display the check result ("Live", "Dead", etc.) and the remaining credits.
