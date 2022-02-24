## Learning objectives draft

- Apply federated learning techniques using seperated, physical devices
- Analyze runtime performance scaling using different methods and number of devices
  - Types of scalings:
    - Number of devices
    - Method for merging gradients
    - Data distribution
  - Measures:
    - Accuracy
    - Time
- Discuss limitations and applicability of the approaches explored

## Loose order of operations

- Research current techniques and frameworks
- Setup centralized learning pipeline
  - Develop model
  - Access data
- Develop distributed learning framework
  - Send model and updates through http
  - Receive updates and combine gradients
  - Local updates
  - Distribution of data
- Setup physical devices
  - Prepare SD card image
  - Port-forwarding
  - Have servers running
- Do experiments
  - Benchmark
  - Test different number of devices
  - Explore methods
- Document project
  - Poster
  - Report

