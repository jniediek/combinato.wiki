# Checking and changing sorting results: The GUI
One of the main advantages of Combinato is that it has a relatively efficient GUI that enables you to modify sorting results, and displays a variety of visual cluster quality checks. These plots are updated on the fly, so that you can instantly see how a change in clustering influences various properties of the clustering.

Start the GUI by calling `css-gui`. Make sure to start the GUI in a folder containing the folders that contain the `data_xyz.h5` files. For example, if you have a file `/home/myname/experiment1/channel5/data_channel5.h5`, first move to `experiment1`, then start `css-gui`.

Use one of the following commands to load a sorting session. You can either open a sorting session with File-Open or you can use job files.

Here, a job file is simply a list of paths to `data_xyz.h5` files, saved as `do_manual_pos.txt` or `do_manual_neg.txt`, depending on the polarity of spikes. If you use job files, you can move from one sorting session to the next by key press, which can speed up the sorting review process considerably if you have many recording channels.

##### Basic GUI commands 1
| Menu | Command | Shortcut| Description |
|------|---------|---------|-------------| 
| File | Open    | Ctrl+O  | Load a sorted session for optimization|
| File | Open Jobs |       | Load a list of sorting jobs |
| Actions | Next Job | Ctrl+J | Load next job from joblist |
| Actions | Goto Job |    | Load a specific job from joblist |
| File | Save    | Ctrl+S  | Save changes to file |


Once a sorting session is loaded, the various groups of clusters appear as a pull-down menu. If you select a group in the pull-down menu, information about it is displayed in the different tabs.

#### The “One Group” tab
This tab collects informative plots about one group of clusters. Some of these are inspired by [this article][8] by D. Hill, S. Mehta, and D. Kleinfeld. 

Press Enter to additionally highlight information about a single cluster within a group. The information in this tab helps decide if a group (or a cluster in a group) is an artifact, or a multi or single-unit. Use the information in the following way.

| Subplot | How to use |
|---------|------------|
| (log) Density| If the density is inhomogeneous across sampling points, it is more likely that the group is a multi-unit. |
| Mean spikes | If some of the mean spikes differ a lot in shape, consider splitting the group into two or more groups. |
| Inter-spike intervals | If you see a clear comb-like pattern with peaks at 20, 40, 60 ms, the unit is an artifact or contains clusters that are artifacts. If the percentage of lags < 3 ms is high (> 5 %), it is unlikely that the group is a single-unit.|
| cumulative spike count | If the cumulative spike count contains clear 


#### The “All Groups” tab
This tab displays all groups, by plotting the mean spikes of all clusters in a group to represent that group. The main function of this tab

##### Basic GUI commands 2
| Menu    | Command   | Shortcut | Description |
|---------|-----------|----------|-------------|
| Actions | Merge all | Ctrl+M | Merge all clusters into group 1 |
| Actions | New Group | Ctrl+N | Create a new group, to which clusters can be added |
|         |           | Enter  | Highlight information about selected cluster |
|         |           | N      | Move to next group in group list |
|         |           | A      | Move selected cluster to artifacts group |
|         |           | G      | Move selected cluster to closest group |


# Sample workflow with new files after each step
Let's start with a file `CSC1.ncs`, placed in a folder `testdata`. Open a shell and go to the folder `testdata`. All following calls assume that `testdata` is your current working directory.

1. *optional* If you are using Linux, you can plot the continuous signal. Call

  `css-plot-rawsignal`.

  Look at the figure in `testdata/overview/`.

  On Windows, plotting the raw signal is currently not implemented.

2. Extract spikes by calling

  `css-extract --files CSC1.ncs`.

  The process takes some time.

  Check that there now is a folder `testdata/CSC1` containing the file `data_CSC1.h5`. 

3. *optional, but recommended* Mask artifact spikes by calling

  `css-mask-artifacts --no-concurrent`.

  The option `--no-concurrent` indicates that artifact masking should not try to use information from several channels, because you extracted spikes from one channel only. If you have multiple channels, you can call `css-concurrent` first, and then `css-mask-artifacts` with no option.

4. *optional* To plot the extracted spikes, call

  `css-plot-extracted`.

  The figure is placed in `testdata/overview`, its name begins with `spikes_`. The different artifact types are marked in the figure.

5. Now you have to tell Combinato which spikes to sort. Call

  `css-prepare-sorting --data CSC1/data_CSC1.h5`.

  This step might seem unnecessarily complicated, but it is extremely handy when you would like to sort only spikes from certain time periods, e.g. for sleep recordings or multi-part experiments. 

  There is now a file `sort_pos_abc.txt`, where `abc` is a shorthand for your username. In the following, use the real shorthand instead of the `abc` appearing in this manual. This file lists all sessions that you can now begin to sort.

  There also is a folder `CSC1/sort_pos_abc_000...`, where temporary files from the spike sorting process will reside.

6. Ready to sort the spikes. Call

  `css-cluster --jobs sort_pos_abc.txt`.

  This starts the clustering process.

7. Combine the many clusters into cluster groups by calling

  `css-combine --jobs sort_pos_abc.txt`.

  This step may seem overly complicated again, but it is useful to separate clustering and cluster combinining, especially when you would like to optimize the automatic combination process by parameter tuning, without repeating the whole clustering procedure all over.
  
  There is now a folder `testdata/CSC1/sort_pos_abc`, which contains plots of all clusters.

8. *optional* Plot the sorting result by calling
  `css-plot-sorted --label sort_pos_abc`

  The `label` parameter comes in because Combinato allows to store several alternative “sortings”, which can then be plotted independently.

  The resulting plot is stored in `testdata/overview` again.

9. *optional* Use the GUIs to optimize results
  
  Call
  
  `css-overview-gui`,

  enter the sorting label `sort_pos_abc` and initialize the folder (from the menu or by pressing `Ctrl+I`).

  You will see a representation of the sorting result. If you would like to change something, call

  `css-gui`,

  load the channel and change the clustering as you like.
