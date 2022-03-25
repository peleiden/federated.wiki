## Learning objectives

- We should implement FedAvg on a federation of physical devices, analyzing the impact of device amount and number of local epochs on convergence time.
- We should empirically evaluate further aggregation schemes including distillation-based methods, comparing their robustness against imbalanced and noisy device data.
- We should be able to compare our experimental setup with real-world Federated Learning (FL) usecases, and discuss practical challenges faced and FL's impact on user privacy and safety.

## Project description
Federated Learning (FL) is emerging as a crucial mechanism for assuring user privacy in large-scale machine learning.
In this project, we investigate FL compared to centralized learning on CIFAR-10 and MNIST.
Focusing on practical challenges of FL, we develop code for managing a federation of 20 physical Raspberry Pi's reachable from anywhere as a simulation of real-world edge devices.
On this setup, we implement the foundational FL algorithm, FedAvg, and test its' final performance and convergence time efficiency when varying the number of devices available and the amount of local work performed on each device.
Robustness is tested by introducing non-iid. device data distributions and adding image noise on a subset of clients.
Finally, we investigate how these robustness tests are handled by the more flexible aggregation scheme, FedDF, employing ensemble distillation.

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

