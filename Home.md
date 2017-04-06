The Multi-Thread Adaptive Optics Simulator (MAOS) is a time domain end-to-end adaptive optics system simulator. It has the capability of simulating most astronomical adaptive optics systems, such as conventional single conjugate AO (SCAO), multi-conjugate AO (MCAO), laser tomography AO (LTAO), multi-object AO (MOAO), and ground layer AO (GLAO). 

See the [[Introduction]] page, the [AO4ELT2 Paper on MAOS](https://github.com/downloads/lianqiw/files/maos_gpu.pdf), and the [SPIE paper](https://github.com/lianqiw/files/raw/master/Wang_SPIE2012_GPU.pdf) for an overview of MAOS. The user can either [[Compile the Code]] or [download](https://github.com/lianqiw/maos/releases) precompiled binaries for Linux, Mac, or Windows.  [[Running simulations]] are done via command line after [[Simulation Parameters]] are prepared. [[Misregistration]] of the DM and WFS can be simulated. The [[Simulation Results]] are saved into the output folder, including [[Geometry Data]], and [[Telemetry Data]]. 

In order to develop new functionality or fix bugs in MAOS, please follow the [[Programming Guidelines]]. [[C Fundementals]] gives an incomplete introduction to array and pointers in C. The performance can be improved by [[Profiling MAOS]]. 

Some benchmarking results using the TMT NFIRAOS (30 m aperture, 6 LGS, dual order 60x60 DM):

* Dual Intel Xeon W5590 at 3.33 Ghz: 1.3 s per time step with 8 threads.
* Intel Core i7-2600 at 3.4 Ghz: 1.9s per time step with 4 threads.
* Intel Core i7-2600 at 3.4 Ghz: 1.67s per time step with 8 hyper threads (4 physical cores).
* Nvidia GTX 580 GPU: 0.2s per time step
* 8x Nvidia GTX 580 GPU: 0.03s per time step

Author: Lianqi Wang at TMT International Observatory LLC (www.tmt.org)

The source code can be obtained in http://github.com/lianqiw/maos