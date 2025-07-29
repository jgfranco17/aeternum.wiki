# Developer Wiki

Welcome to the Aeternum developer wiki!

Aeternum is a developer-first, API testing and observability tool built for speed, reliability, and CI/CD integration. It enables automated black-box testing of HTTP endpoints, rate-limit detection, and detailed metrics — all deployable as a container or CLI utility.

> ⚡️ “Aeternum: Test the edges of your APIs — endlessly.”

## What is Aeternum?

Aeternum is a Go-powered microservice for testing the behavior of any HTTP API. It’s perfect for teams needing to verify endpoints in pre-prod, detect regressions in CI, or monitor rate-limiting behavior over time.

Key features include:

* ✅ Endpoint testing with expected status code verification
* 🚦 Rate-limit simulation using concurrent workers
* 📊 Built-in /metrics endpoint for Prometheus scraping

## How It Works

Aeternum receives a JSON test specification through a REST API request. This spec defines the target base URL and a list of endpoints with expected response codes. Aeternum performs the tests, logs the results, and emits metrics.

```json
{
  "base_url": "https://api.example.com",
  "tests": [
    { "path": "/status", "expected_status": 200 },
    { "path": "/login", "expected_status": 401 }
  ]
}
```

## Features Planned

* Allow different HTTP methods
* Rate limiting
