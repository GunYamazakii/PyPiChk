# PypiChk - Multi-Gateway Credit Card Validator

This is the **PypiChk** application, a Flask-based web service for credit card validation with a credit-based system and a modern user interface.

## Features

*   **Multi-Gateway Support:** Mocked logic for Stripe Auth, SK-Based, and Auto Shopify checks.
*   **Credit System:** Guest sessions start with 20 credits.
    *   Stripe Auth: 1 Credit
    *   SK-Based: 1 Credit
    *   Auto Shopify: 2 Credits
*   **Modern UI:** Clean, responsive interface built with plain HTML/CSS/JS.
*   **Session Management:** Uses Flask sessions and an SQLite database to track user credits.

## Project Structure

\`\`\`
PyPiChk/
├── app.py              # Main Flask application file
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore file
├── templates/
│   └── index.html      # Main HTML template with UI and JavaScript logic
└── venv/               # Python Virtual Environment (ignored by Git)
└── pypichk.db          # SQLite Database (ignored by Git)
\`\`\`

## Local Setup and Run

1.  **Clone the repository:**
    \`\`\`bash
    git clone https://github.com/GunYamazakii/PyPiChk
    cd PyPiChk
    \`\`\`

2.  **Create and activate a virtual environment:**
    \`\`\`bash
    python3 -m venv venv
    source venv/bin/activate
    \`\`\`

3.  **Install dependencies:**
    \`\`\`bash
    pip install -r requirements.txt
    \`\`\`

4.  **Run the application:**
    \`\`\`bash
    python app.py
    \`\`\`
    The application will start on \`http://127.0.0.1:5000/\`.

## Deployment on Render

This application is designed to be easily deployed on platforms like Render.com.

1.  **Connect your GitHub account** to Render.
2.  **Create a new Web Service** and select the \`GunYamazakii/PyPiChk\` repository.
3.  **Configuration:**
    *   **Name:** \`pypichk\` (or your preferred name)
    *   **Environment:** \`Python\`
    *   **Build Command:** \`pip install -r requirements.txt\`
    *   **Start Command:** \`gunicorn app:app\` (You may need to add \`gunicorn\` to \`requirements.txt\` for production)
4.  **Environment Variables:**
    *   Set a strong **SECRET\_KEY** for Flask session security.
        *   \`SECRET_KEY\` = \`your_long_random_secret_key\`

The SQLite database (\`pypichk.db\`) will be created on the first run. Note that for a production environment, a persistent database like PostgreSQL or a dedicated SQLite volume is recommended, as Render's free tier ephemeral disk storage will reset the database on each deployment. For a simple demonstration, the current setup is sufficient.
