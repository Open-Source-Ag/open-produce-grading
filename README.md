# Open Produce Grading

**English:** [OpenProduceGrading.org](https://OpenProduceGrading.org) | **Español:** [ClasificacionDeCosecha.org](https://clasificaciondecosecha.org)

An open-source, camera-based grading station for small and mid-sized farms, built on Raspberry Pi.

**Status: Partly built, on hold until spring 2027.** Raspberry Pi and camera hardware are in hand, and early setup work has started. Development resumes in spring 2027.

## The problem

Manual produce grading is slow and inconsistent. Commercial grading systems require capital investment and technical support that most small farms cannot carry. Inconsistent grading creates problems for direct-market sales, CSA pack-outs, and food safety records.

## What we are building

A Raspberry Pi sits at the sorting table. A camera photographs each item or tray. A grading model running on the Pi, with no cloud connection, grades the produce and saves the result locally. A simple phone-friendly screen lets farmworkers start captures and review results without leaving the table.

Planned: grading results paired with USDA weekly market prices, so small and mid-sized growers can negotiate with buyers using the same grades the market uses.

## Hardware

- **In hand:** Raspberry Pi, Pi camera module
- **Planned:** microSD storage, power supply, and a weatherproof enclosure for outdoor sorting areas

## Roadmap

1. Single-variety grading demo on the Pi
2. Field trials at the sorting table on our farm
3. USDA market price pairing
4. Bilingual build guide and parts list

## How we work

We test in real farm conditions, not a clean lab, and we publish what works and what fails. See the [Open Source Ag profile](https://github.com/Open-Source-Ag) for our approach.

## Get involved

Open an issue if you work on farm-scale computer vision, produce grading, or small-farm market access. Contact: Kelly@OpenSourceAgriculture.org

## License

MIT License. See `LICENSE`.
