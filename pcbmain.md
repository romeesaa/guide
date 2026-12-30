# what is a pcb? 
pcb is a printed circuit board — it's a compact way to put all our parts together and make things a bit easier for us. we can solider all the parts together on a singular board 
instead of having to deal with messy wiring, pcb’s also take less space and are light weight so yeah, let's start with making our pcb board.

# schematic
To start off, we will create our schematic which is the blueprint of the pcb, it tells us what parts we need, 
what the connections are going to look like so instead of jumping right in by placing the parts we can make a schematic to make sure everything is electrically correcto!!.

# power 
let's start with power because our robot needs it to work.

a barrel jack is basically a power input port that allows our robot to connect to external power supply

a mofset is a high-speed switch that can turn off and on quickly and gives us protection against reverse polarity (which is just when you connect the components to the wrong battery terminals this helps us save our stuff from literally frying)

a latching DPDT is a switch that stays in the state you toggle it in. if you turn it on it stays on and if you turn it off it stays off and thats pretty much it.

 drok buck module converts high input dc voltage  efficiently to a regulated DC output voltage

we need to do all this to avoid frying our parts which need a regulated and fixed voltage. 

# motor driver
Motor drives is a translator between the pico and our motors. our Pico gives instructions to the driver and they pass it on to the motors. 
(we need these because motors need high voltage where as pico needs low voltage therefore a direct connection isnt feasible) our motor drivers take the low voltage instructions from the pico and convert it to high voltage for the motors.

we use labels to keep our schematic neat and easy to read  and to connect parts across different pages or spots
# imu
ok now the imu which is nothing more than a sensor that measures how the robot is moving and booming and having fun!

it comprises of many different sensors which can measure change in acceleration and angular velocity (how the object is rotating against a fixed point).

it makes use of I2C which is way of communication — which uses two wires to transmit data.

SDA writes and reads the data and the SCL makes sure everything is synchronized. 

# Raspberry Pi
now the Raspberry Pi, arguably the thing keeping everything intact. it communicates with the imu and motor drives and is the thing we can write our firmware on to make our robot move!! 

ok so what are GPIO pins? they are general purpose pins that can be programmed to become either input or output pins. 

now just connect everything as shown in the image and your done with the schematic. 
good job! I am proud of you.
