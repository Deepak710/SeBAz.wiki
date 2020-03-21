# Understanding optionsParser.py

This page explains what [optionsParser.py](https://github.com/Deepak710/SeBAz/blob/master/linux/modules/optionsParser.py "") does

To start off, this module takes the arguments got from the user using [argumentParser.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-argumentParser.py "") and filters the corresponding `benchmark_` variable from [benchmarks.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-benchmarks.py "")

## functions

* **`get_recommendations`**
This function weeds out those recommendations that the user wanted, using the different criteria as passed in `options`, and returns the necessary benchmarks list

* **`disp_exp`**
In addition to weeding out the recommendations as  specified in `options`, this function also prints the control in a human readable format on the terminal. The function makes the program *quit* after displaying the necessary information.