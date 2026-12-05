# WGAN-Kinematic-Slip-PSD

Data, trained generators and simulation files for the paper
*A conditional Wasserstein GAN for earthquake slip spectra* (V. Sharma, B. Podili and S.T.G. Raghukanth,
submitted to Geophysical Journal International).

## Contents

```
data/
  supplementary_data_revised_2.xlsx         effective rupture length, width and mean slip (conditioning parameters), one row per PSD
  supplementary_data_revised.xlsx           source parameters (event, magnitude, mechanism, ...), same rows
  removed_models_1based.txt                 54 rows excluded from training and testing (411 models used)
generators/
  Q_cv_s42, Q_cv_s7, Q_cv_s1, Q_cv_s2       the four generators of the final ensemble (fine-tuned with the CV loss)
gorkha/
  sources/                                  CMTSOLUTION files: Hayes inversion (REF_HAYE), Hayes with its own rupture
                                            and rise times (REF_HAYE_K) and the 24 WGAN realizations (WGANC_01-24);
                                            sources_v3.mat (slip maps), sources_summary_v3.csv
  specfem_DATA/                             SPECFEM3D Cartesian Par_file, STATIONS, meshfem3D files,
                                            1-D velocity model (tomo_files/tomography_model.xyz.gz, gunzip before use)
```

### PSD database

The 2-D slip PSDs of the 465 finite-fault models (`PSD_combined_new_5km.mat`: 1 x 465 cell array of
256 x 256 log10 PSDs on the 5-km grid, zero wavenumber at pixel (129, 129)) are too large for GitHub and
are archived on Zenodo: https://doi.org/10.5281/zenodo.24866719. Row k of both spreadsheets in `data/` describes PSD k.

### Generators

Each folder holds the generator weights (`best_generator3.pth`, PyTorch state dict), the scaler of the
conditioning parameters (`cond_scaler.pkl`: scikit-learn StandardScaler on log10 L, W, D), the PSD
normalization (`psd_norm_params.pt`: training min and max of log10 PSD; output x in [0, 1] maps to
log10 P = x (max - min) + min), the training configuration (`config.json`) and the train/validation/test
indices. The network architecture is described in the paper. The ensemble prediction pools equal numbers
of draws from the four generators.

### Gorkha simulations

Domain 83-86.78 E, 26-30.12 N, 0-80 km (UTM zone 44), 3.26 million elements, 1-D crust
(Yu 1995), ETOPO1 topography, no attenuation, shortest resolved period 1.48 s. Stations: KATNP, KTP, PTN,
THM, TVU (Kathmandu valley). The recorded ground motions are not redistributed here: see Takai et al.
(2016) and Dixit et al. (2015). The synthetic seismograms of all runs are archived on Zenodo with the PSD database: https://doi.org/10.5281/zenodo.24866719.

## Third-party data

The slip models behind the PSDs come from the SRCMOD database (http://equake-rc.info/srcmod/) and the
USGS finite-fault product (https://earthquake.usgs.gov/earthquakes/search/). SPECFEM3D Cartesian:
https://github.com/SPECFEM/specfem3d.
