There is a set of methods in pyBumpHunter which only purpose is to display the results of the last scan method called.  
Those methods use the parameters and results stored in the inner variables of the BumpHunter1D and BumpHunter2D classes.  
[More about BumpHunter inner variables](https://github.com/scikit-hep/pyBumpHunter/wiki/Inner-variables).

The results can be displayed either in text format (`stdout`) or as plots.

**Note:** Some of these functions use the same `is_hist` used by the scan methods ([see section](https://github.com/scikit-hep/pyBumpHunter/wiki/Scan-Methods)).


## Text format display methods

There are 2 methods in the pyBumpHunter classes that display results this way.

### `plot_bump_info`

Method that print the local information about the most significant bump in data.  
The position and width of the bump is given in number of bins.  
The displayed p-value and test statistic (t) correspond to the most interesting local values found during the scan.

This method doesn't take any argument, it only uses inner variables in order to retrieve the results and parameters of the last scan performed.

### `plot_bump_true`

Print the global information about the most significant bump in data in real scale.  
The statistical information (min, max, mean) and the width is given in unit of the x-axis of the data distribution.  
The displayed p-value and significance correspond to the global values calculated from the full BumpHunter test statistics distribution.

#### Arguments

* `data`  
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

This method also uses the `is_hist` argument mentioned previously as well as the inner variables in order to retrieve the results and parameters of the last scan performed.


## Plot display functions

There are 4 methods to display different information in plot format.  
All the plotting features of pyBumpHunter are based on the [matplotlib library](https://matplotlib.org/).

### How to save plots ?

You can choose either to display directly the plot during execution (like in a jupyter notebook), or to save it in a file without interactive displaying (like when you run a script in batch mode).

This is controlled by the `filename` arguments common to all BumpHunter plotting methods.

If this argument is set to `None`, then the plot will be shown during execution.  
Thus, they will not be saved in a separate file.

If it is a string, then the plot is save in a file of the specified format.  
Thus, the plot will not be shown interactively.

If the `filename` argument is not specified, pyBumpHunter will by default try to show the plot during execution **without saving it** in a file.

### `plot_bump`

Method that plots the data and background histograms with the bump found by BumpHunter highlighted.  
The produced plot contains two histograms:
* The top histogram shows the background and data distributions.
* The bottom histogram shows the significance calculated by comparing each individual bins of the data and background distribution.

#### Arguments
In addition of the `filename` argument, the `plot_bump` function takes the following:
* `data`  
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

* `bkg`
    The background distribution.  
    It must be the same that the one used when calling the last scan function.

* `use_sideband`  
    Boolean specifying if the reference background should be corrected with side-band normalization.  
    If None, the value of `self.use_sideband` is used instead.  
    Default to `None`.

This function also uses the `is_hist` argument mentioned previously as well as the inner variables in order to retrieve the results and parameters of the last scan performed.


### `get_tomography`

Method that does a tomography plot showing the local p-value for every positions and widths of the scan window.  
Each tested window is shown as an horizontal lines which position and width match the ones of the corresponding windows.  

**NOTE :** This method only exists in 1D.

#### Arguments
In addition of the `filename` argument, the `get_tomography` method takes the following:
* `data`
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

This method also uses the `is_hist` argument mentioned previously as well as the inner variables in order to retrieve the results and parameters of the last scan performed.

### `plot_stat`

Method that plots the Bumphunter test statistics distribution together with the observed value of the data.  

#### Arguments
In addition of the `filename` argument, the `plot_stat` method takes the following:
* `show_Pval`
    Boolean specifying if you want the value of global p-value printed on the plot.  
    If `True`, the global p-value is added at the top (in the title).  
    Default to `False`.

This method also uses the BumpHunter inner variables in order to retrieve the results and parameters of the last scan performed.

### `plot_inject`

Method that plots the evolution of the reached significance during the last signal injection performed.  
This plot shows the significance on the y-axis and the signal strength on the x-axis.

**NOTE :** Since signal injection is not yet implemented in `BumpHunter2D` class, this method only work in 1D.

#### Arguments
The `plot_inject` method takes only the `filename` argument.

This function also uses the BumpHunter inner variables in order to retrieve the results and parameters of the last scan performed.

**Note:**  
If the inner variable `.str_scale` is set to `'log'`, then the `plot_inject` function will produce 2 plots : one with a linear scaled x-axis and one with a logarithmic scaled x-axis.  
Thus, in order to save the two plots, the `filename` argument must be a array-like containing 2 strings (one per plot).  
Otherwise, only the linear scaled plot is saved.