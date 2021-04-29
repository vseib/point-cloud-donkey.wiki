# List of all Papers related to this Repository

![Visualization of the Pipeline](https://raw.githubusercontent.com/vseib/point-cloud-donkey/master/images/complete_pipeline.png)

This page lists all publications related to this repository. If you are using this repository for academic work, please consider citing one of the following publications. If you are unsure what to cite, please choose the topmost of the listed papers.

### Boosting 3D Shape Classification with Global Verification and Redundancy-Free Codebooks
* Paper introducing codebook cleaning and global verification
* This extended pipeline is the generic point cloud processing pipeline depicted in the image on top of this page including the orange and green steps marked with a red star.
* PDF: [Seib2019B3S](http://www.uni-koblenz.de/~agas/Documents/Seib2019B3S.pdf)

```
@inproceedings{Seib2019B3S,
   author = {Seib, Viktor and Theisen, Nick and Paulus, Dietrich},
   editor = {Tremeau, Alain and Farinella, Giovanni Maria and Braz, Jose},
   title = {Boosting 3D Shape Classification with Global Verification and Redundancy-free Codebooks},
   booktitle = {Proceedings of the 14th International Joint Conference on Computer Vision, Imaging and Computer Graphics Theory and Applications},
   publisher = {SciTePress},
   volume = {5},
   pages = {257 - 264},
   year = {2019},
   url = {http://www.uni-koblenz.de/~agas/Documents/Seib2019B3S.pdf},
   isbn = {978-989-758-354-4},
}
```

### A Low-Dimensional Feature Transform For Keypoint Matching and Classification of Point Clouds Without Normal Computation

* Paper introducing and evaluating the short version of the SHOT descriptor
* This descriptor is a modification to the original SHOT descriptor [2]. In short: it is based on the number of points in a grid bin in contrast to the orientations of their normals.
* PDF: [Seib2018ALF](http://www.uni-koblenz.de/~agas/Documents/Seib2018ALF.pdf)
```
@inproceedings{Seib2018ALF,
   author = {Seib, Viktor and Paulus, Dietrich},
   title = {A Low-Dimensional Feature Transform for Keypoint Matching and Classification of Point Clouds without Normal Computation},
   booktitle = {2018 25th IEEE International Conference on Image Processing (ICIP)},
   pages = {2949-2953},
   month = {10},
   year = {2018},
   isbn = {978-1-4799-7061-2}
}
```

### Pose Estimation and Shape Retrieval with Hough Voting in a Continuous Voting Space
* Paper presenting additional experiments and modifications to the base pipeline
* The base pipeline is the generic point cloud processing pipeline depicted in the image on top of this page excluding all steps marked with a red star.
* PDF: [Seib2015PEA](http://www.uni-koblenz.de/~agas/Documents/Seib2015PEA.pdf)
```
@inproceedings{Seib2015PEA,
   author = {Seib, Viktor and Link, Norman and Paulus, Dietrich},
   editor = {Gall, Juergen and Gehler, Peter and Leibe, Bastian},
   title = {Pose Estimation and Shape Retrieval with Hough Voting in a Continuous Voting Space},
   booktitle = {Pattern Recognition},
   publisher = {Springer International Publishing},
   volume = {9358},
   series = {LNCS},
   pages = {458-469},
   year = {2015},
   isbn = {978-3-319-24946-9},
}
```

### Implicit Shape Models For 3D Shape Classification With a Continuous Voting Space
* Paper with the original publication of a 3D ISM and a continuous voting space
* This paper extends the original Implicit Shape Model approach [1] to 3D point clouds
* PDF: [Seib2015ISM](http://www.uni-koblenz.de/~agas/Documents/Seib2015ISM.pdf)
```
@inproceedings{Seib2015ISM,
   author = {Seib, Viktor and Link, Norman and Paulus, Dietrich},
   editor = {Braz, and Battiato, Sebastiano and Imai, Francisco H.},
   title = {Implicit Shape Models For 3D Shape Classification With a Continuous Voting Space},
   booktitle = {{VISAPP} 2015 - Proceedings of the 10th International Conference on Computer Vision Theory and Applications},
   publisher = {SciTePress},
   volume = {2},
   pages = {33-43},
   year = {2015},
   isbn = {978-989-758-090-1},
}
```
# References

[1] Leibe, Bastian and Leonardis, Ales and Schiele, Bernt; 
"Combined Object Categorization and Segmentation with an Implicit Shape Model",
Workshop on statistical learning in computer vision, ECCV, 2004
    
[2] Tombari, Federico and Salti, Samuele and Di Stefano, Luigi;
"Unique signatures of histograms for local surface description",
European conference on computer vision, ECCV, 2010
