# CRESST recoil classifier

In this project I classify simulated CRESST events as dark matter signal or background, using only the recoil energy and the light yield of each event.

## Data

I use six ROOT files with a `hits` tree (branches `E`, `LY`, `cls`):

- **Signal:** `DM_Li.root`, `DM_Al.root`, `DM_O.root`
- **Background:** `Neutron.root`, `Gamma.root`, `Muon.root`

The data files are not included here. The notebook reads them from `~/cresst/CRESSTDS_Tree/`. Change `data_dir` in the first cell if yours are somewhere else.

## What I did
## Written from the terminal
- Read the files in two groups with `uproot`
- Plotted light yield against energy for the different event types
- Trained a small neural network on energy and light yield, with the training sample balanced in energy so the network has to rely on light yield
- Measured how well it separates signal from background with sigma = S / sqrt(B), on a training half and a test half
- Used a template fit to estimate how much background is in a sample, across the whole energy range
- Checked how sensitive the template fit is to small changes in light yield

## Requirements

```bash
pip install numpy matplotlib scipy scikit-learn uproot tensorflow
```

## Running it

Open `cresst_classifier.ipynb` in Jupyter and run all cells from the top.

## Notes

These are simulated samples, so the sigma values are useful for comparing methods but are not a physical significance. At low energies (below about 1 keV) signal and background overlap a lot in light yield, which is the main limitation.
