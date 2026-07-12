# OSA Produce Grading

An open-source computer vision grading station for small farms, built on Raspberry Pi 5.

## The Problem

Manual produce grading is slow, inconsistent, and operationally expensive for small farms.
Commercial grading systems require capital investment and technical infrastructure that most
small operations cannot support. Inconsistent grading creates downstream problems for
direct-market sales, CSA pack-outs, and food safety documentation.

Open Source Ag Produce Grading provides a low-cost, deployable grading station that brings machine vision
grading within reach of independent farms and farm cooperatives.

## System Overview

A Raspberry Pi 5 sits at the sorting table. A Pi Camera Module 3 photographs each item
or tray as it passes. A locally-running YOLO model (YOLOv8n compiled to NCNN) grades the
produce and writes the result to a SQLite database. A FastAPI server with an HTMX frontend
gives farmworkers a mobile-first interface to trigger captures and review results without
leaving the table.

Grading records are encoded in CBOR and transmitted over LoRaWAN (SX1276 radio or
RAK2287 HAT) to a gateway Pi running ChirpStack v4. Lot-level origin records are
attached as JSON-LD for downstream traceability and data interoperability.

Results sync with USDA wholesale price indices for small and mid-sized farms to directly negotiate with buyers.

[Camera] → [Pi 5 / YOLO Inference] → [SQLite] → [FastAPI / HTMX UI]
↓
[CBOR Encoder]
↓
[LoRaWAN / SX1276]
↓
[Gateway Pi / ChirpStack v4]

## Hardware Requirements

| Component | Notes |
|---|---|
| Raspberry Pi 5 (4GB or 8GB) | Primary inference and serving node |
| Pi Camera Module 3 | Wide or standard; connected via CSI ribbon |
| LoRa HAT | SX1276-based module or RAK2287 HAT |
| MicroSD card | 32GB minimum, A2-rated recommended |
| Power supply | Official Pi 5 27W USB-C adapter |
| Enclosure (optional) | Weatherproof case for outdoor sorting environments |

A second Raspberry Pi (any model with Ethernet) acts as the LoRaWAN gateway running
ChirpStack v4. See `docs/hardware_setup.md` for wiring and OS configuration.

## Quick Start

> Full commands will be filled in as the project reaches stable proof-of-concept.
> See `docs/hardware_setup.md` for the current setup walkthrough.

### 1. Flash and configure Raspberry Pi OS Lite
### 2. Clone this repository
### 3. Install dependencies
### 4. Configure environment variables
### 5. Initialize the database
### 6. Run inference on a test image
### 7. Start the farmworker UI

## Training Your Own Model

The `training/` directory contains a reproducible pipeline for fine-tuning YOLOv8 on
produce datasets from Roboflow Universe. See `training/dataset.yaml` for the current
dataset configuration and `training/train.py` for training parameters.

Exported NCNN weights are placed in `models/` for deployment to the Pi.

## Project Status

**Active development — proof of concept.**

The current focus is a working single-variety grading demo on-device.

See `NOTES.md` for recent session progress and open questions.

## Contributing

This project is open to collaboration. If you are working on similar problems —
farm-scale computer vision, LoRaWAN agricultural telemetry, or open food traceability —
open an issue or start a Discussion. Pull requests welcome.

Contact: open a GitHub Issue or reach out via [@KellyOpenSource.ag](https://github.com/KellyOpenSource).

## License

MIT License. See `LICENSE` for full text.


