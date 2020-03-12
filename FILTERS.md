
**KALMAN FILTER**

**USEFUL LINKS**: http://ros-developer.com/2019/04/10/kalman-filter-explained-with-python-code-from-scratch/

**LIBRARY**: The implementation of Kalman filter was custom and it does not include any libraries except for processing matrices. It used NumPy as the base for all matrix operations. Please refer to the original documentation from NumPy website for more details.

**OVERVIEW:**

Kalman filtering, also known as linear quadratic estimation (LQE), is an algorithm that uses a series of measurements observed over time, containing statistical noise and other inaccuracies, and produces estimates of unknown variables that tend to be more accurate than those based on a single measurement alone, by estimating a joint probability distribution over the variables for each timeframe. Please refer online for more details.

**MECHANISM:**

The Kalman filter is a 7-step process that iterates recursively until the program is stopped. 

**STEP 1**: After modelling the system using the equations of kinematics, the filter produces a predicted stated based on the distance and velocity received from the sensors.

**STEP 2**: The filter calculates the process covariance matrix with the error in positions and error in velocity, this is calibration data which is obtained by testing the system with physical hardware. 

**STEP 3**:The filter calculates predicted process covariance matrix based on the process covariance matrix and includes any errors in measurements. 

**STEP 4**:The filter calculates the Kalman gain using the original data received and the predicted process covariance matrix. 

**STEP 5**: The filter now adds the new measurements from the sensors along with any errors in observation due to physical hardware limitations and delay in processing.

**STEP 6**: The filter now calculates the current state using the predicted state in step1 and Kalman gain in step5 and outputs the new measurements. 

**STEP 7**: The filter now updates the process covariance matrix from step using the new data and the errors calculated for the next iteration of the filter.

--------------------------------------------------------------------------------------------------------------------------

**ALPHATRIMMER**

**LIBRARY**: The implementation of Alphatrimmer filter was custom and it does not include any libraries.

**OVERVIEW**: 

The alpha-trimmed mean filter is based on order statistics and varies between a median and a mean filter. It is used when a signal contains both short and long tailed types of noise (e.g. both Gaussian and salt and pepper noise). It is a variation of a 2D filter used in image processing adapted for 1D signal processing. It is similar in process to a moving mean filter for a stream of data. 

**MECHANISM**:

Alphatrimmer is a 2-step filter that filters out statically unlikely noise from the signal. 

**STEP 1**: The filter creates a window of variable length(can be adjusted in the code) to move over the stream of data and once the window size has been populated with enough readings, the window is passed onto the next step.

**STEP 2**: The filter takes an alpha size as an input to decide the length of the trimmer, this can be specified in the code. Please refer to in code comments for more details. Once the Alpha size is decided, the filter now sorts the values in ascending order and “trims” off the alphasize/2 number of elements from the start of the sorted list as well as the end. This ensure that all values output from the filter are values that were captured within the same time frame of few milliseconds. Timing of the filter can be adjusted in the code. This ensures that all values output from the filter have no random high or low noise values.

--------------------------------------------------------------------------------------------------------------------------

**COMPLEMENTARY FILTER**

**LIBRARY**: The implementation of complementary filter was custom, and it does not include any libraries.

**OVERVIEW**: 

The alpha-trimmed mean filter is based on order statistics and varies between a median and a mean filter. It is used when a signal contains both short and long tailed types of noise (e.g. both Gaussian and salt and pepper noise). It is a variation of a 2D filter used in image processing adapted for 1D signal processing. It is similar in process to a moving mean filter for a stream of data. 

**MECHANISM**:
Alphatrimmer is a 2-step filter that filters out statically unlikely noise from the signal. 

**STEP 1**: The filter creates a window of variable length(can be adjusted in the code) to move over the stream of data and once the window size has been populated with enough readings, the window is passed onto the next step.

**STEP 2**: The filter takes an alpha size as an input to decide the length of the trimmer, this can be specified in the code. Please refer to in code comments for more details. Once the Alpha size is decided, the filter now sorts the values in ascending order and “trims” off the alphasize/2 number of elements from the start of the sorted list as well as the end. This ensure that all values output from the filter are values that were captured within the same time frame of few milliseconds. Timing of the filter can be adjusted in the code. This ensures that all values output from the filter have no random high or low noise values.

