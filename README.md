# Real-Time Stock Streaming Dashboard

Developed a stock trading simulator that streams high-frequency market data through Kafka into a live dashboard.

**Tech:** Python · Apache Kafka · Docker · Streamlit · Plotly

## Overview

A simulated live trading environment: buy and sell orders are generated automatically or submitted manually, and the stock price reacts in real time. The project demonstrates event streaming with Kafka, containerised services with Docker Compose, and live plotting with Streamlit.

## Key Features

- Live data refresh every 0.5 seconds, showing the current price and timestamp.
- Manual **Buy** and **Sell** buttons that feed orders into the stream.
- Interactive Plotly chart of price over time.
- One-command startup for Kafka, Zookeeper, producer, consumer and dashboard.

## Demo

<div align="center">
  <a href="https://www.youtube.com/watch?v=hyfTFlSxYpQ" target="_blank">
    <img src="https://img.youtube.com/vi/hyfTFlSxYpQ/0.jpg" width="480" alt="Real-Time Stock Streaming Dashboard demo">
  </a>
</div>

## Architecture

```
Producer (random orders) → Kafka → Consumer (price update) → Shared JSON → Streamlit dashboard
```

- **Producer:** generates simulated buy and sell orders and publishes them to Kafka.
- **Kafka:** the streaming backbone.
- **Consumer:** listens for order events and updates the shared price file.
- **Dashboard:** reads the shared file to visualize live prices and accept user trades.

## Repository Structure

```
├─ producer/              # Generates and sends simulated orders to Kafka
├─ consumer/              # Consumes Kafka events and updates the shared price file
├─ shared/                # price_data.json, the live price file
├─ streamlit_dashboard/   # Dashboard that reads prices and accepts user trades
└─ docker-compose.yml     # Starts Kafka, Zookeeper, producer, consumer and dashboard
```

## Getting Started

1. Build and run all services:
   ```bash
   docker-compose up --build
   ```
2. Open the dashboard at [http://localhost:8501](http://localhost:8501).
