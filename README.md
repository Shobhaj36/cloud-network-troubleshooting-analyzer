
# Cloud Network Troubleshooting & Security Analyzer

A full-stack network diagnostics application built with Python and Flask to identify and troubleshoot common network connectivity issues. It provides tools for DNS resolution, TCP connectivity testing, IP subnet calculations, and TLS certificate inspection through a responsive web dashboard.

## Key Features

- **DNS Lookup:** Resolves domain names and retrieves associated IP addresses.
- **TCP Connectivity Testing:** Checks host and port availability and measures connection latency.
- **IP Subnet Calculator:** Supports IPv4 and IPv6 subnet calculations.
- **TLS Certificate Inspection:** Retrieves TLS connection, cipher, and certificate information.
- **REST API:** Provides API endpoints for network diagnostic operations.
- **Docker Deployment:** Supports containerized deployment using Docker Compose.
- **Automated Testing:** Includes test cases using Pytest.
- **Security Headers:** Implements HTTP security headers.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Networking | DNS, TCP/IP, TLS, IPv4, IPv6 |
| Testing | Pytest |
| Containerization | Docker, Docker Compose |
| Server | Gunicorn |
| Version Control | Git, GitHub |

## Project Structure

```text
CloudNetDiag_FullStack/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── tests/
│   └── test_app.py
│
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── .env.example
├── Makefile
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/cloud-network-troubleshooting-analyzer.git
```

### 2. Navigate to the Project Directory

```bash
cd cloud-network-troubleshooting-analyzer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

**Windows:**
```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the Application

```bash
python app.py
```

Open the application in your browser:

`http://127.0.0.1:5001`

## Docker Deployment

Build and start the application:

```bash
docker compose up --build
```

Access the application:

`http://localhost:5001`

Stop the containers:

```bash
docker compose down
```

## Testing

Run the automated test suite:

```bash
python -m pytest -v
```

The test suite validates application health, dashboard delivery, subnet calculations, input validation, and security headers.


## Skills Demonstrated

- Network troubleshooting and connectivity analysis
- DNS resolution and TCP/IP fundamentals
- IPv4 and IPv6 subnetting
- TLS and certificate fundamentals
- Python backend and REST API development
- Application testing and debugging
- Docker containerization and deployment

## Project Scope

This project is designed for educational purposes and authorized network diagnostics. Network checks execute from the environment hosting the application. It is a demonstration tool and does not provide production-grade cloud infrastructure monitoring or security scanning.

## Author

Developed as a practical project to demonstrate networking fundamentals, Python development, troubleshooting, API testing, and containerization.
