# Webhook ingestion + notification fan-out (see ADR-002).
FROM golang:1.25-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/worker ./cmd/worker

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/worker /worker
ENV WORKER_CONCURRENCY=4
ENTRYPOINT ["/worker"]
