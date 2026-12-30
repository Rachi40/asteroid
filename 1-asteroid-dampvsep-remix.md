Title: Keep the background in the remix of the DAMP-VSEP vocal enhancement task
Repository: asteroid-team/asteroid, into master
Branch: fix/dampvsep-vocal-remix

---

`DAMPVSEPSinglesDataset` with `task="enh_vocal"` and `mixture="remix"` returns a mixture that contains only the vocal.

The dataset first keeps the sources that are targets and then sums them to get the mixture. For `enh_vocal` the only target is the vocal, so the input and the target are the same signal, and a model has nothing to learn. The `train_english` split is always affected with this task, because it only accepts `remix`.

The mixture is now the sum of the vocal and the background, and the targets stay as they were. `task="separation"` and `mixture="original"` don't change.

The new tests in `tests/data/dampvsep_dataset_test.py` build a small dataset from generated audio. I don't have the real DAMP-VSEP files, so I haven't run the recipe. The `enh_vocal` test fails on master, and all 6 tests in `tests/data` pass.

Assisted by Claude Code
