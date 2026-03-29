# 🚦 IP-Based Rate Limiter in Go

A simple **Token Bucket Rate Limiter** implemented in Go that limits incoming HTTP requests **per IP address**.

---

## 📌 Features

* ✅ Per-IP rate limiting
* ✅ Token bucket algorithm
* ✅ Thread-safe (using mutex)
* ✅ Easy to integrate as middleware
* ✅ Lightweight and minimal

---

## ⚙️ How It Works

* Each IP gets a **token bucket**
* Every request consumes **1 token**
* Tokens are **refilled over time**
* If no tokens are available → request is **blocked (429 Too Many Requests)**

### Default Configuration

* Max Tokens: `3`
* Refill Rate: `0.05 tokens/sec` (~3 requests/minute)

---


## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/suhas-developer07/Rate-Limiter.git
cd Rate-Limiter
```

### 2. Run the server

```bash
go run main.go
```

Server will start on:

```
http://localhost:8080
```

---

## 🧪 Testing

Send multiple requests quickly:

```bash
curl http://localhost:8080
```

After 3 quick requests, you will see:

```
Rate Limit Exceeded
```

---

## 🔌 Usage (Middleware)

```go
mux.HandleFunc("/", RateLimitMiddleware(ipRateLimiter, handleRequest))
```