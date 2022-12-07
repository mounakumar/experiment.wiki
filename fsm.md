
![apb_fsm drawio (4)](https://user-images.githubusercontent.com/110443214/206110893-dc1941b6-37d0-4bd3-988f-b00613187400.png)




**1.IDLE**   

This is the default state of the APB, where PSELx=0 and PENABLE=0. 

**2.SETUP**

 When a transfer is required the bus moves into the SETUP state, where the appropriate select signal, PSELx, is asserted. The bus only remains in the SETUP state for one clock cycle and always moves to the ACCESS state on the next 
rising edge of the clock.

**3.ACCESS** 

The enable signal, PENABLE, is asserted in the ACCESS state. The address, 
write, select, and write data signals must remain stable during the transition from 
the SETUP to ACCESS state.  
Exit from the ACCESS state is controlled by the PREADY signal from the slave:  
• If PREADY is held LOW by the slave then the peripheral bus remains in the ACCESS state.    
• If PREADY is driven HIGH by the slave then the ACCESS state is exited and the bus returns to the IDLE state if no more transfers are required. Alternatively, the bus moves directly to the SETUP state if another transfer follows.  