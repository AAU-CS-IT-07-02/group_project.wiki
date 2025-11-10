Handling the dataset

Handling the dataset data in pysindy

PySINDy configuration

Optimization or correctness techniques

(Section)[https://pysindy.readthedocs.io/en/latest/index.html#related-packages]
GUI for PySINDy(SEED2.0)[https://github.com/M-Vause/SEED2.0]

(Section)[https://pysindy.readthedocs.io/en/latest/examples/tutorial_1/example.html#Generating-data-and-fitting-pysindy-models.]
pysindy requires training data, typically observations of time series data. Observation arrays follow the following axis conventions: (spatial_1, ..., spatial_n, time, coordinate). For ODEs (no spatial dependence), that means the first axis is time, the second axis is coordinate. pysindy also requires the timepoints of the observations. While there are several ways to pass this information, the most straightfowrads is a 1-D array of timepoints.

(Section)[https://pysindy.readthedocs.io/en/latest/examples/tutorial_1/example.html#Creating-the-model-object]