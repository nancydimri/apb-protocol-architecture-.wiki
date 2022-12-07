In a system on a-chip (SoC) design, Advanced Microcontroller Bus Architecture (AMBA) is used as an on-chip bus. The AMBA bus architecture consists of 
three components - 
1. Advanced High-Performance Bus (AHB)
2. Advanced System Bus (ASB)
3. Advanced Peripheral Bus (APB)  

* AMBA AHB or ASB is a high-performance bus and has higher bandwidth. So, the components requiring higher bandwidth like High Bandwidth on-chip RAM, High-performance ARM processor, High Bandwidth Memory Interface and DMA bus master are connected to the AHB or ASB.  

* AMBA APB is low bandwidth and low-performance bus. So, the components requiring lower bandwidth like the peripheral devices such as UART, Keypad, Timer and PIO (Peripheral Input Output) devices are connected to the APB.  
  
* The bridge connects the high-performance AHB or ASB bus to the APB bus[4]. So, for APB the bridge acts as the master and all the devices connected on the APB bus act as the slave.  
* The component on the high-performance bus initiates the transactions and transfers them to the peripherals connected to the APB. So, at a time the bridge is used for communication between the high-performance bus and the peripheral devices.  


## APB DESIGN  

* The APB is a member of the AMBA 3 protocol family which implements a low-cost interface which minimizes power consumption and reduces interface complexity. Since APB has an unpipelined protocol.  
*  Therefore, it interfaces to the low bandwidth peripherals that do not demand the high performance of the pipelined bus interface.  
*  All the signal transitions are associated with the rising edge of the clock which makes it simple to integrate APB peripherals into any design flow.   * APB can interface with the AMBA AHB-Lite and AMBA Advanced Extensible Interface (AXI).   
* APB can also be used to access the programmable control registers of the peripheral devices.  







