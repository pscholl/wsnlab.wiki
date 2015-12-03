# Building for an Embedded Target

 Great, we now know how to get traffic in and out of the WSN via standard-compliant ways (hooza!). As mentioned before, for the course you will either use a Contiki process on the Edison and communicate with one of the radio chips which we added. *Or* you can ditch the Edison and work on the MSP430 processor included on board with the radio chips. This would allow you to (maybe) save a lot of battery power, also opens you up to more "traditional" embedded software development. 

 To achieve this however, we will need to port Contiki to this new platform since there is none for the platform we are using yet. You might want to check the [Porting Contiki Paper](https://svn.eecs.jacobs-university.de/svn/eecs/archive/bsc-2007/stan.pdf). We will briefly look into what the neccesary step, to get a working port, are. The overall goal is to be able to compile Contiki applications from the examples/ directory and run them on the provided wsnedi board. Since we also want to communicate with the outside this also requires writing a driver for one of the included radio chips (we can't use both at the same time).

## Step 1: Building a Hello World!

 Contiki really is a library with OS-like features (similar to most µC-OSes). So for compilation, you will always included the whole "OS" with your application and create the typical .hex file to directly upload to the µControllers memory. As you have already seen, there is no memory protection between "processes" and no preemptive multi-tasking. Only cooperative multi-tasking, with the neat little C-trick called proto-threads is there. Porting Contiki therefore means to get a ready-made C library to run on your platform. The minimum platform dependent thing to get Contiki running is to get a timer to provide a tick callback which drives the scheduler for system processes. The second thing to do is to implement 1

 Remember the target layout of the Contiki. For any target you compile for, there is a respective directory under platform/. In there you will the contiki-conf.h header file, which defines default options for 


