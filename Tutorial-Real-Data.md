# Tutorial Part III

In this part of the tutorial we will finally work with real data recorded from the right hippocampus.

## 1. Download the data
Download the file [CSC67.ncs](https://uni-bonn.sciebo.de/index.php/s/K1NLbTjVmO1Hx19). The password is `combi_data`.

## 2. Extract spikes and mask artifacts
Similar to before, run

`css-extract --files CSC67.ncs`

to extract spikes. Then run

`css-mask-artifacts --datafile CSC67/data_CSC67.h5` 

to mask artifacts before spike sorting.

##### For the curious

- Run `css-plot-rawsignal` to create an overview plot of the raw signal.
- Run `css-plot-extracted --datafile CSC67/data_CSC67.h5` to create an overview plot of the extracted spikes before sorting.

Both plots are saved in the `overview` folder:

![Plot of raw signal](images/overview_RMH3_CSC67.png)

![Plot of extracted spikes](images/spikes_RMH3_CSC67_pos.png)

## 3. Cluster the data

Just as before, run 

`css-simple-clustering --datafile CSC67/data_CSC67.h5`

## 4. Check the results

### 4.1 Using overview plots

Run 

`css-plot-sorted --datafile CSC67/data_CSC67.h5 --label sort_pos_simple` 

to create an overview plot:

![Plot of sorted spikes from CSC67](images/sorted_unknown_CSC67_pos_sort_pos_simple.png)

### 4.2 Using the graphical user interface

## 5. Working with raster plots

One unit responds to the tie (both to the image and the written name in German):
![GUI with real data, 1](images/css-gui_realdata_screenshot_1.png)

One cluster typically follows the other one. We decide to merge them:
![GUI with real data, 2](images/css-gui_realdata_screenshot_2.png)

The merged unit responds to the strawberry (but not to the written name):
![GUI with real data, 3](images/css-gui_realdata_screenshot_3.png)
