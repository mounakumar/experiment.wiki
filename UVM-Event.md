The event mechanism provides synchronization between processes. The UVM event provides additional flexibility over the System Verilog event like maintaining the number of event waiters and setting callbacks.  

The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.  

![uvm_event-hierarchy1](https://user-images.githubusercontent.com/110443214/199658538-f856caf0-a020-45f7-b244-caa7fa96ecfa.jpg)

                                            Figure.1.uvm_event hierarchy


## UVM Event Methods

Type | Methods | Description
-- | -- | --
function | new | Creates a new object for the event
task | wait_on | Waits for the event to be activated for the first time until the event is reset. This task returns immediately if the event has already been triggered.
task | wait_off | For an already triggered event, this task waits for an event to be turned ‘off’ via a call to reset function.
task | wait_trigger | Waits for the event to be triggered
task | wait_ptrigger | Waits for a persistent trigger of the event. The trigger views as persistent within a given time slice to avoid a race condition.
function | is_on | Returns 1 if an event has triggered.
function | is_off | Returns 1 if an event has not been triggered.
function | get_trigger_time | To get time at which event was last triggered. The time reruns 0 if an event has been reset or not triggered.
function | reset | Resets event to its off state. No callbacks are called during reset.
function | get_num_waiters | Returns the number of processes waiting on that event.
function | cancel | Decrement the number of waiters at the event.

* **new** - Creates a new event object

* **wait_trigger** - Waits for an event to be triggered

* **wait_ptrigger** - Waits for a persistent trigger of the event, avoids race conditions

* **wait_on** - Waits for the event to be activated for the first time, returns immediately if the event is already triggered

* **wait_off** - Returns if the event is off, else waits for the event turned off via reset event call

* **is_on** - Returns 1 if the event has triggered

* **is_off** - Returns 1 if the event has not been triggered

* **reset** - resets the event to its off state

* **get_trigger_time** - Returns the last time at which the event got triggered is_on is_off reset

* **get_num_waiters** - Returns the number of processes waiting on the event


**UVM Event Syntax**

       event_name; // Event declaration

       event_name = new(); // Creating an event

       event_name.trigger();  // Triggering event

       event_name.wait_trigger(); // Waiting for event trigger



