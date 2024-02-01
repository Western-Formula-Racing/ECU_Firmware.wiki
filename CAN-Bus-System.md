The CAN Bus is abstracted in this project by a library I am developing to be a bit more of a user friendly CAN system for FSAE/Similar projects that should make get publishing and subscribing to signals much easier. I'm also biased and think it's the coolest aspect of this project. 

# Requirements
1. Publisher/Subscriber system for extracting **signals** from messages on the bus. A signal can be thought of a variable stored in a portion of a CAN data-frame
2. Ability to tie variables directly to a signal such that the interface publishing/subscribing to a system doesn't need to manually invoke a update/read of a signal every time the underlying value is updated, the idea is to be set-and-forget 
3. Consistent message publishing at pre-defined intervals to keep bus-load consistent 


With these requirements in mind, the structures and functions to be associated with the FS_CAN can be easily defined. (please reference `CAN/FS_CAN.h` for the most up to date info, as some things may have changed since writing this wiki) 

## Structures 
### `CAN_MSG`
The `CAN_MSG` struct defines our standard CAN message that we can expect to transmit or receive on the bus. There are only really 2 things we care about with respect to a message; it's Identifier (ID) and the signals we want to extract from it. As such the `CAN_MSG` struct contains a single integer containing the message ID, as well as a Vector containing the signals we would want to extract. 

```
    struct CAN_MSG
    {
        u_int16_t id;
        std::vector<CAN_SIGNAL *> signals;
    };
```
### `CAN_SIGNAL`
This structure contains several key parameters that are typically defined in a CAN Database file (DBC). These parameters basically tell us how to take the 64-bit data-field in a CAN message, and extract the signal from it. The other key aspect of this structure is the `data` pointer. This is a pointer that points to the variable we are looking to either read or transmit over CAN. When we create an instance of `CAN_SIGNAL`, it must be tied to the variable we are looking to associate with it. More on this in the example section.

```
   struct CAN_SIGNAL
    {
        float* data;
        uint8_t start_bit;
        uint8_t data_length;
        bool isIntel;
        float factor;
        float offset;
    };
```

## Functions
#### ` FS_CAN(FlexCAN_T4_Base *canHandle);`
This is the constructor for an Instance of FS_CAN. The only parameter is a pointer to an instance of FlexCAN_T4, which is the lower-level CAN library used to interface with the CAN peripheral on the Teensy 4.1 

#### `void subscribe_to_message(CAN_MSG *msg);`
Adds a `CAN_MSG` to a hash-map with the ID as the key and the message as the value. This is used in the interupt service routine (ISR) that is triggered when a message is received to look up the correct message and signals to update the value all in the ISR. 

#### `void CAN_RX_ISR(const CAN_message_t &msg);`
This is the function that is called when a CAN message is received. 

#### `
