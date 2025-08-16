# 3DVascNetV5.0 release notes - 16/08/2025 (Latest)

## Updates

- Key Change: This version does not perform the resizing pre-processing step.
- Why: We observed that for some datasets (e.g., brain vasculature, mouse allantois explants), segmentation results are better without resizing.
- Recommendation: We suggest testing both 3DVascNetV4.0 and 3DVascNetV5.0 on your dataset to determine which version provides the best results.


# 3DVascNetV4.0 release notes - 26/09/2024

## Updates

- The ROI volume in the output .csv file is in µm³
- Fixed the typos in the y-axis titles of the boxplots:
  * (i) Vascular Density: "Vascular volume/ROI volume (%)" instead of "Vascular area/ROI area (%)"
  * (ii) Branching Density: "Branching Points Density (#/µm³)" instead of "Branching Points Density (#/µm²)"


# 3DVascNetV3.0 release notes - 19/09/2024

## Updates

- **Corrected ROI name saving**: Fixed an issue where ROI names were not being saved correctly for input .czi files.
- **New features in the output .csv file**:
  - **ROI_volume**: Added functionality to output the volume of the ROI (in µm³).
  - **Branching Points**: Added functionality to output the absolute number of branching points within the ROI.



# 3DVascNetV2.0 release notes - Software Update: GPU Support and Segmentation Efficiency - 16/09/2024

We’ve made several updates to improve the software. Here’s what’s new:

### GPU Compatibility
The software should now work on all GPUs, but users need to install **CUDA 11.2** and **cuDNN 8.1**:

- [CUDA 11.2](https://developer.nvidia.com/cuda-11.2.0-download-archive)
- [cuDNN v8.1.0 (January 26th, 2021), for CUDA 11.0, 11.1, and 11.2](https://developer.nvidia.com/rdp/cudnn-archive)  [cuDNN Library for Windows (x86)]

### GPU Availability Check
At startup, the terminal will display either:

- **"GPU is available"**
- **"GPU is not available"**

If you have an NVIDIA GPU and see *"GPU is not available"*, feel free to contact me hemaxi.narotamo[at]tecnico.ulisboa.pt

### Monitoring GPU Usage
During segmentation, you can verify if the GPU is being utilized by running the `nvidia-smi` command in a terminal window.

### Segmentation Efficiency
If segmentation masks for certain images already exist in the results folder, those images will be skipped during the segmentation step. This feature is especially useful for CPU-based users, as it saves time by reusing previously generated masks.



# **1: Downloading and Launching the Application**

* Download the 3dvascnetV4.0.zip available [here](https://huggingface.co/Hemaxi/3DVascNet/tree/main) (It is currently available for Windows).
* Extract the files in your working directory, this will create a folder named 3dvascnet with the application files.
* To start the application, double-click on the 3dvascnet.exe file, two windows will open: a console that will display output and error messages, and the main GUI:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/console.png)
![](https://github.com/HemaxiN/3DVascNet/blob/main/images/main_GUI.png)

# **2: Loading the Images**

* Click on the "Load Image(s)" button and select the directory containing the images that will be analyzed. Currently, our software supports .tif and .czi files, each image must have three-dimensions (X,Y,Z), and one channel representing the blood vessels. The images' names should have a prefix denoting its group (for instance 'GroupName_Image1.tif). This is important to later visualize the distributions of the vascular features  by grouping images belonging to the same group.
* Apart from the images, this directory should also contain a resolution.xlsx file with the information, for each image, about the voxel's physical size (in µm) along the x, y and z axes. Moreover, this file should contain two additional columns representing the image pre-processing parameters, perceqmin and perceqmax. Adjustment of these parameters is OPTIONAL, as we recommend using 1 and 99 for P6 retinas, and 0.5 and 99.5 for adult retinas. Even if the recommended parameters are used, they need to be defined in the resolution.xlsx file. Note: Please confirm if you should use dots (.) or commas (,) as decimal separator in this file, as misinterpretation can lead to incorrect data analysis and processing.

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/files.PNG)
![](https://github.com/HemaxiN/3DVascNet/blob/main/images/resolutionfile.PNG)

3DVascNet will automatically read this file, or throw an error message if the file is not present in the selected directory.

* 3DVascNet will automatically create a results folder in the selected directory where all results will be saved:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/results.PNG)

* (OPTIONAL) To confirm that the images were properly loaded, use the horizontal slider to visualize different images, and the vertical slider to see each 2D slice across the depth dimension. Herein, we used two small images to explain the method, users can analyze entire retinas with our software:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/sliders.PNG)

# **3: Performing Segmentation**

* Click on the "Segment" button, this will perform segmentation of all the images based on the proposed 3D CycleGAN model. This step is computationally demanding, the segmentation time will highly depend on the number and size of the images and the specifications of the machine. It is recommended to use a machine with an Nvidia GPU. Output messages in the console will allow to monitor the segmentation process.
* The segmentation mask of each image will be saved in the results folder as a .tif file.
* The sliders can be used again to visualize the images and corresponding segmentation masks:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/sliders2.PNG)

# **4: Performing Quantification**

* (OPTIONAL) Select an image using the horizontal slider for which several ROIs need to be defined, then click on the "Select ROI" button, insert the names of the ROIs to be annotated. The names should be separated by commas and should not have spaces between them: 

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/roi1.png)

Thereafter, manually select each ROI after clicking on the ROI name on the right. Using the left mouse button, add points to define the ROI for the selected region name: 

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/roi2.PNG)

The region can be corrected clicking the right mouse button while placed on top of a previously defined point. After selecting the first ROI, click on another region name from the list on the right and add the points to define the ROI. When all ROIs are defined click on the "Done" button:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/roi3.PNG)
![](https://github.com/HemaxiN/3DVascNet/blob/main/images/roi4.PNG)

* Click on the "Quantify" button to perform 3D vasculature quantification. Output messages in the console will allow to monitor the quantification process. 3D skeletons will be automatically saved in the results folder, as .tif files with the "Skeleton_" prefix in their names. 
* Once finished, click on the "Save the Results" button, which will save a vessel_features.csv file in the results folder containing the computed features:

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/vessel_features_csv.PNG)

A previously generated .csv file can be loaded at any time using the "Load CSV" button.

# **5: Comparison of Retinal Vasculature Features**

* Type the group names separated by commas and without spaces between them in the "Insert Group Names" box, for this simple example the following should be typed: Captopril,VEGF. Then select the features (Vessel Density, Branch Length, Branching Points and/or Vessel Radius), and click on the "Visualize Boxplots" button to compare retinal vasculature distributions for different groups.

![](https://github.com/HemaxiN/3DVascNet/blob/main/images/visualize_boxplots.PNG)

# **6: Close the Application**

* To stop the application click on the "Quit" button or close the GUI window.