<h1 align="center">Seismic Analysis Platform</h1>

<p align="center">
  Distributed stream-processing platform for real-time seismic signal monitoring.
</p>

<p align="center">
  <img src="docs/dashboard-screenshot.png" width="900" alt="Seismic dashboard screenshot">
</p>

## Overview

This university project implements a distributed seismic-analysis platform. The system consumes real-time measurements from a simulator, forwards the stream through a broker, performs FFT-based event classification, stores detected events in MySQL and exposes live monitoring through an API gateway and dashboard.

The project focuses on service decomposition, stream handling, replication, failover-oriented routing and practical deployment with Docker Compose.

## Architecture

<p align="center">
  <img src="docs/booklets/architecture.jpg" width="850" alt="Seismic platform architecture">
</p>

Main components:

- `broker`: asynchronous fan-out service for incoming sensor streams.
- `processing-replica`: replicated FFT/event-classification service.
- `db`: MySQL persistence layer.
- `gateway`: single HTTP/SSE entry point for dashboard and clients.
- `dashboard`: frontend for real-time and historical monitoring.

## Repository Structure

- `source/`: Docker Compose stack and service source code.
- `docs/`: student documentation, slides, contracts, runbook, mockups and diagrams.

## Required External Asset

The simulator Docker image is a provided course artifact and is not included in this public repository. Load it locally before starting the stack:

```bash
docker load -i seismic-signal-simulator-oci.tar
```

Expected image tag:

```text
seismic-signal-simulator:multiarch_v1
```

## Run

```bash
cd source
docker compose up --build
```

Main local endpoints:

- Gateway: `http://localhost`
- Dashboard: `http://localhost:3000`
- Simulator: `http://localhost:8080`

## Documentation

The `docs/` folder contains the original student documentation, API/docker contracts, slides and demo runbook.
