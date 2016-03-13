Welcome to the Arduino-based Phasemeter wiki!

This project was initiated to provide a synchronization mean between a CPU board and an IO board in a VME-based test bench architecture:
- The CPU is updating a model of a plant.
- The IO board is transmitting the state vector of the plant to a control computer under tests
The CPU and IO boards are asynchronous (i.e. the IO board has its own clock and its own automaton to automatically generate its output frame from the content of a shared memory written by the CPU) so that the group delay is time varying (saw tooth profile). 

Such a varying group delay is not desirable for the fidelity of the tests. In order to overcome this group delay issue, a synchronization mechanism was designed, based on a PLL (Phase Lock Loop):
-	The CPU is transmitting a pulse on an UART output (transmits a single NULL character) just after updating the plant model ;
-	A packet detector is connected at the output of the IO board and generates another pulse synchronized with the transmitted frame ;
-	Both pulses (the CPU one and the IO board one) are acquired by  an Arduino Uno board ;
-	The Arduino board acts as a phasemeter: it measures the time elapsed between the two pulses and transmits it to the CPU board over an UART ;
-	The CPU is adjusting its computation rate proportionally to the received time lag.
This results in a first order PLL that locks the CPU computation rate on the IO board transmission rate.


