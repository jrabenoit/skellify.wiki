**IN PROGRESS**

Playing around with regularization parameter c in mltools.py- should test ~10 values per algorithm
- Not currently working when C<=0.55 -Python throwing error, "ValueError: Invalid threshold: all features are discarded."

- Looking into data scaling/standardization (4.3.1, http://scikit-learn.org/stable/modules/preprocessing.html#preprocessing) as a possible source of this error

**TO-DO LIST**

Add comparison of files to ensure there's no overlap between groups

Change comments to docstrings

Look into lazy lists for loading data in.

set up crossval for n fold cross validation- use bit of code from data.py to allow user to pick number of folds
- This also occurs in the results module


Look into using closures on selkbest/selkbest2 to clean up code.

Play around with regularization parameter c in mltools- should test ~10 values per algorithm

Check whether sklearn's implementation of automatic c parameter setting also creates another holdout test set. If it does, we'll need to just code in the values of c we want tested instead of using their implementation

Next steps, change c parameter, add stats--> proportion test

also change subject division to new scheme- see emails from matt.