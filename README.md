# Antimony

## Overview

Antimony is a Go-based API service that provides a wrapper around LiveKit for managing real-time video/audio rooms and access tokens.

> **⚠️ Important Notice:** This project is no longer being actively worked on and is not maintained.

## Features

- Real-time room management (create, list, delete)
- Access token generation for streamers and viewers
- LiveKit server integration
- Redis caching support
- RESTful API built with Echo framework
- Docker Compose setup for easy deployment
- NGINX reverse proxy configuration

## Building from Source

### Prerequisites

- Go 1.22.1 or higher
- Docker and Docker Compose (for running dependencies)
- Redis
- LiveKit server

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yehezkieldio/antimony.git
cd antimony
```

2. Create a `.env` file in the `api` directory with the following configuration:
```env
LIVEKIT_API_KEY=key1
LIVEKIT_API_SECRET=secret1
LIVEKIT_HOST_URL=http://localhost:7880
```

3. Start the required services using Docker Compose:
```bash
make up
```

This will start:
- Redis server (port 6379)
- LiveKit server (port 7880)
- NGINX reverse proxy (port 4441)

4. Build and run the API server:
```bash
cd api
go mod download
go run cmd/main.go
```

The API server will start on port 8080.

### Available Make Commands

- `make up` - Start all containers
- `make down` - Stop all containers
- `make up-prod` - Start production containers
- `make down-prod` - Stop production containers

### API Endpoints

**Room Management:**
- `POST /room/:u_room_id` - Create a new room
- `GET /room` - List all rooms
- `DELETE /room/:room_id` - Delete a room

**Token Generation:**
- `POST /token/streamer/:u_room_id/:user_id` - Generate streamer access token
- `POST /token/viewer/:u_room_id/:user_id` - Generate viewer access token

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
