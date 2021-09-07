## Overview

The CaSolver module is responsible for analyzing the content of each event, which can either be signatures (hash sums) or full data buffers.

<p align="center">
  <img width="400" src="https://github.com/dsrhaslab/cat/blob/main/imgs/CaSolver-architecture.png?raw=true">
</p>

## Components

It is composed of two submodules:
* **_Signature Computation (SigComp)_**: used the _MinHash_ algorithm to compute hash sums of the full data buffers. Only used in case events signatures are not provided.
* **_Data Analysis (DataAnalysis)_**: applies data similarity estimation algorithms (_LSH_) to find events with a high probability of operating over the same data flow.

The CaSolver adds the inferred similarity information (_i.e._, a list of similar events) to the original trace data (provided by [Falcon-Solver](https://github.com/dsrhaslab/cat/wiki/Falcon-Solver)), and output a new file to fed to [Falcon-Visualizer](https://github.com/dsrhaslab/cat/wiki/Falcon-Visualizer).


## Implementations

CaSolver has two implementations:

* [casolver-go](https://github.com/dsrhaslab/cat/wiki/CaSolver-Go): CaSolver implemented in Go. To use with traces collected by the [CatBpf](https://github.com/dsrhaslab/catbpf/wiki) tracer.
* [casolver-py](https://github.com/dsrhaslab/cat/wiki/CaSolver-Py): CaSolver implemented in Python. To use with traces collected by the [CatStrace](https://github.com/dsrhaslab/catstrace/wiki) tracer.
