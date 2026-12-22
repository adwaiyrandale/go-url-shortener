# Go URL Shortener

A small HTTP API that stores short links in Redis. Each link uses a six-character code and expires in Redis after 24 hours. There is no web UI.

## Run locally

Use Go 1.24.4 or newer and start Redis at `localhost:6379` before running the server. Both the Redis address and the HTTP port (`8080`) are fixed in [`main.go`](main.go). The server exits if it cannot reach Redis at startup.

```sh
go run .
```

In a second terminal, create a link:

```sh
curl -sS http://localhost:8080/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

`POST /shorten` returns a relative path such as `{"short_url":"/aB3xYz"}`. Open that path on `http://localhost:8080`; the server responds with a `301` redirect. Unknown or expired codes return `404` (a browser may cache a previous `301`).

Malformed JSON or an empty `url` returns `400`. The service does not otherwise validate destinations or require authentication; treat it as a local demo.
