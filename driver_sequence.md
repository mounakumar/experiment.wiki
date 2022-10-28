## Using get and put methods in driver

![get_put](https://user-images.githubusercontent.com/110443214/198507370-7328a4de-3a3f-4cdd-bf21-3c2c0128582c.jpg)  
                                        
                                        Figure.1. get() and put() method  



* Create a sequence item and register in the factory using the create_item function call.   
* The wait_for_grant issues the request to the sequencer and wait for the grant from the sequencer. It returns when the sequencer has granted the sequence.  
* Randomize the sequence item and send it to the sequencer using send_request call. There should not be any simulation time delay between wait_for_grant and send_request method call.   
* The sequencer forwards the sequence item to the driver with the help of REQ FIFO. This unblocks the get() call and the driver receives the sequence item.  
* The wait_for_item_done() call from the sequence gets blocked until the driver calls the get method.  
* Once the get method is called, the wait_for_item_done() call from sequence gets unblocked immediately without caring about driving the signal from DUT.  
* The get_response call is necessary to call that completes the communication. The get_response method is blocked until the driver calls put(RSP).  
* In the meantime, the driver drives the sequence item to the DUT using a virtual interface handle. Once it is completed, the put(RSP) method is called. This unblocks the get_response method from the sequence. The RSP item is communicated to the sequence by a sequencer with help of RSP FIFO.