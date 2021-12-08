![](https://github.com/FPGAwars/iceWires/raw/main/wiki/Logo/iceWires-collection-github.png)

# Contents

* [Introduction](#introduction)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Downloads](#quick-download)  
* [Using the collection](#using-the-collection)  
  * [Split: Extracting bits from a bus](#split-extracting-bits-from-a-bus)  
    * [Example 1: Using the Bus-2 Split-all block](#example-1-using-the-bus-2-split-all-block)  
    * [Example 2: Using the Split 1-4 block](#example-2-using-the-split-1-4-block)  
    * [Implementation](#implementation)
  * [Join: Grouping bits into a bus](#join-grouping-bits-into-a-bus)  
    * [Example 3: Using the bus 2 Join-all block](#example-3-using-the-bus-2-join-all-block)  
    * [Example 4: Using the Join-1-4 block](#example-4-using-the-join-1-4-block)  
  * [Wire/Bus: Auxiliary wires](#wirebus-auxiliary-wires)  
    * [Example 5: Connecting two buttons to two leds](#example-5-connecting-two-buttons-to-two-leds)  
    * [Implementation](https://github.com/FPGAwars/iceWires/wiki#implementation-2)  
  * [Copy: Copying a wire N times](#copy-copying-a-wire-n-times)  
    * [Example 6: Turning on 8 LEDs with one button](#example-6-turning-on-8-leds-with-one-button)  
    * [Implementation](#implementation-3)  
  * [Sign: Getting the sign bit](https://github.com/FPGAwars/iceWires/wiki#sign-getting-the-sign-bit)  
    * [Example 7: Showing the sign bit on a LED](#example-7-showing-the-sign-bit-on-a-led)  
    * [Implementation](#implementation-4)  
  * [UINT: Extend unsigned int numbers](#uint-extend-unsigned-int-numbers)  
    * [Example 8: Showing the two buttons on 8 LEDs](#example-8-showing-the-two-buttons-on-8-leds)  
    * [Implementation](#implementation-5)  
  * [Reversal: Reversing the bits of a Bus](#reversal-reversing-the-bits-of-a-bus)  
    * [Example 9: Mirroring the bits of a number](#example-9-mirroring-the-bits-of-a-number)  
    * [Implementation](#implementation-6)  
  * [Shift blocks](#shift-blocks)  
    * [Example 10: Shifting a 4 bits number to the right](#example-10-shifting-a-4-bits-number-to-the-right)  
    * [Implementation](#implementation-7)  
* [Translations](#translations)  
* [Organization of the collection](#organization-of-the-collection)  
* [Creating new blocks](#creating-new-blocks)  
 
   

# Introduction

In this collection you will find **blocks** for working with **wires** and **buses** of different sizes. Use it in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/). All the blocks in this collection are **passive**: There are no active components (gates, flip-flips, etc), but just **simple operations with wires** (joining, spliting, rearranging...)

These are examples of some blocks of this collection:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/intro-01.svg)

# Installation in Icestudio  

Find **information about collections** and **how to install** them on this link: [Installing the iceK collection in Icestudio](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio). It was written for the iceK collection as an example. Use the repo of the icewires collection instead

### Quick Download:
* Download the **ZIP file** from the [latest release](https://github.com/FPGAwars/iceWires/releases)
* ...or get the ZIP file with the **latest changes** from the main branch: [iceWires-main.zip](https://github.com/FPGAwars/iceWires/archive/refs/heads/main.zip)


# Using the collection

There are blocks for **extracting bits** from the Buses, **adding wires** to the Buses, **reversing the wires** in a bus, getting the **sign bit**, **shifting** right or left... All the operations are **passive**: they are implemented using **only wires**

## Split: Extracting bits from a Bus

The **Split blocks** allow us to have access to the bits from an **input Bus** of N bits. It is easier to explain it by means of examples. In this picture the **Split-1-3 block** is shown:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-01.png)

The 4-bits input bus is **divided into two sub-buses** of sizes **1** and **3 bits**. The **1-bit bus** contains the **most significant** bit of the input Bus, and the **3-bits bus** the **less significant** bits

This is another example: the **Split-5-2** block. **The 7-bits input bus** is split into **two** sub-buses of **5** and **2 bits** respectivelly

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-02.png)

Other Split blocks have more than two outputs. For example, the **Split 3-8-8 block** has a **19-bits** input bus that is split into **three** sub-buses of **3**, **8** and **8** bits:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-03.png)

The Split blocks with the sufix **-all** mean that all the wires in the bus are accesible in their outputs. This is the **5-bits split-all block**: There are 5 output wires

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-04.png)


### Example 1: Using the Bus-2-Split-all Block

This example is available on the **File/Examples/03-Split/Alhmabra-II** folder. The **two buttons** of the Alhambra-II board are shown on the **LEDs 7** and **0** respectivelly. This functionality can be implemented in different ways. In this examples a **2-bits Bus Split-all** block is used

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-05.png)

The two buttons are read in a 2-bits Bus that is split into its two independent bits. The Most significant bit is shown on LED7 and the Less Significan Bit on the LED0

### Example 2: Using the Split 1-4 block

In this example the **Split-1-4** block is used for spliting a **5-bits constant** into two sub-buses of sizes **1** and **4** bits. The MSB bit is shown on **LED7** and the other 4 Less significant bits are shown on the **LEDs 0**,**1**,**2** and **3**

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-06.png)

### Implementation

As the Split blocks are foundamental, they all are implemented in **Verilog** (and not from other blocks), using `assign` statements

For **example**,  the **Split-1-4** block is implemented with the following **verilog code**, were `i` is the input bus and `o0` and `o1` the output buses:

```verilog
assign o1 = i[4];
assign o0 = i[3:0];
```

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Split-07.png)

## Join: Grouping bits into a Bus

The **Join blocks** allow us to **group together input buses** to form a bigger **output Bus**. They are the opposite to the Split blocks. In this picture the **Join-1-3 block** is shown:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-01.png)

Another example: The **Join-5-2** Block. Two input buses of sizes **5** and **2 bits** respectivelly are joined into a **7-bits output bus**

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-02.png)

This is the **Join-3-8-8** Block, the oposite of the Split-3-8-8. The **three input buses** of sizes **3**, **8** and **8** bits are joined to form a **19-bits output bus**

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-03.png)

The sufix **-all** is used for **joining all the input wires** into a Bus. For example, the **bus 5 join-all** block has 5 wires as inputs and a 5-bits output bus

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-04.png)

### Example 3: Using the Bus-2-Join-all Block

This example is available on the **File/Examples/04-Join/Alhmabra-II** folder. The **two buttons** of the Alhambra-II board are inserted into a 2-bits bus and then shown on the **LEDs 7** and **0**. This functionality can be implemented in different ways. In this examples a **2-bits Bus Join-all** block is used

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-05.png)  

### Example 4: Using the Join-1-4 block

In this example the **Join-1-4** block is used for joining together a 4-bits constant and the SW1 button into a 5-bits bus. This 5-bits output bus is displayed on 5 LEDs

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-06.png)  

### Implementation

As the Join blocks are foundamental, they all are implemented in **Verilog** (and not from other blocks), using `assign` statements

For **example**,  the **Join-1-4** block is implemented with the following **verilog code**, were `i0` and `i1` are the input sub-bus and `o` is the output bus:

```verilog
assign o = {i1, i0};
```

You can **double click** on the block for displaying its implementation:


![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Join-07.png)

## Wire/Bus: Auxiliary wires 

**Auxiliary wires** are Blocks that act like a **wire** or a **Bus**. You can find them on the **Wires menu**. In this picture you can see the **wire block** along with the **Bus-3 block**

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-01.png)

These two circuits just turn on a LED. In the first one the connection between the 1 constant bit and the LED is direct. In the second the wire block is used. But both circuito are equivalent. **They do exactly the same**, and **consume exactly the same resources** on the FPGA

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-02.png)

So, if these circuits are equivalent, **why using the wire/bus blocks?**. For two main reasons:

* **Wiring simplification and fragmentation**: Sometimes the wiring of our design could be complex and difficult for other to understand or modify. By means of the wire/bus blocks this wiring can be simplified and/or fragmented so that long wires are divided in different parts (and these parts can be deleted without having to draw again the whole wire). In this picture you can see an example in wich the constante 1 is connected to the LED, but the wire has been divided into three segments. These segments can be rewired and moved indepently, without affecting the others

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-03.png)

* **Direct conection of an input label with an output label**. The labels are used for connecting the blocks of our circuits without visible wires, making our design more clean. **The labels can be connected only to blocks**, but not between them. Sometimes we could need to connect an **input label** directly to an **output label**. It can be achieve by means of the wire/bus blocks. These two circuits are equivalent. A button is conected to a LED. In the first circuit, que connection is made using only the **label xx**. In the second, the label xx is connected to the label yy (for creating a kind of virtual wire) and then to the LED

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-04.png)

### Example 5: Connecting two buttons to two LEDs

In this **example** two buttons are connected to two LEDs by means of the Bus-2 block. Of course, this block is not necessary: the buttons can be connected directly to the LEDs. But this is just an example of use

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-05.png)

### Implementation

The wire and buses blocks are implemented in verilog using the `assign` statement:

```verilog
assign o = i;
```

where `o` is the output wire/bus and `i` the input wire/bus

For **example**, in this picture the implementation of the **Bus-2** block is shown:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Wire-aux-06.png)


## Copy: Copying a wire N times

When a wire is conected to other, the bit on the first wire is also transmited on the second wire. For example, if we want to show the **state of one button** on **4 LEDs**, all we need to do is to connect **4 wires** from the button to each LED. **The four wires carry the same bit**

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Copy-01.png)

Instead of placing 4 independent wires, we can use the **Copy-4** block:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Copy-02.png)

Using this block, the previous circuit become this new one:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Copy-03.png)

### Example 6: Turning on 8 LEDs with one button

In this example a **Copy-8** block is used for turning on the 8 LEDs when pressing the SW1 button

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Copy-04.png)

### Implementation

The implementation is done by connecting the inputs with a **Join** block. For example, this is how the **Copy-8** is implemented:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Copy-05.png)

## Sign: Getting the sign bit

The Most Signicant Bit of a **signed number** carries the **sign bit**: 0 means positivo, 1 means negative. This bit can be extracted easily by means of the **Sign block**. In this picture a **Sign-int8 block** is shown

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Sign-01.png)

The **input** is an 8 bits signed number. The output is the **signed bit** (the Most significant Bit). You can find more Sign blocks for diferent sizes of signed number: 2, 3, 4 bits.... on the **Sign** menu 

### Example 7: Showing the sign bit on a LED

In this example, the sign of an 8-bit number in displayed on the LED7

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Sign-02.png)

### Implementation

The Sign block is implemented with a Split block which extracts the most significant bit and ignore the rest of the bits:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Sign-03.png)

## UINT: Extend unsigned int numbers

A given unsigned number of N bits is extended to a bigger size of N+K bits (K 0-bits are added as Most significant bits). For example, if the 2-bits number 11 is extended to 8 bits this is the result: the number 00000011. 6 zero-bits have been added to the left 

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Uint-01.png)

In this example the input is a 2-bits number and the output the 8-bits extended number

### Example 8: Showing the two buttons on 8 LEDs

The two buttons are grouped into a 2-bit number. This number is **extended** to 8 bits and shown on the LEDs

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Uint-02.png)

### Implementation

This block is implemented using a Join block, for adding the necesary 0s as the Most significant bits

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Uint-03.png)

## Reversal: Reversing the bits of a bus

The bits of the input number are mirrored. For example, the 4-bit number `abcd` is outputed as the `dcba` number

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Reversal-01.png)

### Example 9: Mirroring the bits of a number

In this example the bits of the number `1100` are reversal and shown on the LEDs. The number shown is `0011` 

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Reversal-02.png)

### Implementation

This is the implementation of the 4-bits reversal block:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Reversal-03.png)

## Shift blocks

These are blocks for **shifting the bits** to the **right** or to the **left**. The two **basic blocks** just shift 1 bit. In this picture you can see the **shift-left** (SL1) and **shift-right** (SR1) blocks for 4-bits numbers:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Shift-01.png)

Let's use this 4-bits number as an example: `1010` (Whish is 10 in decimal). When it is **shifted 1 bit to the left** and a 0 inserted as its Less significant bit (LSB), the 4-bits result is `0100`. The previous MSB was 1

If the same number is **shifted 1 bit to the right** and a 0 inserted as it Most significant bit (MSB), the 4-bits result is `0101`. The previous LSB was 0

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Shift-02.png)

### Example 10: Shifting a 4-bits number to the right

In this example the 4-bit number `1100` is shifted 1 bit to the right (an a 0 inserted as the MSB). The result is displayed on the LEDs 0-3

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Shift-03.png)

### Implementation

The implementation of the **shift** blocks is done using **Split** and **Join** blocks. This is the implementation for the **4-bits shift-right 1** block:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Shift-04.png)

And this is the implementation for the **4-bits shift-left 1** block:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/Shift-05.png)

# Translations

The collection can be translated to any language. Any translation is very welcome!! 😀️ If you want to **translate** it to your **native languaje** please **follow these instructions**: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language). This instructions are for the **iceK** collection, but the translation procedure is the same for any other collection

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/translations-01.png)

# Organization of the collection

The **Organization of this collections** is exactly the same than all the other collections. It consist of the following **folders**:

* `blocks`: This is were the **icestudio blocks** are located, with all the elements of the collection, organized by subfolders
* `examples`: Circuit examples ready to use in Icestudio. Inside this examples there are some **special elements**:
  * `xx-Index.ice`:  Collection **indexes**. Here you will see some of the more important blocks that the collection contains
  * `TESTs`: This is used by the **collection developer** for testing the different blocks. Everytime a block is added, it should be tested somehow. That tests are in that folder. This is not likely for the standar user, so you can skip it
* `icons`: Here you will find the **SVG files** for the **icons** used in the collection blocks. You can edit them or create new icons from them  
  * `block+icon`: Some of the **blocks in SVG**, for using them in your **documentations**. These are some examples:
* `locale`: Folder with the English texts and their translation into other languages
* `wiki`: Images used in this wiki


There are 3 **Index files**:

* **00-Index.ice**:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/organization-01.png)

* **01-Index.ice**:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/organization-02.png)

* **02-Index.ice**:

![](https://github.com/FPGAwars/iceWires/raw/main/wiki/images/organization-03.png)

# Creating new blocks

You can easily create **new constants** from the current blocks. Just follow these steps:

1. **Place a constant** similar to the one you would like to create. Image you want to add the 5-bits constant 31: Select for example the 5-bits 0 constant from Bus/Bus-05/value-0 and place it on a circuit

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-01.png)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-02.png)  

2. Select the block and click on **Edit/Copy** (or press Ctrl-C)

3. Click on **Edit/Clone**. It will create an **indepent** copy of the block

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-03.png)  
![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-04.png)  

4. Doble click on the new block for going **inside** it

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-05.png)

5. Click on the **top-right lock** for editing the block

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-06.png)  

6. **Write the new value* for the constant. In this example we will use the value 31

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-07.png)  

7. **Change** the block **description**, **version**, **name** and **icon**. Click on **Edit/Project information** and change the data. For updating the icon you should first have the icon in SVG and then open it from the Project information window

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-08.png)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-09.png)  

8. Finished. Click on OK and then on the lock. Your new block is ready!

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-10.png)

9. The NEW BLOCK IS NOT in the collection YET!

**NOTE** that this new block has not been saved into the iceK collection. It is available for you to use in your circuits, or copy and paste to other circutis. If you want to save it into some folder, or into another collection, **enter into the block** again and click on **File/Save as**. Select the folder were you want to save it and click on OK. If it was saved in the **block folder** of another collection, it will be available the next time you run icestudio and open that collection. Or you can click on **Tools/Collection/Reload** and it will be available in that collection

# Contributing to the collection

Contributions are welcome! 😀️

You can contribute in different manners:

* **Adding new constants**. Maybe you would like to add the constants you need for your circuits and **share them** with the **community**
* **Translating** the collection to your language
* **Migrating** the examples to more boards

These are the **steps to follow** for contributing:

1. Fork the icek repo into your github account
2. Clone it to your computer
3. Install the collection as an external collection, so that you can access it from icestudio (See: [Other uses: External collection](#other-uses-external-collections))
4. Create your own constant (See [Creating new constants](#creating-new-constants))  
5. Save it click on **Tools/Collection/Reload** for using it and testing it
6. Commit and push to your repo
7. Emit a pull request

## Important!

* **The main language is English**: Create all your blocks and examples in English (the English text should be inside de .ice files). Then translate it to your local language (if you like), following the instructions mentioned here: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language)  

* The iceK collection is ONLY FOR CONSTANTs. If you want to contribute with other type of blocks, do it in its corresponding collection (iceGate, iceMux, iceRegs....)


-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
