# ReStoreX Backend

A powerful Python-based file recovery backend using signature-based file carving and advanced recovery algorithms.

## Features

- 🔍 **Drive Scanning**: Real-time drive scanning with health monitoring
- 📁 **File Recovery**: Signature-based file carving and recovery
- 📊 **System Monitoring**: Real-time system performance tracking
- 🔄 **WebSocket Support**: Real-time progress updates
- 🛡️ **CORS Enabled**: Ready for frontend integration

## Tech Stack

- **Framework**: FastAPI
- **Server**: Uvicorn
- **Language**: Python 3.8+
- **Real-time**: WebSockets
- **Async**: AsyncIO

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Setup

1. **Clone the repository**
```bash
cd /home/puzanrizal/Documents/Pujan/backend
```

2. **Create and activate virtual environment**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

## Running the Server

```bash
# Development mode with auto-reload
python3 main.py

# Production mode
uvicorn main:app --host 0.0.0.0 --port 8000
```

The server will start at `http://localhost:8000`

## API Documentation

Once the server is running, access the interactive API documentation:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## Project Structure

```
backend/
├── main.py                 # Application entry point
├── requirements.txt        # Python dependencies
├── app/
│   ├── __init__.py
│   ├── config.py          # Configuration settings
│   ├── models.py          # Data models
│   ├── routes/            # API endpoints
│   │   ├── drives.py      # Drive management
│   │   ├── scan.py        # Scanning operations
│   │   ├── recovery.py    # Recovery operations
│   │   ├── files.py       # File operations
│   │   ├── explorer.py    # File explorer
│   │   └── system.py      # System information
│   └── services/          # Business logic
│       ├── drive_service.py
│       ├── scan_service.py
│       ├── recovery_service.py
│       ├── system_service.py
│       ├── python_recovery_service.py
│       └── websocket_manager.py
├── recovered_files/       # Storage for recovered files
└── temp/                  # Temporary files
```

## Available Endpoints

### Health Check
- `GET /api/health` - Server health status

### Drives
- `GET /api/drives` - List all drives
- `GET /api/drives/{drive_id}/health` - Drive health information

### Scanning
- `POST /api/scan/start` - Start a scan
- `GET /api/scan/status` - Get scan status
- `GET /api/scan/reports` - Get scan reports

### Recovery
- `POST /api/recovery/start` - Start recovery
- `GET /api/recovery/status` - Get recovery status

### Files
- `GET /api/files/preview` - Preview file content
- `POST /api/files/recover` - Recover specific files

### Explorer
- `GET /api/explorer/browse` - Browse file system

### WebSocket
- `WS /ws` - WebSocket connection for real-time updates

## Configuration

Edit `app/config.py` to customize:

- Host and port settings
- CORS origins
- API version
- Recovery settings

## Dependencies

Key dependencies:
- `fastapi` - Web framework
- `uvicorn` - ASGI server
- `pydantic` - Data validation
- `python-multipart` - File upload support

See `requirements.txt` for complete list.

## Troubleshooting

### ModuleNotFoundError
```bash
# Make sure virtual environment is activated
source venv/bin/activate
pip install -r requirements.txt
```

### Port already in use
```bash
# Change port in main.py or use environment variable
uvicorn main:app --port 8001
```

### Permission denied errors
```bash
# Ensure proper permissions
chmod +x main.py
```

## Development

### Running tests
```bash
pytest
```

### Code style
```bash
# Format code
black .

# Lint code
flake8 .
```

## License

This project is licensed under the MIT License.

## Support

For issues and questions, please open an issue on GitHub.