VOLTCRAFT Charge Manager CM2024 3000 mA

This is updates to https://github.com/KuleRucket/cm2024/wiki

# Added
* Charge battery to a percentage of the full capacity of the battery. See [Charge Percentage Capacity](#charge-percentage-capacity)
* LCD Brightness can be changed from the GUI.
* The SD Card can be released or unmounted from the GUI.
* Command line arguments. See [Command Line Arguments](#command-line-arguments)
* The CRC for "Write Command", see [CRC for Write Command](#crc-for-write-command)
* More fields parsed in the "DAT" message. Added validation of data to increase correctness of parsed data.

# Charge Percentage Capacity
A battery can be charged to a percentage of the full capacity of the battery. Useful for storage.

Add a battery and select program **`Cycle`**.

In the GUI, set **`Max charge %`** to the percentage wanted. When a valid percentage is entered then it turns green.
When a battery is added running program **`Cycle`** then the slot also turns green.

The discharge capacity is used when calculating the percentage capacity. The discharge capacity is normally slightly less than the charge capacity, which would be more accurate to use.

# Command Line Arguments
The command line arguments are: `./cm2024` `<file-name>` `<format>` `<slot>`

## The File Name Argument
 * **-usb**          : Show GUI.         Reads from the USB-connection, **`/dev/ttyUSB0`**
 * **-usb_dump**      : Show GUI.         Reads from the USB-connection, **`/dev/ttyUSB0`**. Write the input to the **`cm2024_dump.bin`** file. The file is overwritten if it exists.
 * otherwise **file-name** : Do NOT show GUI.  Reads from file `<file-name>`. The format argument must be specified, see below.

## The Format Argument
The format argument can be specified for any file name argument. Must be specified if the file name argument is neither `-usb` nor `-usb_dump`.

 * **default**   : The existing and default print format. The slot argument must NOT be specified.
 * **csv**       : Output CSV data for the given slot. The slot argument must be specified, see below.

## The Slot Argument
The slot argument can only be specified if the format argument is `csv`.
 * **1** .. **8**  : Output CSV data for this slot only
 * **A** .. **B**  : Output CSV data for this slot only

# Monitoring

## "DAT" Message
For existing data, see [DAT Message](https://github.com/KuleRucket/cm2024/wiki#dat-message)

Byte | Description
-- | --
05 | **Program Running**. Not-Running(0), Running(1). Or Charging/Discharging active/not active. At least related: When pressing "START PROGRAM" it will be Not-Running(0) for the first minute then afterwards it will be Running(1)
23 | **Voltage Index**. See [Voltage Index](#voltage-index)
24 | **Trickle State**. Not-Trickle(0), Trickle(1). Matches Program-state (offset 6) with value Trickle(8). See [Program State](https://github.com/KuleRucket/cm2024/wiki#program-select--state) and [Program State](#program-state) 
26 | **Slot Status**. See [Slot Status](#slot-status)
27 | **Number of "START PROGRAM"**. The number of "START PROGRAM" for the slot since power up. The number increments on every "START PROGRAM". Counting starts from 0.
32 | **Maximum Discharge Rate**. The Maximum Discharge Rate as specified at "START PROGRAM". See [Discharge Rate](https://github.com/KuleRucket/cm2024/wiki#discharge-current). Offset 31 is the "Actual Discharge Rate".
33 | **Step Index**. The "Charge" program has one step. The "Cycle" program has three steps. The step index is the index of the steps of the program. When the program is complete the step index is "max". That is when the "Cycle" program has finished the 3 steps then the step index is 3 (but 4 values: 0-3). Counting starts from 0.
#

## Program State
For existing data, see [Program State](https://github.com/KuleRucket/cm2024/wiki#program-select--state)
Value | Description
-- | --
08 | Trickle
#

## Voltage Index
Value | Description
-- | --
 9 | Error Slot
32 | Empty Slot
### Charge
When charging, the voltage index relates to the voltage as follows:
Value | Min (included) | Max (included)
-- | -- | --
 2 |  0.000V  | 1.375V
 3 |  1.376V  | 1.390V
 4 |  1.391V  | 1.405V
 5 |  1.406V  | 1.420V
 6 |  1.421V  | 1.510V
 7 | Finished | Finished
#

### Discharge
When discharging, the voltage index relates to the voltage as follows:
Value | Min (included) | Max (included)
-- | -- | --
 2 | Finished | Finished
 3 |  0.000V  | 1.250V
 4 |  1.251V  | 1.270V
 5 |  1.271V  | 1.285V
 6 |  1.286V  | 1.300V
 7 |  1.301V  | 1.510V
#

## Slot Status
Value | Description
-- | --
00 | Empty Slot.
01 | Program running.
02 | Determinating. Program just started within 5 seconds.
04 | Program finished
#

# CRC for Write Command
The CRC-16-MODBUS implementation is copied from [CRC-16-MODBUS implementation](https://github.com/lammertb/libcrc/blob/master/src/crc16.c)

Some online CRC-16-MODBUS calculators [link1](https://crccalc.com/) and [link2](https://www.lammertbies.nl/comm/info/crc-calculation)

The CRC for sending a command is as follows. For details see [UsbWorker::cm2024CrcModbus](https://github.com/johnrasmussendk/cm2024/blob/main/usbworker.cpp)
 * Calculate the CRC-16-MODBUS for the bytes from (and including) offset 0 to (and including) offset 10. A total of 11 bytes. All bytes are 0x00 except the first 2 bytes and the last byte is 0x01.
 * Get the high byte and also the low byte of the CRC-16-MODBUS.
 * Add the high byte to the CRC-16-MODBUS.
 * If the sum of the high byte and the low byte exceeds 0xFF then add 0x01 to the CRC-16-MODBUS.

The above is used for the following programs:
 * Cancel Slot, 0x02
 * LCD Brightness, 0x03
 * Release or unmount the SD Card, 0x04

This CRC has not been verified with the "Start" program.
