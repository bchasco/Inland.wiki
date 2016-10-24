Welcome to the Inland (short for inland Puget Sound consumption model) wiki!

This repository is related to a paper in review at the Canadian Journal of Fisheries and Aquatic Sciences. The objective of the scripts in this repository is to estimate the consumption of Chinook salmon by resident killer whales, harbor seals, and California and Steller sea lions in the inland waters of Puget Sound.

To reproduce the findings our paper, clone the repository and run the buildModel.r script. This will call a number of nested scripts that "create" arrays, read in data, and build the bioenergetics models necessary to estimate the consumption. Please see the appendices of our paper for details on the species-specific models. Once the buildModel.r script has run, there are a number on "plot_" scripts that reproduce the results of our model. We will update the plot script names to reflect the figure numbers in the paper once it has been accepted.

There are two additional files called sensitvityAnalysis_ForRevision_IPP.r and sensitvityAnalysis_ForRevision_RPSS.r. These files run the sensitivity analyses for a subset of the model inputs with "individual parameter perturbations" and "relative partial sums-of-squares" metrics, respectively. Because of the number of model inputs and the time it takes to run the buildModel.r script (~4 seconds), running either one of these scripts can take several hours.

If you have any questions you can post them to the issues page, and I will try to answer them as quickly as possible.

Thank you,

Brandon Chasco, Eric Ward and Isaac Kaplan

