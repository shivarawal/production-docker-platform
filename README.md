# Production Docker Platform

A production-style Docker Compose project demonstrating modern containerized infrastructure.

## Features

- Docker Compose
- Nginx Reverse Proxy
- Docker Networking
- Service Discovery
- PostgreSQL
- Redis
- Persistent Volumes
- Custom Docker Images
- URL Rewriting

## Architecture

Internet
   |
   v
Nginx Reverse Proxy
   |
+--+--------+--+
|  |        |  |
v  v        v  v

Frontend  Backend  Admin

      |
      v

 PostgreSQL
 Redis

## Routes

/        -> Frontend
/api/    -> Backend
/admin/  -> Admin

## Technologies

- Docker
- Docker Compose
- Nginx
- PostgreSQL
- Redis

## Run

docker compose up -d


## Verify

curl http://localhost
curl http://localhost/api/
curl http://localhost/admin/


## Future Enhancements

- Health Checks
- NodeJS API
- PostgreSQL Integration
- Redis Caching
- CI/CD Pipeline
- Image Scanning
- Monitoring
