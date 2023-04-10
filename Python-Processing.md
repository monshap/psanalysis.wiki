## Requirements
If you have not already processed your DICOM files into a set of text images in ImageJ, as explained on the [ImageJ Analysis](https://github.com/monshap/psanalysis/wiki/ImageJ-Analysis) page, please start there. You should have a directory for each study day with the following:
- `AntBgScans` directory
- `AntScans` directory
- `BgScans` directory
- `TcScans` directory
- `WLMask.txt` text file

You will also need Python 3 and an installed version of this package. The package itself requires NumPy and SciPy, however, if you install the package using `pip`, it should automatically check for these requirements.

## Multi-subject Tutorial
For the sake of ease, we will walk through one of the test files which demonstrates how to process a directory containing subdirectories for three study days. I will point out places where users may wish to customize the analysis. The file structure for this tutorial is shown below and can also be found under the `tests` subdirectory of this package. We will be walking through the file `test_multisubject.py`.

![psanalysis_TutorialDirectories](https://user-images.githubusercontent.com/37025417/230912565-8d3d1771-2ed8-414f-a507-f288b2f660ac.png)

### Import relevant packages
The commented out lines were specifically required due to the script's location in the `tests` subdirectory. You do not need to include them if the package is installed.
```{python}
import os
# import sys

import numpy as np
from scipy.stats.mstats import gmean

# sys.path.append(os.path.abspath("../"))
import psanalysis.analyze_grids as ag
```

### Configure
The following lines will depend on the specific structure and naming scheme of your files. In this example, `Subject1`, `Subject2`, and `Subject3` each contain the files extracted from a single study day. If your files are setup differently, you will need to modify the `wd` and `dir_list` variables accordingly.

`dir_list` should be a list of strings matching the names of each study subdirectory.

`tpts` should be an array or list of time points images were taken at and `ny` and `nx` should be the number of rows and columns you want in your grid, respectively.

```{python}
wd = os.path.dirname(os.path.realpath(__file__))
tpts = np.arange(0, 80, 2)
dir_list = [f"Subject{i}" for i in range(1, 4)]
(ny, nx) = (16, 8)
nt = len(tpts)
nsub = len(dir_list)
```

### Initialize a set of empty NumPy arrays
In order, the arrays correspond to the following:
- areas in units of pixels^2 of all grids for a subject (`all_areas`)
- anterior Tc-SC intensity in each grid, time point, and subject (`all_aTc`)
- posterior Tc-SC intensity in each grid, time point, and subject (`all_pTc`)
- anterior In-DTPA intensity in each grid, time point, and subject (`all_aIn`)
- posterior In-DTPA intensity in each grid, time point, and subject (`all_pIn`)

```{python}
all_areas = np.zeros((nsub,))
all_aTc = np.zeros((ny, nx, nt, nsub))
all_pTc = np.zeros((ny, nx, nt, nsub))
all_aIn = np.zeros((ny, nx, nt, nsub))
all_pIn = np.zeros((ny, nx, nt, nsub))
```

### Loop through each subject
This will fill in the arrays with processed values for each subject. If your file structure is setup differently, make sure the first argument to `ag.PlanarStudy` is the location of a study day directory.
```{python}
for i, sub in enumerate(dir_list):
    test_dir = ag.PlanarStudy(os.path.join(wd, "SampleImages", sub), tpts)
    test_dir.preprocess_scans(debug=False)
    (a, grid_aTc, grid_aIn, grid_pTc, grid_pIn) = test_dir.gridify(ny, nx)
    all_areas[i] = a
    all_aTc[..., i] = grid_aTc
    all_pTc[..., i] = grid_pTc
    all_aIn[..., i] = grid_aIn
    all_pIn[..., i] = grid_pIn
```

### Calculate the geometric mean
Returns two arrays of shape (ny, nx, nt, nsub) for the Tc-SC and In-DTPA geometric means.
```{python}
Tc_stack = np.clip(np.stack((all_aTc, all_pTc)), 0, None)
In_stack = np.clip(np.stack((all_aIn, all_pIn)), 0, None)
gm_Tc = gmean(Tc_stack, axis=0)
gm_In = gmean(In_stack, axis=0)
```