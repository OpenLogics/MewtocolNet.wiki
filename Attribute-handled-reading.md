## What is attribute handled reading?

In order to automatically poll all the registers you need to read back from the PLC 
and simultaniously handle the communication flow with the PLC you have the following options:

- Manually registering all registers and reading them back
- **Deriving from a class that handles all the boilerplate for you**

This page shows how to handle the second option

## Setting up your registers

Create a new class that derives from `RegisterCollectionBase` and create your register types in there.

Your type definitions get automatically converted into the correct PLC values. Every register you want to poll needs an 
`[Register()]` attribute in which you can define detailes on what address the register is located in the PLC and as which type it should be read back.

Your options for the attributes are:

### DT and DDT
If just the address is defined the type of the property needs to be one of the following numerical ones

|C# Type|PLC Type|Size|Address Prefix|
|-------|--------|----|--------------|
|short|INT|16bit|DT|
|ushort|UINT|16bit|DT|
|int|DINT|32bit|DDT|
|uint|UDINT|32bit|DDT|
|float|REAL|32bit|DDT|
|TimeSpan|TIME|32bit|DDT|

```C#
//the memory adress of a normal DT or DDT area register
[Register(7000)]
```
### R, X and Y
Registers types include inputs outputs and internal relays,
if no special type is defined and the property type is `bool` its always a **R** type register
```C#
//the memory adress of a R, X, or Y type register (relays and internal relays)
[Register(100, RegisterType.R)]
//example for input X0
[Register(0, RegisterType.X)]
//example for output Y9
[Register(9, RegisterType.Y)]
```
### Special combinations
Special combinations include inputs and outputs for example **XD** or **YA**
```C#
//the input contact XD of the PLC
[Register(RegisterType.X, SpecialAddress.D)]
```
### Strings
Strings need an DT adress and a predifined length
```C#
//corresponds to a DT1101 - DT1104 string register in the PLC with (STRING[4])
[Register(1101, 4)]
```

### Example class

```C#
using System;
using System.Collections;
using MewtocolNet;
using MewtocolNet.RegisterAttributes;

public class YourRegisterClass : RegisterCollectionBase {

    //corresponds to a R100 boolean register in the PLC
    [Register(100, RegisterType.R)]
    public bool TestBool1 { get; private set; }

    //corresponds to a XD input of the PLC
    [Register(RegisterType.X, SpecialAddress.D)]
    public bool TestBoolInputXD { get; private set; } 

    //corresponds to a DT1101 - DT1104 string register in the PLC with (STRING[4])
    [Register(1101, 4)]
    public string TestString1 { get; private set; }

    //corresponds to a DT7000 16 bit int register in the PLC
    [Register(7000)]
    public short TestInt16 { get; private set; }

    //corresponds to a DTD7001 - DTD7002 32 bit int register in the PLC
    [Register(7001)]
    public int TestInt32 { get; private set; }

    //corresponds to a DTD7001 - DTD7002 32 bit float register in the PLC (REAL)
    [Register(7003)]
    public float TestFloat32 { get; private set; }

    //corresponds to a DT7005 - DT7009 string register in the PLC with (STRING[5])
    [Register(7005, 5)]
    public string TestString2 { get; private set; }

    //corresponds to a DT7010 as a 16bit word/int and parses the word as single bits
    [Register(7010)]
    public BitArray TestBitRegister { get; private set; }

    //corresponds to a DT1204 as a 16bit word/int takes the bit at index 9 and writes it back as a boolean
    [Register(1204, 9, BitCount.B16)]
    public bool BitValue { get; private set; }

    //corresponds to a DT7012 - DT7013 as a 32bit time value that gets parsed as a timespan (TIME)
    //the smallest value to communicate to the PLC is 10ms
    [Register(7012)]
    public TimeSpan TestTime { get; private set; }  


}
```

