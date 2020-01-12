## ESP8266

There are many flavors of the ESP8266; however, this wiki is focused on the ESP-01S series equipped with ESP8266EX SoC.

* https://www.sparkfun.com/products/13678

### Background
In order to use the ESP8266 interface and driver code that is available with the mbed OS, the ESP8266's firmware must be compatible. The driver supports versions 1.3.0 to 1.7.0. Additional details are available at: 

https://github.com/ARMmbed/mbed-os/tree/master/components/wifi/esp8266-driver

### ESP-01S Flashing Details:

Due to the number of different ESP8266 modules available, successfully updating the ESP8266's firmware can be tricky. The main reason is that different serial flash ICs are used for storing the ESP8266's firmware.

Follow this procedure carefully.

Procedure:
1. Obtain a TTL (3.3V) to USB serial converter.
2. Connect the ESP8266 as follows to enter UART bootmode:

   | ESP8266 PIN |                                        |
   | ----------- | -------------------------------------- |
   | 3V3         | 3.3V  Power                            |
   | EN          | 3.3V  Power                            |
   | GND         | Ground                                 |
   | TX          | Serial Converter RX                    |
   | RX          | Serial Converter TX                    |
   | RST         | Pulled up to 3.3V through 10k resistor*|
   | IO1         | 3.3V  Power                            |
   | IO2         | No connection (internally pulled up)   |

   *It's helpful to add a push button on the RST line to easily pull the line low for resetting the ESP8266.

3. Open a serial terminal and set the baud rate to 115200. Reset the ESP8266 by pulling RST low.
4. Send the AT command with both newline and carriage return characters.
5. Verify the OK response is received. If not, review\repeat steps 2-4 until it is.
6. Ensure a Python interpreter is installed on your machine before proceeding.
7. Install the esptool using the following command: `pip install esptool`
   Note: this guide is written for a Windows' shell, but everything should work fine on Linux.
8. Update the ESP8266 connections by pulling **IO1 to GND** through a 10k resistor.
9. Open a terminal
10. Pull RST low for 1 second and then run: `python -m esptool --port YOUR_PORT_HERE --baud 115200 flash_id`
11. Identify the serial flash IC on your particular ESP8266 using the returned response and by viewing the markings on the actual IC. The ESP8266's I received from the link above have the PN25F08B from XTX, so the procedure will be focused toward that part.
12. Download the ESP8266 AT Bin V1.5.1 firmware package from: https://www.espressif.com/en/support/download/at?keys=
13. Extract the contents, open a terminal, and navigate to the `bin` sub-directory.
14. Review the README in the `bin\at` subdirectory and construct the following command according to your flash size: `python -m esptool --port YOUR_PORT_HERE --baud 115200 write_flash --flash_size 1MB --flash_mode dout 0x00000 boot_v1.7.bin 0x1000 at/512+512/user1.1024.new.2.bin 0xFC000 esp_init_data_default.bin 0xFE000 blank.bin`
15. Pull RST low for 1 second and then run the command. 
16. Verify the download finishes successfully
17. Update the ESP8266 connections by pulling **IO1 to 3.3V**.
18. Open a serial terminal and set the baud rate to 115200. Reset the ESP8266 by pulling RST low.
19. Send the AT command with both newline and carriage return characters.
20. Verify the OK response is received.
20. Verify the software version by sending AT+GMR

### General ESP8266 Flashing Tips:
1. The AT firmware size is defined by either 512KB+512KB or 1024KB+1024KB with each requiring 1MB and 2MB of space, respectively.
2. Always use the newest AT firmware. Serial flashes with 1MB cannot update to AT firmware v1.7 and later since these builds will only fit in 2MB+ parts. 
3. The `--flash_mode option` is very important. Make sure you choose the appropriate option for your serial flash part.