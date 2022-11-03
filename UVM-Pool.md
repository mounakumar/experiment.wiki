# UVM Pool 

The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.

**uvm_pool class declaration:**

`class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object`







## uvm_event

The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.  

![uvm_event-hierarchy1](https://user-images.githubusercontent.com/110443214/199658538-f856caf0-a020-45f7-b244-caa7fa96ecfa.jpg)

                                            Figure.1.uvm_event hierarchy
**UVM Event Syntax**

       uvm_event event_name; // Event declaration

       event_name = new(); // Creating an event

       event_name.trigger();  // Triggering event

       event_name.wait_trigger(); // Waiting for event trigger


