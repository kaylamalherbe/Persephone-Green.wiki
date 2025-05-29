# Overview
The mobile node is composed of a B-L4S5I-IOT01A Discovery Kit and a portable charger to provide power. It monitors accelerometer and gyroscope data from on-board sensors, then sends this data to the base node through a fast bluetooth connection.

# Flashing
To flash to the disco board, use the following commands:\
Build:\
west build -b disco_l475_iot1 ~/csse4011/repo/mycode/project/lsm6dsl --pristine\
Flash:\
west flash --runner jlink
