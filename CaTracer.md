## Overview

CaTracer is the first component of CaT's pipeline, which is responsible for collecting I/O events information. 
It runs simultaneously with the targeted system, observing requests from the different components and storing them as events in a log file (CaTlog). 

<p align="center">
  <img width=150 src="https://github.com/taniaesteves/CAT/blob/contentFalcon/catracer/CATracer-architecture.png">
</p>

## Components

Its design is composed of three main components: 
* ___Collector___: resorts to kernel-level tracing facilities for intercepting the context (e.g., type of event, timestamp, PID) and content (data buffers) of applications' requests.
* ___Handler___: parses the collected information into events and saves them to a CATlog file.
* ___SigComp___: generates signatures by computing hash sums of requests content.

## Implementations

CaTracer has two different implementations:

* [CatStrace](https://github.com/dsrhaslab/catstrace/wiki): Strace-based tracer implemented in Python
* [CatBpf](https://github.com/dsrhaslab/catbpf/wiki): eBPF-based tracer implemented in GO