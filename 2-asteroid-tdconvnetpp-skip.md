Title: Fix TDConvNetpp without skip connections
Repository: asteroid-team/asteroid, into master
Branch: fix/tdconvnetpp-without-skip

---

The docstring of `TDConvNetpp` says that `skip_chan` can be 0 or `None` to leave out the skip connections. In that case each `Conv1DBlock` returns one tensor, but `forward` unpacks it as two with `residual, _ = tcn_out`. Python then splits the tensor along the batch axis:

- **Batch of 2:** nothing fails, but the residual of the first item is added to both items. The masks of the second item depend on the first one.
- **Any other batch size:** it raises a `ValueError`.

The existing test uses a batch of 2 and only checks the shape, so it passes on master.

`forward` now uses the tensor as it is, like `TDConvNet` does. The new test checks for batches of 1, 2 and 3 that each item gets the same masks and weights as when it is passed alone. It fails on master without skip connections. I ran `tests/masknn/convolutional_test.py`, and all 33 tests pass.

Models that were trained without skip connections and with a batch of 2 learned with the mixed-up residuals, so their outputs will change.

Assisted by Claude Code
