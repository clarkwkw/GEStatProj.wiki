This is an implementation of neural network in Python 2. (Since the library is not stable in R.)

###File Structure:
`neural_network.py`: Contains most of the functionalities required. Not directly executable

`train_entry.py`: Trains a network on questions available on entry survey (and also background info)

`train_exit.py`: Trains a network on questions available on entry and exit survey (and also background info)

`test_entry.py`: Predicts student grades with data from entry survey (a trained model should be provided)

`test_exit.py`: Predicts students grades with data from entry and exit survey (a trained model should be provided)


###Network Structure:
(simplified representation)

![Network Structure](https://dl.dropboxusercontent.com/u/38578127/GEStatProject/neural%20network.png)

###Prerequisite:
Before executing any part of the program, make sure you have:

1. Installed [Python 2.7](https://www.python.org/download/releases/2.7/)

2. Installed [Tensorflow](https://www.tensorflow.org/) library on Python

3. Installed numpy library on Python (probably installed when installing Tensorflow)

4. Pre-processed the data, including: 

   a. Converting multiple-choice question to multiple binary columns

   b. Grouping grades to one of "A", "B", "C", "D" and "F"

   c. Removing any record that has blank answer (besides columns edited in a. and b.)
   (These can be done by running inputCSV.R and preprocess.R sequentially.)

5. Changed the parameters to suit your needs, including:
   network structure, training parameters, path to csv files, ...

###Usage:
`python %corresponding_py_file%`

###Enquiry:
For more information, feel free to ask Clark.