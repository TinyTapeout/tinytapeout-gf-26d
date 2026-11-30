<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
This is a simple 32 instructions 13bits core. There is 3 different instruction. 


### WRITING THE PROGRAM
Each instructions consist of 13 bits, the first 2 MSB  are the opcode to know which instructions to use. Then the second two are adress of the register. The last nine bits are the data bits.

Registers :
- TX (11) that is directly wired to the output tx. This register in only 1 bit.
- n (10) that is traditionnlly used to create a loop to wait for the target baudrate. This register is 9 bits.
- OSR (00) that is the data you want to send. This register is 8 bits. 
- x (01) that is tradionnaly used to create the loop to send the 8 bits of OSR. This register is 3 bits.

Opcode : 
JMP (01) that will jump to the instruction number of data field if the value if the register given by the adress is different than 0 and then it will decrease this number by 1. If the number is already 0, the core jump to the next instruction.
SET (11) it will set the register of the adress to the number in the data field. 
OUT (10) it will send the LSB of OSR to tx and then shift OSR to the right.

Example : 

set n, 13 in instruction is 11 10 000001101, it will set the register n to the value 13.

out tx, 1 in binary is 10 11 000000001, it will set tx to the LSB of OSR and then shift OSR to the right. The data field is no read and we can only use it with the adress tx. 

jmp n, 1 in binary is 01 10 000000001, it will jump to the instruction 1 if n is different from 0 and then it will decrease n by 1. If n is already 0 it will jump to the next instruction. 


## How to test

A simple test is writing "OK" with the UART protocol 8N1.

First you need to load this instruction into the core :

set tx, 0
set OSR, 0x4F # 0x4F is "O" in ASCII
set n, 212 #you can change this number depending of your target baudrate. You calculate it by doing : number of clock cycle - 5. Here it's 217 - 5 = 212. 
set x,7
start_loop_1:
    jmp n-- start_loop_1

bitloop1:
    out tx, 1
    set n, 213 #you can change this number depending of your target baudrate. You calculate it by doing : number of clock cycle - 4. Here it's 217 - 4 = 213. 
    in_loop_1:
        jmp n-- in_loop_1
    jmp x-- bitloop1 
set tx,1
set n,214 #you can change this number depending of your target baudrate.  You calculate it by doing : number of clock cycle - 3. Here it's 217 - 3 = 214. 
end_loop_1:
    jmp n-- end_loop_1

set tx, 0
set OSR, 0x4B # 0x4B is "K" in ASCII
set n, 212 #you can change this number depending of your target baudrate. 
set x,7
start_loop_2:
    jmp n-- start_loop_2

bitloop2:
    out tx, 1
    set n, 213 #you can change this number depending of your target baudrate. 
    in_loop_2:
        jmp n-- in_loop_2
    jmp x-- bitloop2 
set tx,1
set n,214 #you can change this number depending of your target baudrate. 
end_loop_2:
    jmp n-- end_loop_2

infinite_loop:
    set n,1
    jmp n-- infinite_loop


You can use the encoder.py script in /test to encode these instructions in binary that will be read by the core. Then you load the instructions.
Here in this example we consider that the baud rate is 115200 and the clock frequency is 25MHz hence one bit will last 217 clock cycle. Because 25Mhz/115200 = 217. 

### LOADING THE PROGRAM

First we need to put a global reset. For that put reset_n to 0 during at least one period, strobe has to at 0 during the reset. During the loading at any time, you must put the loading pin to 1 and the reset_n to 1. 

You can put the instruction you want to load on the dedicated pin ({uio_in[4:0], ui_in}). Then you put strobe to 1 during at least one period. Immediately after releasing the strobe you have to ensure that your microcontroller to put the instruction you want to load during at least 5 period, in order to wait the synchronized strobe to reach the core. Then you can put the second instruction and put the strobe to 1 again. To cancel a loading you can briefly release the loading, during one period and the put it back it will reset the counter and you will be able to write the first instruction again.

### RUNNING THE PROGRAMM

As soon as you have loaded the 32 instruction, you can release the loading and the programm will run immediately. Then with your receptor you note the bit emmited by the output uo[0].


## External hardware

Microcontroller to load and a receptor to read the output. 