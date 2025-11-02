# Express Backend - Hello API

A simple Node.js Express backend application with a single API endpoint that responds with "Hello from backend!".

## Features

- ✅ Single endpoint: `/api/hello`
- ✅ Health check endpoint: `/health`
- ✅ JSON responses
- ✅ Easy to deploy on EC2

## Local Development

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation

```bash
# Install dependencies
npm install
```

### Run Application

```bash
# Start the server
npm start

# Or for development with auto-reload
npm run dev
```

The server will start on `http://localhost:3000`

## API Endpoints

### 1. Hello Endpoint
```
GET /api/hello
```

**Response:**
```json
{
  "message": "Hello from backend!",
  "timestamp": "2025-11-02T12:00:00.000Z",
  "server": "Express.js"
}
```

### 2. Health Check
```
GET /health
```

**Response:**
```json
{
  "status": "OK",
  "message": "Server is running"
}
```

### 3. Root Endpoint
```
GET /
```

**Response:**
```json
{
  "message": "Welcome to Express Backend",
  "endpoints": {
    "hello": "/api/hello",
    "health": "/health"
  }
}
```

## Testing

Open your browser or use curl:

```bash
# Test hello endpoint
curl http://localhost:3000/api/hello

# Test health endpoint
curl http://localhost:3000/health
```

## Deployment

See [EC2-Deployment-Guide.md](./EC2-Deployment-Guide.md) for detailed instructions on deploying this application to AWS EC2 without Docker.

## Project Structure

```
.
├── index.js           # Main application file
├── package.json       # Dependencies and scripts
├── README.md          # This file
└── EC2-Deployment-Guide.md  # EC2 deployment guide
```

## Environment Variables

- `PORT`: Server port (default: 3000)

Example:
```bash
PORT=8080 node index.js
```

## License

ISC
