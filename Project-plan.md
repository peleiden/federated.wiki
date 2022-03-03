## Learning objectives

- Implement FedAvg on a federation of physical devices, analyzing the impact of device amount and number of local epochs on convergence time. 
- Implement further aggregation schemes including distillation-based methods and compare their robustness against imbalanced and noisy device data.
- Compare our experimental setup with real-world Federated Learning (FL) usecases, discussing practical challenges faced and FL's impact on user privacy and safety.

## Plan

- Research current techniques and frameworks
  - Answer questions:
     - What problems (e.g. data imbalance, communication latency) are highlighted in FL literature?
     - What aggregation methods are interesting?
  - Get inspired by existing frameworks
- Setup centralized learning baseline on MNIST
  - Choose a model
  - Get easy pipeline for handling dataset
- Develop distributed learning communication framework
  - Implement local FedAvg
  - Send model and updates through HTTP
  - Receive updates
  - Perform local updates
  - Distribute data
- Setup physical devices
  - Get access to maximal number of Raspberry Pi's
  - Prepare SD card image
  - Setup port-forwarding
  - Make over-the-air updating run
  - Have servers running
  - Make devices robust to errors/reboots
- Perform explorative experiments
  - Setup benchmark pipeline: When do we consider convergence?
  - Perform testing of number of devices, number of local epochs following the approach of original FL paper 
  - Identify and carry out interesting data experiments e.g. data imbalance
- Document results
  - Poster
  - Report

