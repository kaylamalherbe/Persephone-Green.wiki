# Overview
The actuator node is a 32 by 32 LED matrix with a nrf52840-dk as the controller. The controller interfaces with the LED matrix using the HUB75 protocol. It receives game data from the base node over Bluetooth like when a try, half-time, full-time, or advantage gesture is recorded. Using this information, it displays the current score and gesture event.

# Flashing 

To flash the NRF52840dk on zephyr, simply connect, bind and attach the board 
through the USB cable.  

You can build the program by calling:  
``west build -b nrf52840dk/nrf52840 $FILEPATH$/led_display -p``  
And you can flash the program by calling:  
``west flash``  