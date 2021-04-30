### Tools

In the default setting, after compilation this framework provides the following tools. Click on each of the links for a detailed description and documentation.

| Tool and Link  | Short Description |
| ---  | --- |
| TODO  | Example application for classification and detection |
|[eval_tool](Documentation_Eval_Tool)| Train and evaluate point cloud classification data sets |
|[eval_tool_detection](Documentation_Eval_Tool_Detection)| Train and evaluate detection data sets with point clouds |
|[training_gui](Documentation_Training_GUI)| Visualization tool that allows training/classification/detection (with limited functionality) |
|[model_gui](Documentation_Model_GUI)| TODO |
|[ground_truth_gui](Documentation_GT_GUI)| TODO |

### Preparing Point Clouds

In many cases data sets are provided as meshes or as pairs of RGB and depth images. On the following pages I describe the steps and provide the tools I used to convert the data sets to be used with this framework.

|Data Set|URL|Description|
|---|---|---|
|TODO|||

### Preparing a File List

Apart from a config file, a file with a list of point clouds for training/classification/detection needs to be provided for many of the tools. Read how to [prepare a file list](Documentation_File_List) for the different tasks supported by this framework.

### Preparing a Config File

A config file is a collection of all parameters supported by this framework. Such a file is needed for training/classification/detection. The following wiki page is a short introduction to the most [important parameters](Documentation_Config_File_Short_Introduction).

### Detailed Config File Documentation

Consult this page for a [complete documentation](Documentation_Config_File_Complete) of all config file parameters.
