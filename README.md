# Superconductivity_data_UCI_ML_repository

For our analysis, we use “Superconductivity Data” published in UCI Machine Learning Repository. As there is no concrete theory which determines the critical temperature of a superconductor, ML empirical models drastically improve the precision of critical temperature. We found this dataset interesting for our analysis. It is a preprocessed data having 21263 instances and 82 columns.

 Due to computational power constraints, we only took the first 5000 instances and all the features.The dataset is split into a train and test set in 8:2 ratio and then it is standardized. We use the same dataset for both linear and non-linear models. We used in-sample and out-of-sample MSE as our performance metric and mostly depend on cross-validation to find out the optimal parameter.

