# 🚀 Data-Load-Tool

[![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-brightgreen.svg)](https://github.com/Grantlinkz/Data-Load-Tool/graphs/commit-activity)

**Data-Load-Tool** is a robust Extract-Load (EL) utility designed to bridge the gap between REST APIs and relational databases. It automates the process of fetching raw JSON data, normalizing it, and injecting it into your data warehouse with minimal configuration.

---

## ✨ Key Features

-   **🔗 Seamless API Integration:** Built-in handlers for RESTful services with support for custom headers and authentication.
-   **📥 Automated Ingestion:** Efficiently maps JSON response fields to database table columns.
-   **🛠️ Database Agnostic:** Designed to work with popular relational databases like **MySQL** and **PostgreSQL**.
-   **📦 Batch Processing:** Handles large datasets through chunked loading to optimize memory usage and performance.
-   **🔐 Secure Configuration:** Managed via environment variables or config files to keep sensitive credentials safe.

---

## 🛠️ Project Structure

The tool is organized into modular components for high maintainability:

* `main.py`: The central orchestrator that manages the pipeline execution.
* `api_client.py`: Handles HTTP requests, retries, and API interactions.
* `loader.py`: Manages database connections and SQL execution logic.
* `config.json`: Centralized settings for API endpoints and DB credentials.

---

## 🏁 Getting Started

### Prerequisites
- Python 3.8 or higher
- Access to a target API (API Key/Token)
- A running MySQL or PostgreSQL instance

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Grantlinkz/Data-Load-Tool.git](https://github.com/Grantlinkz/Data-Load-Tool.git)
    cd Data-Load-Tool
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure your environment:**
    Rename `config.example.json` to `config.json` and fill in your details:
    ```json
    {
      "api_url": "[https://api.example.com/data](https://api.example.com/data)",
      "db_host": "localhost",
      "db_user": "admin"
    }
    ```

4.  **Run the tool:**
    ```bash
    python main.py
    ```

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for new features or database adapters:
1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/NewAdapter`).
3. Commit your changes.
4. Push to the branch and open a Pull Request.

---

## 👨‍💻 Author

**Grant Emeke Oseji**
*Web & Software Developer*
- GitHub: [@Grantlinkz](https://github.com/Grantlinkz)
