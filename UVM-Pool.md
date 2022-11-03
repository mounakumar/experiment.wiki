# UVM Pool 


The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.

![POOL](https://user-images.githubusercontent.com/110443214/199667161-dc3065cc-28a9-4cbb-8bae-ccb27bd8e365.png)

                                 Figure.1.uvm_pool hierarchy


**uvm_pool class declaration:**

`class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object`


## uvm_pool methods

Function | Description
-- | --
| Creates a new pool with the given name  
 () | Returns the singleton global pool for the item type, T
 (KEY key) | Returns the specified item instance from global pool
 (KEY key) | Returns item with the given key if one exists, else a new item will be created and returned
 (KEY key, T item) | Adds the given key value pair to the pool if key does not exist, else it will be overwritten
() | Returns the number of keys stored in the pool
 (KEY key) | Removes the item with the given key from the pool
 (KEY key) | Returns 1 if an item with the given key already exists in the pool, else returns 0
 (ref KEY key) | Returns the key of the first item in the pool via ref argument
 (ref KEY key) | Returns key of the last item in the pool via ref argument
 (ref KEY key) | Returns key of the next item in the pool via ref argument
 (ref KEY key) | Removes key of the previous item in the pool via ref argument


Function | Description
-- | --
**new** | function new (string name = "") | Creates a new pool with the given name
**get_global_pool** | static function this_type get_global_pool () | Returns the singleton global pool for the item type, T
**get_global** | static function T get_global (KEY key) | Returns the specified item instance from global pool
**get** | virtual function T get (KEY key) | Returns item with the given key if one exists, else a new item will be created and returned
**add** | virtual function void add (KEY key, T item) | Adds the given key value pair to the pool if key does not exist, else it will be overwritten
**num** | virtual function int num() | Returns the number of keys stored in the pool
**delete** | virtual function void delete (KEY key) | Removes the item with the given key from the pool
**exists** | virtual function int exists (KEY key) | Returns 1 if an item with the given key already exists in the pool, else returns 0
**first** | virtual function int first (ref KEY key) | Returns the key of the first item in the pool via ref argument
**last** | virtual function int last (ref KEY key) | Returns key of the last item in the pool via ref argument
**next** | virtual function int next (ref KEY key) | Returns key of the next item in the pool via ref argument
**prev** | virtual function int prev (ref KEY key) | Removes key of the previous item in the pool via ref argument






## uvm_event

The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.  

![event1](https://user-images.githubusercontent.com/110443214/199667079-714bf152-02b2-4b1e-9f7a-f781620c928b.png)
                                            
                                 Figure.2.uvm_event hierarchy

**UVM Event Syntax**

       uvm_event event_name; // Event declaration

       event_name = new(); // Creating an event

       event_name.trigger();  // Triggering event

       event_name.wait_trigger(); // Waiting for event trigger


