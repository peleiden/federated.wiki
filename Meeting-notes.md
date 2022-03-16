# Meeting 1
- Implement basic federated learning framework
- Investigate influence of different factors 

- Bo Li: 
- MMC master
- Medical imaging 
- Chemical PhD started last year where federated learning is a part of it

- Pretend we have multiple devices
- Interesting: The number of local epochs is important
- Asger's Raspberry Pis
- First up: Implement framework
- Work with small-scale models
- MNIST is a good starting point
- First centralized, then decentralized
- Do your own implementation, but look at other people's stuff
- Create a project plan
- Read some literature

# Meeting 2
## Questions before
- Which use-case could our Raspberry Pi idea simulate? We only have few (10-20) clients, but we simulate weak CPU devices, so it seems we are between two cases: cross-silo (few, powerful) and cross-device (many, weak).
## Notes
- Critical of our learning objectives: Should be more specific, concrete and actionable, more like hypotheses/research questions.
- We simulate cross-device.
- Constant amount of data on each device.
- We can have a larger amount of imagined devices and never choose more than 20 at a time.
- We should motivate using physical devices in learning objevctives
- Could be interesting to compare independent or collective initialization
- We are allowed to use Flower, if we understand
- Distilliation could have small models on devices, large on server 

# Meeting 3

## Agenda

- Demo
- How to subsample more clients than Pis
- MNIST is too easy?
  - Other dataset?
- Learning objectives
- Imbalance

## Notes

- Send out data splits each round
- Need to do multiple experiments to produce clients/performance plot due to variance
- Maybe make task harder with smaller networks?
- Use learning rate decay
- CIFAR-10 might be a better option?
- Distillation could be interesting - smaller models on the server and then combine on server
- Would especially make sense for CIFAR-10 where a larger model would be needed
- What data to use for the server?
- Maybe set aside some data or use synthetic images?
- E.g. CIFAR-10 for small models and CIFAR-100 for distillation
- Or use the unlabeled 80 million tiny images datasete for distillation
- More experiments to understand hyperparameter impact
- Plot loss and accuracy
- Fix global standardization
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