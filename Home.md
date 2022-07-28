# Musical notes detector with the algorithm KNN

This is a small proyect made on a jupyter notebook file where i archive a 100% sucess on detecting the pitch and its correspondent musical note using KNN

1) First it uses the same pitch extracting algorithm for both training and testing samples

2) For the training section , it uses a revisionated way of undersatanding the KNN algorithm which imposes some extra restrictions. Specifically, this two:

- Its necesary for an expected output have atleast one input registered with that output at the training process. For example, if we expect to detect a A4, 
but our training only targets from A1 to G#3 , the system will detect G#3 due to its the closest pitch registered or the closest "point" on the KNN graphic. In other words, we need for every output at least one close "point" on the KNN graphic, when we have more than one we will say that we have a cluster of points around some expected output. Conclusion , we need to introduce at least one sample representing every pitch we want out ML to detect, wich it is 12 samples per musical octave (A,A#,B,C,C#,D,D#,E,F,F#,G,G#).

- Every cluster must have the same size (amount of points) to avoid errors based on unblanaced probability for K values >1. Example: if you choose a K=3 
in data pool with a B cluster with size 3 and a C cluster with size 1 , then you introduce a C test sample , it will be false detected as a B due to the selection of the algorithm will be (B,B,C). Otherwise, if you had both B and C cluster with size = 2 , the algorithm will select (C,C,B) resulting in a C correct result.

