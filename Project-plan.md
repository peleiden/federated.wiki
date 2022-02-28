## Learning objectives

- Implement FedAvg on a federation of physical devices, analyzing the impact of device amount and number of local epochs on convergence time. 
- Implement further aggregation schemes including destillation-based methods and compare their robustness against imbalanced and noisy device data.
- Compare our experimental setup with real-world Federated Learning usecases, discussing practical challenges faced and technical limitations of simple Federated Learning implementations.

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
  - Send model and updates through http
  - Receive updates
  - Perform ocal updates
  - Distribute data
- Setup physical devices
  - Get access to maximal number of Raspberry Pi's
  - Prepare SD card image
  - Setup port-forwarding
  - Have servers running
- Perform explorative experiments
  - Setup benchmark pipeline: When do we consider convergence?
  - Perform testing of number of devices, number of local epochs following the approach of original FL paper 
  - Identify and carry out interesting data experiments e.g. data imbalance
- Document results
  - Poster
  - Report

