Welcome to the LineFit wiki!

Most of the documentation for coders is in the JavaDocs which can be found in the code itself or here   for an online, navigable version. However, this wiki will seek to provide a high level overview of many of the aspects and the structure of LineFit.

## Packages Overview

LineFit is broken up into three packages and contains an internal resource folder. The three packages form a hierarchical pattern where each package is beneath the previous one. The first package is the LineFit package and this is where most of the code is stored. This package handles any IO, GUI, and drawing of the graphs. Inside the LineFit package lies the FitAlgorithm package which contains any of the classes pertinent to calculating linear fits for DataSets. This was done so that the algorithms are more distinct and separate from the rest of the files so that a tight couple would not be formed allowing for easier additions of fit algorithms. The last package, the Template package, is inside the FitAlgorithm package and contains only one file which is a template for creating new fit algorithms. This was done so that it will not be accidentally edited into a fit and so that it remains more obviously separate from the implemented fit algorithms. The Resource folder holds onto three things - a user help PDF/manual, the LineFit logo, and the linefit.sty file for exporting graphs to LaTex.

## LinearFitAlgorithms and Classes

For an overview of how the FitAlgorithm package classes function see: <https://github.com/darksideprogramming/LineFit/wiki/LinearFitFactory-and-LinearFitStrategy>

For instructions on how to add a new Fit Algorithm to LineFit see: <https://github.com/darksideprogramming/LineFit/wiki/Adding-an-Algorithm-to-LineFit>