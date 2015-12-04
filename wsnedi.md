 The wsnedi daughter board is a collection of two radio transceivers and an MSP430 chip. The MSP430 can optionally be used to control the sensors on the platypus and the radio transceivers. Additionally level shifters are included to make the busses compatible with the Edison. See the schematic for more details on the hookup and wiring with this board. Please note that this board will be available next week.

![wsnedi_schematic.png](wsnedi_schematic)

 We will now look at each component and its wiring to the MSP430 and Intel Edison.

# DWM100 Module

 It's an ultra-wideband wireless transceiver, capable of providing indoor localization with an accuracy of 10cm. It is connected via the SPI bus to both controllers. 


