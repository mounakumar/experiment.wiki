
**Code snippet**

**Transaction class**

      class transaction extends uvm_sequence_item;
      rand bit [3:0] a;
      rand bit [3:0] b;
      bit [4:0] y;

      function new(input string name = "transaction");
      super.new(name);
      endfunction

      `uvm_object_utils_begin(transaction)
      `uvm_field_int(a,UVM_DEFAULT)
      `uvm_field_int(b,UVM_DEFAULT)
      `uvm_field_int(y,UVM_DEFAULT)
      `uvm_object_utils_end

       endclass  

**Sequence class**

       class sequence1 extends uvm_sequence#(transaction);
       `uvm_object_utils(sequence1)
        transaction trans;

       function new(string name = "sequence1");
       super.new(name);    
       endfunction

       virtual task body();
       begin

       //creating an item 

       trans = transaction::type_id::create("trans");

       `uvm_info("Sequence","Sequence item is created",UVM_NONE)

        wait_for_grant();
        `uvm_info("Sequence","Grant received now randomizing the data",UVM_NONE)
        
        assert(trans.randomize());
        `uvm_info("Sequence",$sformatf("randomised value, a:%0d , b:%0d" ,trans.a,trans.b), UVM_NONE);
        `uvm_info("Sequence","Randmization done and now sent request to driver",UVM_NONE)
        
        send_request(trans);
        `uvm_info("Sequence","Waiting for item done response from driver",UVM_NONE);
       
        wait_for_item_done();
        `uvm_info("Sequence","Ack.recieved from driver,Sequence ended",UVM_NONE)
         
        end
        endtask

        endclass

**Driver class**

       class driver extends uvm_driver#(transaction);
       `uvm_component_utils(driver)
       transaction trans;

       function new(input string name = "DRV", uvm_component parent);
       super.new(name,parent);
       endfunction

       virtual task run_phase(uvm_phase phase); 
       trans = transaction::type_id::create("trans");
       forever begin
       `uvm_info("Driver", "Waiting for data from sequencer", UVM_NONE);
       
       //get an item from sequencer using get_next method
       //Instead of get_next_item, we can use get(req)
       seq_item_port.get_next_item(req);
       `uvm_info("Driver", $sformatf("Start driving data, a : %0d b:%0d", req.a, req.b), UVM_NONE);

       //call the item_done method to send the request item back to sequencer
       //Instead of item_done, we can use put(req)
       seq_item_port.item_done();     
       `uvm_info("Driver", $sformatf("Finish driving data, a : %0d b:%0d", req.a, req.b), UVM_NONE);
     
       end
       endtask

       endclass


**Output**

Below figure shows the output of Driver sequence handshake mechanism.  

![get_next1](https://user-images.githubusercontent.com/110443214/199060068-fda57227-0de5-4c64-a918-55a3bf7fab0d.png)

                                 Figure.2.Output of sequence driver handshake mechanism

* Initially the driver is waiting for data from the sequence through sequencer using TLM ports.  
* In sequence class the sequence items are created using create method.  
* When the sequencer receives the wait_for_grant call, it sends to sequence block and the data gets randomized.  
* After randomization i.e a=6 and b=15, the request is send to driver through sequencer and it is waiting for item_done response from driver.  
* Then the driver starts driving data i.e a=6 and b=15, after finishes, the driver will wait for the next data from the sequence and at the same time driver will send acknowledgement to sequencer as item done.
* After these process, then it will create next item.

