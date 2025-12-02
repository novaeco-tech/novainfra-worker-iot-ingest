# 📡 NovaInfra Worker: IoT Ingest

> **The High-Speed Gateway for Physical Telemetry.**
> Ingests, validates, and normalizes massive streams of sensor data for the NovaEco.

[](https://www.google.com/search?q=https://github.com/novaeco-tech/novainfra-worker-iot-ingest/actions)
[](https://opensource.org/licenses/MIT)
[](https://www.google.com/search?q=https://ingest.infrastructure.novaeco.tech)

**IoTIngest** is a high-throughput, asynchronous worker belonging to the **[NovaInfra](https://www.google.com/search?q=https://infrastructure.novaeco.tech)** enabler.

In a circular economy, data is the new oil. Millions of devices—from `NovaWater` pH sensors to `DurasAGV` positioning units—stream data constantly. This worker acts as the **"Firehose,"** accepting raw MQTT/HTTP payloads, verifying device identity against the `NovaInfra` registry, and normalizing the data for use by other sectors.

-----

## 🎯 Value Proposition

IoT data is messy. Devices go offline, send duplicate packets, or use proprietary binary formats. This worker solves the "Ingestion Bottleneck":

1.  **Protocol Abstraction:** It speaks "Device" (MQTT, CoAP, Hex) so the rest of the ecosystem can speak "Business" (JSON, REST).
2.  **Security at the Edge:** It drops packets from unregistered or revoked devices *before* they touch the core database.
3.  **Load Smoothing:** It buffers massive spikes in telemetry (e.g., when 1,000 smart bins report at once) to protect downstream services from crashing.

-----

## 🏗️ Architecture (The Data Pipeline)

This worker sits between the Public IoT Broker (e.g., VerneMQ/EMQX) and the internal Time-Series Database.

```mermaid
graph LR
    subgraph "The Physical World"
        Sensor[Soil Sensor] -->|MQTT / TLS| Broker[Public IoT Broker]
        Robot[DurasAGV] -->|MQTT / TLS| Broker
    end

    subgraph "The Worker (NovaInfra)"
        Broker -->|1. Raw Message| Worker[IoT Ingest Worker]
        Worker -->|2. Verify Device ID| Registry[Device Registry Cache]
        Worker -->|3. Normalize Payload| Decoder[Payload Decoder]
    end

    subgraph "Destinations"
        Worker -->|4. Hot Storage| TSDB[(TimescaleDB)]
        Worker -->|5. Critical Alerts| EventBus[(RabbitMQ)]
    end
    
    EventBus -->|Sub| Water[NovaWater Alert]
    EventBus -->|Sub| Agro[NovaAgro Map]
```

### The Ingest Lifecycle

1.  **Connect:** Listens to the wildcard topic `telemetry/+/+/uplink` on the secure broker.
2.  **Auth Check:** Extracts the `DeviceID` from the topic. Checks a local Redis cache (synced with `NovaInfra`) to see if the device is **Active**.
      * *Result:* If Revoked/Unknown -\> Drop packet & Log Security Event.
3.  **Decode:** Converts raw payloads (e.g., `0xDECAFBAD`) into NovaEco Standard JSON (SenML format).
4.  **Route:**
      * **Metric Data:** Writes to Time-Series DB (for dashboards).
      * **State Changes:** Emits events to the Event Bus (e.g., `event.battery.critical`).

-----

## ✨ Key Features

### 1\. High-Performance Normalization

Devices send data in various formats to save battery. This worker creates a **"Unified Dialect."**

  * **Input:** `{"v": 235, "u": "mV"}` (Raw proprietary)
  * **Output:** `{"resource": "battery_voltage", "value": 0.235, "unit": "V", "timestamp": 170955...}` (Standardized)

### 2\. Digital Twin Updates

It doesn't just store logs; it updates the "Current State" of the asset in `NovaInfra`.

  * If a `NovaMobility` truck reports a new GPS coordinate, this worker updates the "Last Known Location" field in the fleet registry instantly.

### 3\. The "Silence" Detector

It monitors for **lack** of data.

  * If a critical sensor (e.g., a chemical leak detector in `NovaChem`) stops sending heartbeats, this worker triggers a "Device Offline" alarm to the maintenance team.

-----

## 🚀 Getting Started

### Prerequisites

  * Docker Desktop
  * Python 3.11+ (using `asyncio` for concurrency)
  * Access to an MQTT Broker (Mosquitto/RabbitMQ)

### Installation

1.  **Clone the repo:**
    ```bash
    git clone https://github.com/novaeco-tech/novainfra-worker-iot-ingest.git
    cd novainfra-worker-iot-ingest
    ```
2.  **Start the Dev Environment:**
    ```bash
    make dev
    ```
      * Starts the worker, a mock MQTT broker, and a TimescaleDB instance.
      * **Metrics Endpoint:** `http://localhost:8080/metrics` (Prometheus)

### Configuration (`.env`)

```ini
# MQTT Broker Config
MQTT_BROKER_URL=tcp://mqtt-broker:1883
MQTT_USERNAME=ingest_service
MQTT_TOPIC_ROOT=telemetry/#

# Data Storage
TIMESCALE_URI=postgresql://user:pass@timescaledb:5432/telemetry
REDIS_CACHE_URI=redis://redis:6379/0

# Processing
MAX_CONCURRENT_MESSAGES=5000
```

-----

## 📂 Repository Structure

```text
novainfra-worker-iot-ingest/
├── src/
│   ├── main.py             # Async entry point
│   ├── connectors/         # MQTT and AMQP clients
│   ├── decoders/           # Logic to parse binary/JSON payloads
│   └── storage/            # Batch writers for TimescaleDB
├── simulators/             # Python scripts to spam fake sensor data
├── tests/                  # Pytest suite
└── Dockerfile              # Optimized Python runtime
```

-----

## 🧪 Testing

We use **Load Testing** to ensure we can handle city-scale traffic.

  * **Unit Tests:** `make test`
      * Verifies that decoders correctly parse hex strings into JSON.
  * **Stress Test:** `make test-stress`
      * Spins up 50 "Virtual Devices" sending 100 messages/sec each to verify backpressure handling.

-----

## 🤝 Contributing

We need help adding **Decoders** for common hardware (LoRaWAN payloads, Sigfox, Zigbee).
See [CONTRIBUTING.md](https://www.google.com/search?q=../.github/CONTRIBUTING.md) for details.

**Maintainers:** `@novaeco-tech/maintainers-enabler-novainfra`