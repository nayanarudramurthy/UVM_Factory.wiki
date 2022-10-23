# uvm_factory  
As the name says, uvm_factory is used to create objects and components. UVM Factory is also known as Factory registration. With the help of lightweight proxies, Object and component types are registered with the factory to the actual objects and components being created.   

**There are three ways to write class for uvm_object and  uvm_component**   
1. Factory registration  
2. Default constructor new()   
3. Component and object creation   

## Factory registration  
Using a pre-defined factory macro both uvm_object and uvm_component must be registered with the factory.

     class reg_seq extends uvm_sequence #(seq_item);
     // factory registration for sequence
     `uvm_object_utils(reg_seq)
      ...
      ...
    endclass
