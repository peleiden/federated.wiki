# Meeting 1
- Implement a basic federated learning framework
- Investigate the influence of different factors 

- Bo Li: 
- MMC master
- Medical imaging 
- Chemical PhD started last year where federated learning is a part of it

- Pretend we have multiple devices
- Interesting: The number of local epochs is important
- Asger's Raspberry Pis
- First up: Implement the framework
- Work with small-scale models
- MNIST is a good starting point
- First centralised, then decentralised
- Do your implementation, but look at other people's stuff
- Create a project plan
- Read some literature

# Meeting 2
## Questions before
- Which use-case could our Raspberry Pi idea simulate? We only have a few (10-20) clients, but we simulate weak CPU devices, so it seems we are between two cases: cross-silo (few, powerful) and cross-device (many, weak).
## Notes
- Critical of our learning objectives: Should be more specific, concrete and actionable, like hypotheses/research questions.
- We simulate cross-device.
- Constant amount of data on each device.
- We can have a more significant amount of imagined devices and never choose more than 20 at a time.
- We should motivate using physical devices in learning objectives
- Could be interesting to compare independent or collective initialisation
- We are allowed to use Flower if we understand
- Distillation could have small models on devices, large on server 

# Meeting 3

## Agenda

- Demo
- How to subsample more clients than Pis
- MNIST is too easy?
  - Other datasets?
- Learning objectives
- Imbalance

## Notes

- Send out data splits each round
- Need to do multiple experiments to produce clients/performance plots due to variance
- Maybe make tasks harder with smaller networks?
- Use learning rate decay
- CIFAR-10 might be a better option?
- Distillation could be attractive - smaller models on the server and then combined on the server
- Would especially make sense for CIFAR-10, where a larger model would be needed
- What data to use for the server?
- Maybe set aside some data or use synthetic images?
- E.g. CIFAR-10 for small models and CIFAR-100 for distillation
- Or use the unlabeled 80 million tiny images dataset for distillation
- More experiments to understand hyperparameter impact
- Plot loss and accuracy
- Fix global standardisation
- Maybe apply augmentation to CIFAR-10

# Meeting 4
- Run with higher local epochs and look for overfitting
- Create extreme Dirichlet dividing labels completely
- Next steps:
- Loss plots
- Make Dirichlet work
- Make run on Raspberry Pi's
- Possibly distillation

# Meeting 5
## Pies
- Asger shows images; Bo seems impressed.

- Bo suggests it might be something that isn't deleted after each round.
- Code had to be less elegant if the Python interpreter had to be restarted each time.
- Is there a way to communicate round in bash:
- Seems the best solution would be to do it in python because of overhead
- We need the server that runs on each pie24

- It could be something with the network connection.

- **Concerns about the non-linear data rate scaling**
Asger suspects the reason is that they are all connected through wifi, and the personal switch we're using has some limitations.

- Bo will ask if we can borrow ethernet cables and a switch for the 20 pies.

- A lot of the weird bottlenecks are not too unrealistic compared to a real-life scenario?
Bo agrees.

- We can look at the convergence and not necessarily.

- We might want a threshold on how long a pie can use to train before the model from them is no longer accepted.
Asger does not think it would help, as many of the devices are slow together, and the threshold would mean we have to discard a lot of the results.

- Bo thought that if we can show that the accuracy is not affected a lot if we cut off a couple of clients, the result will not change significantly.

- Bo agrees that the interesting experiments would be with small alpha values, but we might also want to do experiments with different alpha values to see the imbalance in accuracy performance.

# Meeting 6
- Data rate over Wi-Fi vs Ethernet could be interesting as a way to look into a global bottleneck
- Nice main plot: accuracy vs communication time
- Maybe remove time on the server from time plots
- Use HPC for experiments
- We should get similar accuracy to centralised learning
- Run data scale experiments with more data
- Memory leak: We don't know why: Keep debugging
- Batchnorm distillation
- Look at the reproduction of table 1: Use a more extensive model! 
- Short literature review
- Prepare ideas for experiments to run

# Meeting 7
## Agenda
- Søren worked on a memory leak (it is not a leak), so we are ready for experiments
- Distillation: Heterogenous models
- Noise
- How to plot local test accuracies

## Notes
- No memory leak, but reduce the batch size to 32
- Ready for experiments using FedAvg
- Distillation still does not work
  - ResNet experiments
  - With many local epochs, FedDF is faster to converge, but they converge to the same
  - Cannot run ResNet on Pies, as it is too big
  - Much poorer performance than the paper
  - Something is probably missing, or there is a bug in the implementation
  - Asger and Gustav will look at the code for mistakes
- Heterogeneous architectures would be cool
  - How to train???
  - Counterintuitive: Many small teacher networks with one big student
  - Start with the same architecture, then try different student architecture
- Plot local test accuracy with both local epochs and comm rounds on the x-axis
- Noise does not work
  - Should be scrambled labels instead
  - Scramble some % of labels on a set number of devices
  - Use a set % of scrambled labels and vary the number of noisy devices
  - Maybe use centralised learning to decide %, but probably not choose too high a percentage
- Experiments
  - See wiki
  - Probably run each experiment three times
  - Motivation for each experiment
  - Only run a number of clients and local epochs experiments on the Pies, as timings are needed
  - Then, the rest can be run on GPUs

# Meeting 8
- Ensemble paper: Gradient clipping and cosine annealing
- Mention limitations and specify them; do not conclude too much
- For noisy clients, if you want to plot over time, maybe include several bad clients each round
- Cool accuracy plot: What about training accuracy on top of it?

# Meeting 9
- Ran multiple experiments over noisy clients. With 100% noise per noisy client, the curve makes sense, but with 50% noise, the curve never really falls. Let's use 100% noise as "noisy clients", and 50% is just an extra experiment.
- For accuracy "hair" plot, we need to investigate the bottom ones; choose one comm. round and plot sampled distributions and local test accuracy.
- Oral exam: Presentation was a poster session on PC + explanation. We don't know anything this year.

# Meeting 10
- Fewer local epochs might be better in terms of test accuracy
  - Right now, the reason 80 might be performing poorly is not enough regularisation, so the smaller models overfit a lot more.
  - Might be a case of a small model and a minuscule dataset for each of the clients.
- Wifi comparison is essential to show that the additional communication overhead is only present on the small local epochs such as `epoch=1`.
- Experiments should be repeated, also on pies, to avoid any weird random bias.
- On the topic of convergence by time graph: In the main report, show one clean graph that is easily digestible and move the rest into the appendix.
- On the topic of wired v wifi. If the difference is significant, show both plots. If there is no significant difference between the plots, don't.
- Use minutes instead of seconds in time plots.
- Error in the splitting of the data. The amount of total data is not high enough.
- Something wrong with the algorithm. Should take care of oversampling, something about unintuitive.
- Should put all numbers in the same table.
- Use \resizebox{} latex-function.
- Make a margin between columns in the table.
- We still don't know a lot about the exam.