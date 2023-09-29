# **1: Downloading and Launching the Application**

* Download the 3dvascnet.zip available [here](https://github.com/HemaxiN/3DVascNet) (It is currently available for Windows).
* Extract the files in your working directory, this will create a folder named 3dvascnet with the application files.
* To start the application, double-click on the 3dvascnet.exe file, two windows will open: a console that will display output and error messages (Fig. \ref{fig:console}), and the main GUI (Fig. \ref{fig:mainGUI}).




# **2: Loading the Images**

* Click on the "Load Image(s)" button and select the directory containing the images that will be analyzed. Currently, our software supports .tif and .czi files, each image must have three-dimensions (X,Y,Z), and one channel representing the blood vessels. The images' names should have a prefix denoting its group. This is important to later visualize the distributions of the vascular features  by grouping images belonging to the same group.
* Apart from the images, this directory should also contain a resolution.xlsx file (Fig. \ref{fig:files}) with the information, for each image, about the voxel's physical size (in $\mu m$) along the x, y and z axes (Fig. \ref{fig:resolutionfile}). 3DVascNet will automatically read this file, or throw an error message if the file is not present in the selected directory.
* 3DVascNet will automatically create a results folder in the selected directory where all results will be saved (Fig. \ref{fig:resultsfolder}).
* (OPTIONAL) To confirm that the images were properly loaded, use the horizontal slider to visualize different images, and the vertical slider to see each 2D slice across the depth dimension (Fig. \ref{fig:sliders}). Herein, we used two small images to explain the method, users can analyze entire retinas with our software.

# **3: Performing Segmentation**

* Click on the "Segment" button, this will perform segmentation of all the images based on the proposed 3D CycleGAN model. This step is computationally demanding, the segmentation time will highly depend on the number and size of the images and the specifications of the machine. It is recommended to use a machine with an Nvidia GPU. Output messages in the console will allow to monitor the segmentation process.
* The segmentation mask of each image will be saved in the results folder as a .tif file.
* The sliders can be used again to visualize the images and corresponding segmentation masks (Fig. \ref{fig:sliders2}).

# **4: Performing Quantification**

* (OPTIONAL) Select an image using the horizonal slider for which several ROIs need to be defined, then click on the "Select ROI" button, insert the names of the ROIs to be annotated. The names should be separated by commas and should not have spaces between them (Fig. \ref{fig:manualrois_a}). Thereafter, manually select each ROI after clicking on the ROI name on the right. Using the left mouse button, add points to define the ROI for the selected region name (Fig. \ref{fig:manualrois_b}). The region can be corrected clicking the right mouse button while placed on top of a previously defined point. After selecting the first ROI, click on another region name from the list on the right and add the points to define the ROI. When all ROIs are defined click on the "Done" button (Fig. \ref{fig:manualrois_c} and \ref{fig:manualrois_d})\footnote{Although the ROIs are defined in 2D, the final ROIs are 3D, which are computed as explained in Subsection \ref{sub:roi}. That is, the final 3D ROIs are the intersection of the 3D convex hull with the 2D ROIs.}.
* Click on the "Quantify" button to perform 3D vasculature quantification. Output messages in the console will allow to monitor the quantification process. 3D skeletons will be automatically saved in the results folder, as .tif files with the "Skeleton\_" prefix in their names. 
* Once finished, click on the "Save the Results" button, which will save a vessel\_features.csv file in the results folder containing the computed features (Fig. \ref{fig:vessel_features_csv}). A previously generated .csv file can be loaded at any time using the "Load CSV" button.

# **5: Comparison of Retinal Vasculature Features**

* Type the group names separated by commas and without spaces between them in the "Insert Group Names" box, for this simple example the following should be typed: \textbf{Captopril,VEGF}. Then select the features (Vessel Density, Branch Length, Branching Points and/or Vessel Radius) (Fig. \ref{fig:visualize_boxplots_gui}), and click on the "Visualize Boxplots" button to compare retinal vasculature distributions for different groups.

# **6: Close the Application**

* To stop the application click on the "Quit" button or close the GUI window.