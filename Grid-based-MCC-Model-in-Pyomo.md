# Requirements
Complete image processing steps in [ImageJ](https://github.com/monshap/psanalysis/wiki/ImageJ-Analysis) and [Python](https://github.com/monshap/psanalysis/wiki/Python-Processing), and install Pyomo and Ipopt. Pyomo can be installed following instructions [here](https://www.pyomo.org/installation). Instructions for installing Ipopt can be found [here](https://coin-or.github.io/Ipopt/INSTALL.html).

**Note:** we have used the [HSL MA97 linear solver](https://www.hsl.rl.ac.uk/ipopt/), which requires a license (free for academic use). Using a different solver may result in inaccurate solutions.

You will also need an elevation map and cluster map, formatted as integer arrays with the same shape as your grid. Those used in our paper have been included in the `tests` directory.

# Tutorial
We will walk through the code necessary to fit MCC rate coefficients to the full-scale grid model for the same sample subjects used for the Python processing tutorial, which is provided under `tests/test_fit_model.py`.

## Imports
The test file includes some extra imports due to its file location in the package. If you have installed this package, you should have no need to include the commented out lines. You will need NumPy and the `grid_model` module of this package.

```{python}
# import os
# import sys

import numpy as np

# sys.path.append(os.path.abspath("../"))
import psanalysis.grid_model as gm
```

## Load and prepare data for fitting
Load the geometric Tc-SC concentrations in each grid for all subjects and normalize to the total initial deposition for each individual subject. Calculate the non-clearable concentration in each grid (lower quartile of all time points) and subtract from total concentration to get clearable concentration. Define array shapes and time points.

```{python}
# define subject labels
sub_list = [f"Subject{i}" for i in range(1, 4)]
nsub = len(sub_list)

# gm_Tc format: (row, col, t, subject)
gm_Tc = np.load("MultiSub_Conc.npz")["gm_Tc"]
Tc0 = np.sum(gm_Tc[:,:,0,:], axis=(0,1)) # total initial deposition
Tc_norm = np.divide(gm_Tc, Tc0, out=np.zeros_like(gm_Tc), where=Tc0!=0)*100 # normalized concentration
nc0 = np.percentile(Tc_norm, 25, axis=2)  # non-clearable concentration
clr = Tc_norm - nc0[:, :, np.newaxis, :]   # clearable concentration

ny, nx, nt, nsub2 = np.shape(Tc_norm)
assert nsub2 == nsub, "Number of subjects don't match!"
ngrid = nx*ny
ts = list(range(0, 80, 2)) # time points
```

## Define flow constraints
Here we load in the elevation map used in our paper and set the threshold elevation, below which mucus can flow to grids of equal elevation. We define boolean arrays, `eq` and `out_lung`, for whether flow to equal elevations is allowed in that grid and whether that grid is outside the whole lung.
```{python}
# define elevation map
el = np.load("Emap_16x8_diags_HRCT.npz")["arr_0"]
eq_thresh = 4
eq = el < eq_thresh
out_lung = el == 0
```

## Define clusters
In the case of the full-scale model, the cluster map just increments by 1 for every grid inside the whole lung. After the grids within the lung outline have been filled in, we increment by 1 and fill all the grids *outside* the lung outline with that value. This allows us to find the number of clusters in the model from the maximum value in the cluster map.

```{python}
# for full-scale model:
clmap_name = "full_model"

clust = np.load(f"{clmap_name}_clust.npz")["arr_0"]
clust = clust.astype("int32")
nK = np.max(clust)
```

## Initialize arrays for results
Using `load_params` and `load_grid_sse` may be useful if the fitting is performed in parts (i.e. some of the individuals were already fit and some were not).

```{python}
# save outputs to file (False or name of output file)
save_params = f"{clmap_name}_params.npz"
save_grid_sse = f"{clmap_name}_grid_err.npz"

# load from previous run (False or name of input file)
load_params = False
load_grid_sse = False

# fitted results (MCC coef. and SSE for each grid)
all_ks = np.zeros((nK, nsub))
all_grid_sse = np.zeros((ny, nx, nsub))

if isinstance(load_params, str):
    all_ks = np.load(load_params)["all_ks"]
if isinstance(load_grid_sse, str):
    all_grid_sse = np.load(load_grid_sse)["all_grid_sse"]
```

## Main fitting routine
Loop through each subject, generating a `GridModel` instance for each one, fitting the overall objective, and saving the parameters/error.

```{python}
# loop through each subject
for pat_num, pat_str in enumerate(sub_list):
    pat_clr = clr[..., pat_num]
    pat_conc = Tc_norm[..., pat_num]
    print(pat_str)
    pat_gm = gm.GridModel(el, clust, pat_clr, eq)

    # solve overall objective fn
    if isinstance(load_params, str):
        for K in range(nK):
            pat_gm.k[K] = all_ks[K, pat_num]
    pat_gm.solve_overall_sse()
    grid_err = pat_gm.get_grid_sse()

    # save results
    if isinstance(save_grid_sse, str):
        all_grid_sse[..., pat_num] = grid_err
        np.savez(save_grid_sse, all_grid_sse=all_grid_sse)
    ks = np.array([pe.value(pat_gm.k[K]) for K in range(pat_gm.nK)])
    if isinstance(save_params, str):
        all_ks[:, pat_num] = ks
        np.savez(save_params, all_ks=all_ks)
```

The final results for your fitted parameters and grid errors will be saved to the files listed under `save_params` and `save_grid_sse`, respectively.