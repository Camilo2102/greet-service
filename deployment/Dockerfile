FROM golang:1.24-alpine AS builder

WORKDIR /app

COPY go.mod go.sum* ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o greet-service .

FROM scratch

COPY --from=builder /app/greet-service /greet-service

EXPOSE 9090

ENTRYPOINT ["/greet-service"]