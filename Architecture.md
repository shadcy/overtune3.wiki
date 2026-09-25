# Architecture

Overtune3 is built as a layered system with a clean separation between the graphical interface and the signal-processing engine.

## High-level structure

```text
Overtune3
├── Qt 6 / QML application
│   ├── Design controls
│   ├── Plotting and visualization
│   ├── Simulation tools
│   ├── Export workflows
│   └── Settings and preferences
│
├── DSP engine
│   ├── Filter specification
│   ├── Coefficient generation
│   ├── Frequency analysis
│   ├── Signal processing
│   └── Code export
│
└── Data flow between UI and engine