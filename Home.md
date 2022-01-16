The Application has been loaded to MCU by Bootloader and successfully started with no problems of interrupts/peripherals.
The toggling between App/Boot has realised through NVIC_SystemReset function.
Main essention is a 8 bytes _no_init_ section BOOT_CMD of RAM memory. 

After the MCU started, at first, the Bootloader will started.
Before peripherials will have been initialized, Bootloader checking BOOT_CMD. If a BOOT_CMD have a "A55AA55A" signature, the Bootloader starting its own code for waiting/downloating and starting the Application update.
 
If If a BOOT_CMD have no a "A55AA55A" signature, the Bootloader checking is there a value by APPLICATION_ADDRESS 0x08008000+4, it's an address of main-function of Application (it can't be 0xFFFFFFFF, the 0xFFFFFFFF matched with erased FLASH). If the address is 0xFFFFFFFF,  code of Bootloader will go on to execute, otherwise the Application will be started.

To toggle from App to Boot, need to send a command "01.B0", the App will set up the _no_init_ section BOOT_CMD writing to it a signature "A55AA55A" and call NVIC_SystemReset.
After the Applicotion have been started, the BOOT_CMD section setting up to Zero.
