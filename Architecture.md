__**Scope of this document:**__

This wiki page was created in order to help the developers to understand the connections between each process. Moreover it will tear down each process into small parts and components for a better understanding. 


_**Processes:**_
[Communication diagram](https://drive.google.com/file/d/1MJAI5cJIKHDMa5HzLjQrg5P9biuuH2aP/view)

* Camera's thread: Collects information about the environment and after analyzing sends it to the main thread.
* Distance sensor's thread: Collects information about the distance between the car and the surrounding objects and after analyzing sends it to the main thread.
* Main thread: Receives the data from the subthreads mentioned above and sends moving instructions to the engine.  
* Engine: Receives the instructions from the main thread and moves the specific wheels and servo motors.  






