# ICS_SOAR

A [Soar](https://soar.eecs.umich.edu/) agent that monitors a virtual or augmented reality system for signs of cybersickness. It reads system data from the Soar input link and reports a cybersickness check and level on the output link.

## How it works

The agent (`cybersickness-monitor`) compares incoming readings against thresholds set in `operators/initialize.soar`:

| Parameter | Value |
|---|---|
| Latency, upper threshold | 70 |
| Latency, lower threshold | 20 |
| Frame rate problem threshold | 30 |
| Optic flow threshold | 1 |

Rules in `hardware/` check latency, frame rate and optic flow, alone and in combination. Rules in `software/` hold the software side checks. A latency above the upper threshold proposes the "incapacitated" level, and a latency above the lower threshold proposes the "affected" level.

## Layout

```
load.soar                  entry point, sources everything below
top-level.soar             proposes the initialize operator
settings.soar              decision and wait settings
operators/initialize.soar  thresholds and output link setup
hardware/                  hardware violation checks and their operators
software/                  software checks and tasks
```

## Running

Load `load.soar` in a Soar kernel or the SoarJavaDebugger, then connect a system that writes `^systemdata` (with `^sys-latency` and the other readings) to the input link.

## Background

This agent supports formal modeling of cybersickness in AR/VR systems. The original agent comes from [CandiceChambers1/ICS_SOAR](https://github.com/CandiceChambers1/ICS_SOAR), and the hardware checks were extended here.
