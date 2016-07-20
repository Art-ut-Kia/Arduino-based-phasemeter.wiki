# Welcome to the Arduino-based Phasemeter wiki!

This project was initiated to implement a synchronization feature between a CPU board and an IO board in a VME-based test bench architecture:
- The CPU is updating a simulation model of a plant.
- The IO board is transmitting the state vector of the plant to a control computer under tests.

The CPU and IO boards are asynchronous (i.e. the IO board has its own clock and its own automaton to generate autonomously its output frame from the content of a shared memory written by the CPU) so that the group delay is time varying (sawtooth profile). 

Such a time-varying group delay is not desirable for the fidelity of the tests. In order to overcome this group delay issue, a synchronization mechanism was designed, based on a PLL (Phase Lock Loop):
- The CPU is emitting a pulse (by transmitting a single NULL character on an UART output) just after updating the plant model;
- A packet detector is connected at the output of the IO board to generate another pulse, synchronized with the transmitted frame;
- Both pulses (the CPU's and the IO's) are acquired by an Arduino Uno board;
- The Arduino board acts as a phasemeter: it measures the time elapsed between the two pulses and transmits it to the CPU board over its UART link;
- The CPU is adjusting its computation rate proportionally to the received time lag.

All this stuff results in a first order PLL that locks the CPU computation rate on the IO board transmission rate:

<img src=https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/PLL.png width=300>

## How does the phasemeter works?
The two pulses are connected to the digital inputs #2 and #3 of the Arduino Uno. These inputs were selected because they have the capability to generate interrupts ([Arduino site / AttachInterrupt() function](https://www.arduino.cc/en/Reference/AttachInterrupt)).
A global variable (t0) is used to memorize the date of the falling edge of signal on input #2.
The handler of the interrupt attached to this pin #2 just transfers the microsecond resolution timer content to this global variable.
The handler of the interrupt attached to the other pulse input (pin #3) calculates the time elapsed from t0 up to the falling edge on pin #3 and transmits it over the UART.
There are two versions of the transmission:
- The first one is intended to simplify the tests. The time in microseconds is simply converted into an ASCII string terminated by an end of line code: println(micros()-t0). This string is directly readable with the serial monitor of the Arduino IDE.
- The second one is much more efficient from bandwidth perspective and easier to decode at the CPU board level. It consists in a unique character (range: [0 … 255]) that encodes the time elapsed with an LSB of 128µs (the range is therefore of [0 … 32.64ms]).

## Testing the phasemeter
In a first step, the phasemeter was self tested.
It can be noted that the phasemeter sketch is only made of two interrupt handlers. However one can also notice that the loop() function contains some code. This code is only intended to generate signals on pins #4 & #5. Just by connecting these signals respectively to pins #2 & #3 permits to perform some minimal tests of the phasemeter:
![Phasemeter in auto-test configuration](https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/ArduinoPhaseMeterAutotest.jpg)
When setting a time difference of 3ms between falling edges, the phasemeter provides a reading of 3033µs with a jitter of 3.7µs:
![Phasemeter bias and jitter](https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/PhasemeterJitter.png)

In order to improve the test coverage, a dedicated test circuit was developed. It consists in a double 50Hz digital signal generator. The oscillators are based on CD4093 Schmitt triggers:
![phasemeter test circuit schematics](https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/Two50HzGenerators.png)
The frequencies of the two signals were measured at 45Hz while a frequency of 50Hz was targeted. However one of the oscillators is fitted with a poty that enables to adjust its frequency. The frequency offset was tuned at 0.2Hz.

The double 50Hz generator connected to the Arduino-based phasemeter:
![double 50Hz generator connected to the phasemeter](https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/PhaseMeterFullTest.jpg)
The following plot depicts a typical reading of the phasemeter:
![Phasemeter full test plot](https://github.com/Art-ut-Kia/Arduino-based-phasemeter/blob/master/WikiPictures/PhasemeterFullTest.png)
This plot shows that the test oscillators have bad stabilities. The 5Hz oscillation is probably an effect of the 50Hz mains that modulates the frequency of the Schmitt triggers oscillators (beating frequency between 50Hz and 45Hz). Moreover, the expected saw tooth signal is severely distorted. This is probably due to a tendency to phase locking of the two Schmitt triggers oscillators the one onto the other.

Despite this ugly plot, the objective is met: the test coverage is complete with all phases exercised, from 0 up to more than 20ms.

## Improvment: phase measurement is displayed on an 2x16 LCD
TODO:
- add a picture of the phasemeter and its LCD
- add a detailed description of the LCD connection to the arduino

