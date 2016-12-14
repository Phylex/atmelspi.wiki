#ARMSPI
a packet based SPI-implementation for the stm32 line of IC's

## General Principles

### Interrupt based
The library is based around the ability of the Micro-controller to execute a specific piece of code, if an external event occurs, halting the main process during its execution. This enables a time efficient implementation of the otherwise wait-intensive communication protocols, especially if the other IC is not capable of sustaining the clock speeds theoretically possible with the master IC used.

