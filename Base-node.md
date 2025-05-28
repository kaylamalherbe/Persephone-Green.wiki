# Overview  

The NRF52840DK/NRF52840 board has been used for the base node. It reads Bluetooth packets from the mobile node and sends it to UART for 
processing. It also receives classification data from UART and broadcasts Bluetooth packets to the actuator node.  

## Bluetooth transmission  

Throughout the task, it was found that connection-less Bluetooth advertising faced limitations with data transfer, especially in areas with significant amounts of Bluetooth traffic. To resolve this issue, the group opted to use connection-oriented Bluetooth LE transfer. This significantly improved the transmission speed between the mobile and base node (\~1 read per 100ms compared to 2~3 reads per second).  

## Flashing the NRF52840DK  

To flash the NRF52840dk on zephyr, simply connect, bind and attach the board 
through the USB cable.  

You can build the program by calling:  
``west build -b nrf52840dk/nrf52840 $FILEPATH$/base_node -p``  
And you can flash the program by calling:  
``west flash``  

When the mobile node connects to the base on Bluetooth, you should see LED1 on the board light up.  

``screen /dev/ttyACM0 115200`` - to connect to terminal input  