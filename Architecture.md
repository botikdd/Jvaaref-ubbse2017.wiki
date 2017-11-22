_**Scope of this document:**_

This wiki page was created in order to help the developers to understand the connections between each process. Moreover it will tear down each process into small parts and components for a better understanding. 


_**Processes:**_

[Communication diagram](https://drive.google.com/file/d/1MJAI5cJIKHDMa5HzLjQrg5P9biuuH2aP/view)

* Camera's thread: Collects information about the environment and after analyzing sends it to the main thread.
* Distance sensor's thread: Collects information about the distance between the car and the surrounding objects and after analyzing sends it to the main thread.
* Main thread: Receives the data from the subthreads mentioned above and sends moving instructions to the engine.  
* Engine: Receives the instructions from the main thread and moves the specific wheels and servo motors.  

_**Components:**_

The project will have four threads on which the decisions, analyses and movements will be executed. In

_**Significant decisions:**_

* We will use python as programming language.
* We will use OpenCV as image processing library.
* We will use sensors based on infra-ray for measuring distance.
* We will use Raspberry Pi3 Model B for collecting and processing all incoming data about the environment
* We use Nucleo module as middle ware between Raspberry Pi3 Model B and the Sensors/electric motors.
* We will use PID in order to regulate the output signal by averaging the input signals.
* We will get the data from Nucleo to Raspberry Pi3 Model B via serial connection.
* We will use Nucle as a kind of communication protocol. The Nucleo will transform the outgoing data from Raspberry Pi3 Model B to a format which is understandable for engines and servo motors, and vice versa (the incoming data from sensors into a format which is understandable for raspberry)


[Component Diagram](https://drive.google.com/file/d/11fjJlKtmWWKGfGJpwA5spypcrK3otAf7/view?usp=sharing)