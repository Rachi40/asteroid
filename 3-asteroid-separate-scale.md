Title: Scale the outputs of separate for each batch item
Repository: asteroid-team/asteroid, into master
Branch: fix/separate-batch-scale

---

`torch_separate` scales the estimated sources to the level of the input. It uses one factor for the whole batch, which causes two problems:

- **Batches:** the level of an output depends on the other items. With a loud and a quiet recording in one batch, the loud one sets the factor for both. Separating the same recordings one at a time gives other levels.
- **Silence:** when the model returns silence for a silent input, the factor is 0 divided by 0, and the whole output is NaN.

The factor is now computed for each item of a `[batch, n_chan, time]` input, and silent outputs stay silent. Inputs with 1 or 2 dimensions hold one recording and are scaled as before, and so are batches of 1. `numpy_separate` and `file_separate` use the same function.

The new tests in `tests/models/models_test.py` check that a batch gives the same result as its items one by one, and that silence stays finite. They fail on master. I ran the tests of that file that cover `separate`. They pass, except `test_dprnntasnet_sep_from_hf`, which needs a download from Hugging Face that my machine can't reach.

Assisted by Claude Code
