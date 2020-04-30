The following features are considered:

- [ ] Re-introduce calendar queue and ladder queue
- [ ] Merge DPDEMAS (agent-based models)
- [ ] Tracers
- [ ] Typed ports
- [ ] Runtime checks on port values
- [ ] Distributed simulations
  - [x] MPI bindings (see [mpi.cr](https://github.com/RomainFranceschini/mpi.cr/))
  - [x] Model serialization
  - [ ] Disallow symbols as names
  - [ ] Allow reading external inputs from IO (file e.g. CSV, socket)
  - [ ] Forward external outputs to IO
  - [ ] Implement conservative approach
  - [ ] Implement `TimeSequence` to record past events
  - [ ] Implement optimistic approach
- [ ] Parallel simulations? (negative speedup with // simultaneous events most of the time)

*** 

Thanks for reading the docs!
Checkout the [API](https://romainfranceschini.github.io/quartz/)