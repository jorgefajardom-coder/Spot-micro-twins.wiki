# Wiki · The Spot Micro's brain

> 🌐 **English** · [Español](Cerebro)

> The Spot Micro explores a cave piloted by the **complete brain of a fruit fly**
> (*Drosophila melanogaster*): the **138,639 neurons** and **~15 million
> connections** of the FlyWire v783 connectome, simulated neuron by neuron on the
> GPU **8.3 times faster than real time**.

This wiki explains the whole "brain" side of the project: where the data comes
from, which equations are simulated, how the CPU and GPU simulators are written,
**how we went from 740 s to 3.6 s** on the same experiment, how we know the result
is still correct, and how the fly's decisions end up moving the robot's legs.

> **Scope:** for now the fly brain pilots the **simulated** robot only (the cave
> viewer). The physical Spot Micro is driven from the GUI and **carries no mission
> sensors** (gas, temperature, LiDAR): they were left out on purpose so the platform
> can be adapted to different projects. See
> [from simulation to the real robot](Brain-10-from-simulation-to-the-real-robot).

![The Spot exploring the cave with the fly brain](https://github.com/jorgefajardom-coder/Spot-micro-twins/raw/main/docs/assets/spot_brain.gif)

---

## Pages

| # | Page | What it covers |
|---|---|---|
| 1 | [The connectome](Brain-01-connectome) | The FlyWire data, the weight matrix and how neurons are looked up |
| 2 | [The LIF model](Brain-02-lif-model) | Each neuron's equations, the parameters and why they were chosen |
| 3 | [The CPU simulator](Brain-03-cpu-simulator) | `lif.py`: numba, branch-free loop, event-driven propagation |
| 4 | [The GPU simulator](Brain-04-gpu-simulator) | `lif_gpu.py`: CUDA kernels, `atomicAdd`, CUDA Graphs |
| 5 | [**How we cut the time**](Brain-05-cutting-the-time) | Every optimization, one by one, with numbers |
| 6 | [Validation against the original](Brain-06-validation) | r = 0.999 against Shiu et al.'s Brian2 and the two details that had to match |
| 7 | [The pilot: from sense to muscle](Brain-07-pilot) | Which neurons are stimulated, which are read, and how that becomes forward speed and turning |
| 8 | [Watching the brain live](Brain-08-visualization) | The 3D panel: morphology, activity, synapses and its performance |
| 9 | [Tools, tests and glossary](Brain-09-tools-and-glossary) | `probe.py`, the 673-type sweep, `benchmark.py`, `figures.py`, the tests and vocabulary |
| 10 | [From simulation to the real robot](Brain-10-from-simulation-to-the-real-robot) | What it pilots today, why sensors were left out and how it would connect |
| 11 | [Tutorial: adding a new behaviour](Brain-11-adding-a-behaviour) | Step by step: backing away from a cliff using a real circuit |
| 12 | [Troubleshooting](Brain-12-troubleshooting) | GPU not detected, slow viewer, slow startup, memory, data |
| 13 | [Limitations and future work](Brain-13-limitations-and-future-work) | What the model and the integration don't do, and where to go next |

If you only read one, read **[5 · How we cut the time](Brain-05-cutting-the-time)**.

---

## The brain in one picture

```mermaid
flowchart LR
    subgraph Data["Data (once, at startup)"]
        FW["FlyWire v783<br/>Connectivity_783.parquet"] --> CM["connectome.py<br/>CSC matrix 138,639 × 138,639"]
        AN["neuron_annotations.tsv<br/>type, side, class"] --> CM
    end
    subgraph Loop["Every frame (~40 ms)"]
        S["Robot senses<br/>gas · heat · walls · threats"] --> E["pilot.encode()<br/>Hz per group of visual neurons"]
        E --> B["Brain.run(40 ms)<br/>400 steps of 0.1 ms<br/>138,639 LIF neurons"]
        B --> D["pilot.step()<br/>descending neuron rates"]
        D --> C["vx (forward), wz (turn), escape"]
    end
    CM --> B
    C --> G["gait.py → kinematics.py<br/>12 servos"]
```

The fly is the **brain** (it decides to walk forward, turn, flee or back up) and
`gait.py` is the **spinal cord** (it turns that decision into a four-legged gait).
Only two numbers pass between them: `vx` and `wz`.

---

## Key figures

| | |
|---|---|
| Simulated neurons | **138,639** (the whole central brain and optic lobes) |
| Connections | ~15 million neuron→neuron pairs, with sign and synapse count |
| Integration step | **0.1 ms** (as in the original paper) → 10,000 steps per simulated second |
| GPU speed (RTX 4060 Laptop) | **8.3× real time** (~12 µs per step) |
| CPU speed (i7-12650H) | 0.29× real time (~345 µs per step); without a GPU the pilot uses `dt = 0.5 ms` (~1×) |
| Same experiment as the original | **740 s → 3.6 s** (with almost 4× more trials) |
| Fidelity to the original | **r = 0.999** neuron by neuron, slope 1.003 |
| Brain time per viewer frame | ~5 ms of GPU for 40 ms of fly life |

---

## Files

| File | Role |
|---|---|
| [`desktop/fly_brain/connectome.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/connectome.py) | Loads the connectome and finds neurons by type and side |
| [`desktop/fly_brain/lif.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/lif.py) | LIF model + CPU simulator (numba) + `make_brain()` |
| [`desktop/fly_brain/lif_gpu.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/lif_gpu.py) | The same simulator on the GPU (CuPy + CUDA) |
| [`desktop/fly_brain/pilot.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/pilot.py) | Senses → neurons → descending neurons → gait command |
| [`desktop/fly_brain/probe.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/probe.py) | Experiments: stimulate a type and see which descending neurons respond |
| [`desktop/fly_brain/validate_brian2.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/validate_brian2.py) | Neuron-by-neuron comparison with the original `model.py` |
| [`desktop/fly_brain/download_data.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/download_data.py) | Downloads the connectome and annotations (~130 MB) |
| [`desktop/fly_brain/benchmark.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/benchmark.py) | Measures speed, spikes per step, CUDA Graphs and branches |
| [`desktop/fly_brain/figures.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/figures.py) | Generates the wiki's charts |
| [`desktop/fly_brain/download_skeletons.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/download_skeletons.py) | Downloads and simplifies each neuron's shape |
| [`desktop/spot_brain.py`](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/spot_brain.py) | The viewer: robot, 3D brain, map and charts |

To install and run it, see the [fly_brain README](https://github.com/jorgefajardom-coder/Spot-micro-twins/blob/main/desktop/fly_brain/README.md) (Spanish).
