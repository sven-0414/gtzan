# gtzan

A test project for learning PyTorch.

A small CNN that classifies music genre from mel spectrograms (GTZAN, 10 genres).

- 4 conv blocks, random 10 s crops, SpecAugment
- Test accuracy: 0.89 (149 clips)
- GTZAN has duplicates and repeated artists, so the score is probably a bit high
