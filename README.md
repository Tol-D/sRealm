# Introduction

This work contains two prototypes: a functionality prototype and a performance prototype. 
The source code link is  [https://pan.baidu.com/s/1ZWHb73MiF3kt4u-ZylD2uA](https://pan.baidu.com/s/1ZWHb73MiF3kt4u-ZylD2uA)  5vry.

## Functionality Prototype

This prototype runs on the ARM Fixed Virtual Platform (FVP). 
We refer to the [official ARM tutorial](https://learn.arm.com/learning-paths/servers-and-cloud-computing/rme-cca-basics/rme-cca-fvp/) to implement the prototype on the FVP. 

We provide the following items

- The ```linux``` folder is the source code of Host in the normal world.
- The ```rmm``` folder is the source code of the RMM. 
- The ```tf-a``` folder is the source code of the Monitor. 
- The ```build-scripts``` folder contains multiple scripts to rebuild the software. 


## Performance Prototype

The performance prototype runs on a Radax Rock 5B board equipped with an 8-core processor (4-core Cortex-A76 and 4-core Cortex-A55), 16GB RAM, and a 64GB eMMC module.
 We implement it by modifying the [OPENCCA](https://opencca.github.io/) performance prototype.


We provide the following items

- The ```linux``` folder is the source code of Host in the normal world.
- The ```tf-rmm``` folder is the source code of the RMM. 
- The ```trusted-firmware-a``` folder is the source code of the Monitor. 

