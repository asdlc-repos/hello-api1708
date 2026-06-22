---
type: service
language: Go
buildpack: docker
appPath: hello-api
entrypoint: deployment/service
---

# hello-api

Implement a simple Go HTTP service on port 9090 using net/http. Expose GET /hello that returns {"message": "Hello, World!"} with Content-Type: application/json. Include GET /health returning 200 OK for liveness probes. This is a public API — no authentication required, no X-User-Id checks. Use the standard net/http router (no external dependencies needed). Dockerfile builder base image: FROM golang:1.25-alpine AS builder. This is a stdlib-only service so there will be no go.sum file after go mod tidy — that is expected and correct.
