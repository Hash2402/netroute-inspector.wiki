# NetRoute Inspector Wiki

## Table of Contents
1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Architecture](#architecture)
4. [Features](#features)
5. [API Documentation](#api-documentation)
6. [Testing](#testing)
7. [Troubleshooting](#troubleshooting)
8. [Contributing](#contributing)

## Overview

NetRoute Inspector is a powerful network traffic analysis tool that provides real-time monitoring, traffic generation, and detailed reporting capabilities. It's designed for network administrators and developers who need to simulate and analyze network traffic patterns.

![Dashboard Overview](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/dashboard.png)
*Main dashboard interface showing real-time traffic monitoring and controls*

### Key Benefits
- Real-time traffic monitoring
- Protocol-specific analysis
- Historical data tracking
- Customizable reporting
- Modern, responsive interface

## Getting Started

### Prerequisites
- Python 3.8 or higher
- Node.js 14 or higher
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation Steps

1. **Clone the Repository**
```bash
git clone https://github.com/Hash2402/netroute-inspector.git
cd netroute-inspector
```

2. **Set Up Python Environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. **Install Node.js Dependencies**
```bash
npm install
```

4. **Start the Application**
```bash
python main.py
```

5. **Access the Dashboard**
Open your browser and navigate to `http://localhost:5000`

## Features

### Traffic Generation
- Support for multiple protocols (TCP, UDP, ICMP)
- Customizable source and destination IPs
- Configurable packet sizes and rates
- Real-time traffic control

![Traffic Configuration](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/traffic_start.png)
*Initial traffic configuration interface*

![Active Traffic](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/new%20traffic_start.png)
*Active traffic monitoring with real-time updates*

### Monitoring
- Live traffic statistics
- Protocol-specific metrics
- Bandwidth utilization
- Packet analysis

![Traffic History](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/History.png)
*Traffic history and protocol analysis*

### Reporting
- Customizable report formats
- Protocol-specific summaries
- Historical data analysis
- Export capabilities

![Report Generation](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/report.png)
*Sample traffic report generation*

## API Documentation

### REST Endpoints

#### Start Traffic
```http
POST /start_traffic
Content-Type: application/json

{
    "src_ip": "192.0.2.1",
    "dst_ip": "192.0.2.2",
    "protocol": "TCP"
}
```

![Console Log](https://github.com/Hash2402/netroute-inspector/raw/main/screenshots/traffic_start_console_log.png)
*Console output showing traffic initialization*

#### Stop Traffic
```http
POST /stop_traffic
```

### WebSocket Events

#### Traffic Statistics
```javascript
socket.on('traffic_stats', function(data) {
    // Handle traffic statistics update
});
```

#### Status Updates
```javascript
socket.on('status_update', function(data) {
    // Handle status change
});
```

## Testing

### Running Tests

1. **Python Tests**
```bash
python -m pytest tests/test_main.py -v
```

2. **JavaScript Tests**
```bash
npm test
```

### Test Coverage
- Unit tests for all major components
- Integration tests for API endpoints
- Frontend component testing
- WebSocket communication testing

## Troubleshooting

### Common Issues

1. **WebSocket Connection Failed**
   - Check if the server is running
   - Verify firewall settings
   - Ensure correct port configuration

2. **Traffic Not Starting**
   - Verify IP address format
   - Check protocol selection
   - Ensure no other traffic is running

3. **Statistics Not Updating**
   - Check WebSocket connection
   - Verify traffic is running
   - Clear browser cache

### Debug Mode
Enable debug mode by setting the environment variable:
```bash
export FLASK_DEBUG=1  # On Windows: set FLASK_DEBUG=1
```

## Contributing

### Development Workflow

1. **Fork the Repository**
2. **Create a Feature Branch**
```bash
git checkout -b feature/your-feature-name
```

3. **Make Changes**
4. **Run Tests**
```bash
python -m pytest tests/test_main.py -v
npm test
```

5. **Submit Pull Request**

### Code Style
- Follow PEP 8 for Python code
- Use ESLint for JavaScript
- Write meaningful commit messages
- Include tests for new features

### Documentation
- Update README.md for major changes
- Document new API endpoints
- Include usage examples
- Update wiki pages

---

For more information or support, please open an issue on GitHub or contact the maintainers at [https://github.com/Hash2402/netroute-inspector](https://github.com/Hash2402/netroute-inspector).