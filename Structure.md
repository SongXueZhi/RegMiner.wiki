# Overview
## Project structure
![Regminer structure](./images/Regminer.png)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Figure o1. Project structure

- **ProjectSelect**: Project filter module
- **miner**: algorithm core module
- **pre compile**: pre-compiled module
## ProjectSelect
![project select](../RegMiner.wiki/images/Project_select.png)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Figure o2.project_select module hierarchy

Immediately sample the project's commit to determine whether it can be compiled, 1) determine the project compilation time after multiple compilations, and 2) sample the project to determine whether it can be compiled all the time.
## Miner
![miner](./images/miner.png)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Figure o3 The module hierarchy of miner