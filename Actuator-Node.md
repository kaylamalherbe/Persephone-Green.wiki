# Overview
The actuator node is a 32 by 32 LED matrix with a nrf52840-dk as the controller. The controller interfaces with the LED matrix using the HUB75 protocol. It receives game data from the base node over Bluetooth like when a try, half-time, full-time, or advantage gesture is recorded. Using this information, it displays the current score and gesture event.

# Flashing
You can build to the nrf using the command:\
west build -b nrf52840dk/nrf52840 $FILEPATH$/led_display --pristine\
And then flash using:\
west flash