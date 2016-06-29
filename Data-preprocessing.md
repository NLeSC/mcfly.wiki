The input for the mcfly functions is data that is already preprocessed to be handled for the Keras. On this page, we desribe what data format is expected and what to think about when preprocessing.

# Eligible data sets
Mcfly is a tool for _classification_ of _multichannel timeseries data_.  One (real valued) multi-channel time series is associated with one class label.

# Data format
The data should be split in train, validation and test set. For each of the splits, the input X and the output y are both numpy arrays.

The input data X should be of shape (num_samples, num_timesteps, num_channels). The output data y is of shape (num_samples, num_classes), as a binary array for each sample.