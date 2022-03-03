# Agenda

- Demo
- How to subsample more clients than Pis
- MNIST is too easy?
  - Other dataset?
- Learning objectives
- Imbalance

# Notes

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
