# The Proposed Problems

1. Create a program using the MPI library in which each node in the cluster independently calculates the value of π.

2. Create a second version of the code so that different processes in the cluster calculate the value for different ranges of i. Example: Consider you have 2 processes, the process of rank 0 calculates the summation for i from 1 to N/2 and the process of rank 1 calculates the summation for i from N/2+1 to N. Have each process print out its calculated value. Check, using the calculator, that the value of π is correct.

3. In the third version of the code, use the MPI library features to divide the sum operation among several processes (note that the number of processes must be a multiple of N=840) and each process performs its calculation, sends its result to the master process that receives these values and performs the summation sum (use send and recv).

4. A fourth version of the code should use the Reduce method to perform the summation.

Once you have finished creating the four versions of the code, use the MPI_Wtime function to calculate the time consumed for the calculation. It is important to note that to ensure that the calculation consumes a reasonable amount of time, you will have to perform the calculation of π several times. 
