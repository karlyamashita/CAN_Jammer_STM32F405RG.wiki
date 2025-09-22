Welcome to the CAN_Jammer_STM32F405RG wiki!

### Early development stage
The CAN Jammer is in development stage. Currently the FW will relay CAN messages back and forth between CAN1 and CAN2. Currently in CAN-X, you can view which side the messages are coming in from, CAN1 or CAN2. I'm still working on CAN-X software to block/pass and bit/byte manipulate. 

### *** Manufacturers *** 
I'm looking for manufacturers that have dual CAN bus devices with one STM32 that allow users to flash their own Firmware on it. 

## Description
The CAN Jammer is a CAN hacking device that acts as a gateway between the Target Node and the rest of the Nodes in a CAN bus network. Yes, you do have to cut the wires and splice the CAN Jammer in between. 

Usually with other CAN sniffers, you would be tapping into the CAN bus and monitoring all CAN messages. If you don't know which CAN ID the nodes are sending, then you can't determine what CAN messages the Target Node is sending. Unless you unplug the target device and plug it in to see what new CAN messages there are, but that doesn't guarantee new CAN messages are from the target device. Some other node could be responding to the Target device.

What this CAN Jammer will help with:
* It displays which side the CAN messages are coming from, CAN1 or CAN2.
* It can block certain CAN ID's from passing through.
  * Or you can block all CAN ID's except for the ID's that you do want to pass through.
* You can mask which bits of certain bytes that you want to either toggle, set high or set low.
* You can select which bytes you want to override with specific byte values.
* You can send CAN messages to either CAN1 or CAN2 side, isolated from the opposite side.

<img width="1024" height="609" alt="Image" src="https://github.com/user-attachments/assets/9419c315-3baa-4cbc-ba5d-8452d9d5ef27" />

### Example screen shot
Here is an example where CAN1 is the Radio side and CAN2 is the vehicle side. Of course in the real vehicle environment there will be many messages but here I am simulating a handful of CAN messages. Because we know the Radio is on CAN1 side, we can see all the ID's that it is sending.

<img width="875" height="200" alt="Image" src="https://github.com/user-attachments/assets/22e0ac3b-0854-4624-9137-8b44e754274e" />

### Firmware
The CAN Jammer firmware is based off the STM32F105RB microcontroller using a 8MHz external crystal.
* Main system clock is 72MHz.
* APB1 clock is at max 36MHz.
* Uses only FIFO0 for CAN receive.
  * The firmware uses a queue buffer for the CAN messges which is very efficient in buffering the CAN messages.
* Uses a queue for CAN Tx messages.
  * Even if the 3 Tx mailboxes are full, the queue will efficiently buffer and then send the CAN messages when any of the mailboxes are empty.
* The USB clock is the standard 48MHz
  * The USB data is queued in a similar fashion like the CAN messages.

### Hardware
I'm using a USBCAN-2A. I've read on Hackaday.io that someone bought one and it had a STM32F407VET6. Unfortunately, mine came with an GD32F105RB by Gigadevice. However, I still wrote the FW for a STM32F105RB in STM32CubeIDE as I read that the code should run on the GD32F105RB with no issues. Well, I tried programming the GD32F105RB with the hex file in STM32Cube Programmer, but it did not run. I ended up replacing it with an STM32F105RB in which the FW ran just fine.

<img alt="Image" src="https://github.com/user-attachments/assets/6f29a5ad-f88d-4a6a-a328-99a703d3165c" />

### SWD header
The pinout is shown in the picture. You can use an ST-LinkV2 to program it. I soldered a 5 pin connector to the PCB.

<img alt="Image" src="https://github.com/user-attachments/assets/33eb07dc-eff8-4ee6-873e-59642ad3c16c" />

### Software
The CAN Jammer uses the [CAN-X](https://github.com/karlyamashita/CAN-X) software, which is in development stage.

<img alt="Image" src="https://github.com/user-attachments/assets/4e5a880e-99f8-4b31-a96d-a88da3804681" />
