Title: Keep the scheduler state when plotting the learning rates
Repository: asteroid-team/asteroid, into master
Branch: fix/scheduler-plot-state

---

`plot()` and `as_tensor()` of the schedulers change the learning rates of the training that follows.

`as_tensor` runs the scheduler itself and then sets `step_num` to 0. `DPTNetScheduler` also counts epochs, and that count is not reset. With 1000 steps per epoch, the default `plot()` leaves it at epoch 100, so the decay starts from there. After 5000 training steps, the learning rate is 0.00014 instead of 0.00038. When `plot()` is called during training, both schedulers also start their warmup again.

`as_tensor` now restores the state after computing the values. For this, `DPTNetScheduler` computes the epoch from the step number, which gives the same learning rates as counting.

`start` was also ignored: `as_tensor(30, 100)` returned the first 70 values instead of the last 70. It now returns the values from `start` to `stop`.

The new tests in `tests/engine/scheduler_test.py` compare the learning rates with and without a call to `as_tensor`. 5 of the 6 new cases fail on master. I ran that file, and all 9 tests pass.

Assisted by Claude Code
