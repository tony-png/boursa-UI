# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a UI frontend project for the TWS (Interactive Brokers Trader Workstation) API system. The project contains documentation for two main API services:

1. **TWS Stock Data API** - FastAPI service for real-time stock price data retrieval
2. **TWS Orders API v2** - FastAPI service for order management and trading operations

## Development Commands

Based on the documentation, the backend API server should be started with:
```bash
uv run python -m uvicorn app.main:app --port 8000
```

## API Architecture

### Stock Data API (Port 8000)
- **Base URL**: `http://localhost:8000`
- **TWS Connection**: Requires TWS running on `localhost:7497`
- **Key Endpoints**:
  - `GET /stock/{symbol}` - Single stock price
  - `GET /stocks?symbols=...` - Multiple stock prices (max 20 symbols)
  - `GET /health` - Health check with TWS connection status
  - `GET /docs` - Interactive Swagger documentation

### Orders API v2 (Port 8000)
- **Base URL**: `http://localhost:8000`
- **Core Endpoints**:
  - `GET /api/v1/orders` - Current client orders
  - `GET /api/v1/orders/all` - All orders across clients
  - `POST /api/v1/orders` - Create new order
  - `PUT /api/v1/orders/{order_id}` - Modify order
  - `DELETE /api/v1/orders/{order_id}` - Cancel order
  - `DELETE /api/v1/orders/cancel-all` - Emergency cancel all orders

### Emergency Systems
- **Emergency Breaker**: Can block all new orders (`/emergency/breaker/`)
- **Rate Limiting**: Built-in rate limiting with monitoring (`/rate-limits/`)

## Frontend Integration Notes

### Error Handling
- Always check `success` field in API responses
- Use `correlation_id` from error responses for support requests
- Handle 503 errors (TWS disconnected or emergency breaker active)
- Handle 429 errors (rate limiting)

### Order Management
- Market orders execute immediately at current price
- Limit orders require `limit_price`
- Stop orders require `aux_price` (stop trigger)
- Stop Limit orders require both `limit_price` and `aux_price`

### Safety Considerations
- Emergency breaker system can halt all trading
- Cross-client order visibility via `/api/v1/orders/all`
- Cancel-all functionality affects ALL client orders
- Rate limiting prevents API abuse

## Environment Configuration

Default configuration:
- API Port: 8000
- TWS Port: 7497 (paper trading) / 7496 (live trading)
- TWS Host: localhost
- Max symbols per stock request: 20
- CORS origins: localhost:3000, 127.0.0.1:3000

Environment variables can be configured via `.env` file (not present in current directory).

## Current Project State

The project directory currently contains only API documentation files:
- `Data_documentation.txt` - Complete TWS Stock Data API documentation
- `Orders_Documentation.txt` - Complete TWS Orders API v2 documentation

No actual frontend code, configuration files, or build scripts are present yet. This appears to be a documentation-only repository for planning the UI implementation.