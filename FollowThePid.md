# Welcome to the followThePid wiki!

**followThePid** is a Python library designed to **monitor CPU usage and energy consumption** of a running process identified by its PID.
It integrates with **hardware power interfaces** such as **Intel RAPL** (on Linux) and **powermetrics** (on macOS) to provide accurate, per-sample energy readings.

It aims to provide a lightweight, scriptable way to observe the energy footprint of code execution — ideal for profiling, benchmarking, and energy-aware research.

# Overview

When you run: 
```python
from followThePid import FollowThePid

monitor = FollowThePid(cmd="python my_script.py", sampling_interval=0.2)
monitor.monitor()
```
followThePid launches the process, tracks it (and its child processes), and periodically collects system metrics.

Each sample corresponds to a snapshot in time that includes:

* Process-level CPU usage (% [0,1])
* System-wide CPU usage (% [0,1])
* Estimated energy consumption (Joules)

# Architecture
The library is structured into modular components, each with a specific responsibility:

| Component | Role | Description |
|------------|------|-------------|
| **FollowThePid** | Controller | Starts or attaches to a process, controls the sampling loop |
| **CPUManager** | CPU metrics | Collects per-process and system CPU utilization using `psutil` |
| **Device** | Energy interface | Reads energy counters from hardware sources |
| **MetricsHandler** | Storage & output | Stores, aggregates, and exports samples to CSV or Pandas DataFrame |

This modular design allows developers to extend or replace components depending on the platform or research needs.

# Monitoring Loop
Once initialized, FollowThePid enters a continuous sampling loop that repeats at a **fixed sampling interval** (e.g., 0.1 s).
At each iteration, the following steps occur:

1. **CPU measurement**
The CPUManager queries psutil for the CPU usage of the target process and all its descendants. It sums up the usage, normalizes it by the number of logical cores, and returns a value between 0 and 1 (e.g., 0.35 = 35 % CPU).

2. **System measurement**
The same manager collects the total system CPU usage, useful for understanding relative load or idle conditions.

3. **Energy reading**
The Device class reads instantaneous energy from the hardware interface: on **Linux/Intel**, it accesses `/sys/class/powercap/intel-rapl:*/energy_uj`, on **macOS**, it uses the `powermetrics` utility via system call. Values are measured in microjoules (µJ) and then converted to Joules.

4. **Metric storage**
A MetricSample object is created containing all the data from that instant
```python
MetricSample(
    pid=1234,
    cpu_PIDs=0.72,
    cpu_system=0.58,
    energy=420000.0
)
```
These samples are accumulated by the MetricsHandler.

5. **Termination**
The loop continues until the process ends naturally, or a user-defined timeout is reached.
At the end of execution, the Device is safely closed and all data are ready to be exported.

# Estimation Strategy
**followThePid** does not directly measure process-specific power. Instead, it correlates per-process CPU utilization with the total CPU package energy.
The energy consumed between two samples ΔE is estimated as:
```
ΔE_process ≈ (CPU%_process / CPU%_system) × ΔE_total
```
This heuristic assumes energy usage scales approximately linearly with CPU utilization, which is a reasonable approximation for CPU-bound workloads.

Limitations:
* Background processes can influence accuracy.
* The model assumes homogeneous core power draw.
* It does not account for GPU or I/O activity.
* Measurements require root privileges to access hardware energy counters.

Despite these, the approach is sufficient for relative energy comparison between runs or code variants.

# References
* [Intel RAPL Interface Documentation](https://web.eece.maine.edu/~vweaver/projects/rapl/)
* [Apple powermetrics Guide](https://www.unix.com/man_page/osx/1/powermetrics/)
* [psutil Documentation](https://psutil.readthedocs.io/en/latest/)

