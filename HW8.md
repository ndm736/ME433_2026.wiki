Let's play with SPI some more. You may need some of the SPI code from [HW7](https://github.com/ndm736/ME433_2026/wiki/HW7).

## How to write to external RAM

The RP235x series of chips have 520kB of RAM, and either no built in flash memory (x=0) or 2MB (x=4). The Pico 2 W, with a RP2350, has 4MB of external flash, and you can find other breakout boards with as much as 16MB. 

So we are not in short supply of memory, but that is not always the case. Memory is often the most expensive part of a chip, because it [can take up a lot of space](https://siliconpr0n.org/map/raspberry-pi/rp2-b0/single/raspberry-pi_rp2-b0_mcmaster_s1-9_mit20x.jpg), and thus fewer chips can be made from a single [wafer of silicon](https://en.wikipedia.org/wiki/Wafer_(electronics)#/media/File:Wafer_2_Zoll_bis_8_Zoll_2.jpg).  

We will practice using an external memory chip, the [23k256 external SRAM](https://ww1.microchip.com/downloads/en/DeviceDoc/22100F.pdf), with 256kbit of RAM. Remember that RAM is volatile memory, the contents are lost when power is removed. Nonvolatile memory, like Flash EEPROM, would remember the contents when power is removed.

The "256kbit" is organized as 32768 8bit addresses. It uses all the SPI pins, plus has a HOLD pin to prevent changes. We don't need the HOLD, so you can wire it to 3.3V. 

To write into memory, first lower the CS pin, then send an 8bit instruction, then a 16bit address, then the data you want to write there, and raise the CS pin when you are done with the transaction.   

To read from memory,  lower the CS pin, then send an 8bit instruction, then a 16bit address, then read as many bytes as you want, and raise the CS pin when you are done with the transaction.  

The 8bit instructions are 0b00000010 to write and 0b00000011 to read.  

There are 3 operation modes for accessing data. In byte operation, only one byte can be read or written in one transaction. In page operation, the address wraps around a page of 1024 continuous bytes. In sequential operation, the address wraps around the entire memory space. 

To set the mode, send the instruction 0b00000001, followed by 0b00000000 for byte operation, 0b10000000 for page operation, and 0b01000000 for sequential operation.  

The data you put into RAM doesn't have any structure, just bytes. But you might want to put a float in there, which is a 32bit, or 4byte type. To store a float into RAM, you must identify each byte, send, and reassemble when it is read back out.  

## Direct Memory Access, DMA

DMA is the ability to move memory around inside the chip without CPU intervention, after initialization. DMA functions in the SDK are [here](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html#group_hardware_dma).  

A simple example of moving data from one place to another is [here](https://github.com/raspberrypi/pico-examples/blob/master/dma/hello_dma/hello_dma.c).  

A more complicated example, using a loopback UART test, is [here](https://github.com/raspberrypi/pico-examples/blob/master/pio/uart_dma/uart_dma.c).  

An even more complicated example, where one Core of the chip is used to make a voltage, and the other Core and DMA reads the voltage back in with DMA, is [here](https://github.com/raspberrypi/pico-examples/blob/master/adc/dma_capture/dma_capture.c).  

The most relevant to us is [this example](https://github.com/raspberrypi/pico-examples/blob/master/spi/spi_dma/spi_dma.c), where SPI data is sent out and read back in.  

## Assignment 

During initialization, in a loop, calculate 1000 floats representing a single cycle of a sine wave from 0V to 3.3V. Use your bitshifting math from HW7 to turn these values into an unsigned 16 bit number, and save it into the SPI RAM chip.  

Temporarily, in the infinite while loop, read two bytes back from RAM at a time and apply them to the SPI DAC, with a 1mS delay, and verify that you have made a 1Hz sine wave on the output of the DAC.  

Comment out the code in the infinite while loop and replace with tight_loop_contents().  

Initialize DMA so that you can read out the data from the RAM chip and write it directly to the DAC with no CPU effort, resulting in the same 1Hz sine wave.  

The DMA chain looks like: 1kHz interrupt -> DMA read -> DMA write.  

Change the interrupt to 10kHz, 100kHz, and 1MHz, and verify that the DAC can keep up.  

Take a screenshot of the output, push the code into your repo in a folder called HW8, and submit the link to your repo and the screenshot to Canvas.  

## Old RAM chip hints

### Hint 1

In C, you cannot use bitshifting on a float, so how do you break it into four chars? One way is to double cast the memory with a Union. This means that for one memory address, the bits that are there can be interpreted two different ways:

```c
union FloatInt {
    float f;
    uint32_t i;
};
```

So that now if you:
```c
union FloatInt num;
num.f = 1.23;
```

You find the leftmost 8bits with:
```c
(num.i>>24)&0xFF
```

### Hint 2

In addition to initializing the SPI peripheral and pins, now you need to initialize the chip. Write a function to do that, like:

```c
void spi_ram_init();
```

Then write functions for writing and reading, using sequential mode. The input and output could be a float, or an array containing the bytes that make up the float, or an array of floats. There's lots of ways to break this assignment up, tackle it one byte at a time.