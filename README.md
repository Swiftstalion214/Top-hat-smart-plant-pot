# Top-hat-smart-plant-pot
A simple top hat shaped pot for plants. Uses a capacitive soil moisture sensor V2.0 and 3 LEDs with ESP32. Based on ESPHome, so it can connect to Home Assistant. Depending on the moisture level changes the LEDs to indicate how much of the water is in the soil
![smart-plant-put.jpg](images/smart-plant-pot.jpg)
# Hardware requirements
![hardware_list.png](images/hardware_list_new.png)
1. 220R Resistors X3
2. ESP32-WROOM-32 X1
3. Capacitive Soil Moisture Sensor V2.0 X1
4. Red LED X1
5. Green LED X1
6. Yellow LED X1
7. M2 4mm bolts X2
8. M2 nuts X2
9. Jumper wires X10 (Can use any other wires for DIY)
# Wiring
[Insert schematic here]
Do note, you will probably have to solder all 3 ground wires together, since there's not enough ground for all the wires and it's unlikely you can fit all 3 in 1 pin. So if you're using jumper wires, it's suggested to merge 4 wires. 3 grounds + 1 wire to solder to the GND pin on your esp32
# 3D Model
![3d_print_info.png](images/3d_model_info.png)
**DON'T FORGET TO ENABLE THE SUPPORTS**

Overall the print should consume around 207 grams of plastic and take 8 hours to print(heavily depends on the printer). The model contains a little enclosure where you have to insert your esp32 in, and pin headers pointing up, insert it into the main print. There should be little walls that enclosure will snap on, holding your microcontroller in place. You should solder your pin connecting wires first and push them through the holes in the enclosure, then snap it in place, otherwise it will be really hard to solder the wires without melting the plastic
# Code
The code is fairly easy to read, but note that in raw state it comes with voltage sensor. Use it to measure the dry and wet state of the soil, it'll be your minimum and maximum(or ideally, tweak it to your plant's needs). After you're done, you can set your voltage values and this piece of code and set hide_voltage_sensor to true if you wanna hide it:

![substitutions_code_part.png](images/substitutions_code_part.png)

Currently the pot behaves on these percetages:

Above 70% --> Green LED ON

Below 70% but above 30% --> Yellow LED ON

Below 30% but above 20% --> Red LED ON

Below 20% ---> Red LED ON + Blinking effect
# Dashboard
![dashboard.png](images/dashboard.png)
You can also install a custom dashboard for the device, just copy the contents of the dashboard.yaml into text editor of your panel in Home Assistant. It's a litte too small for the big monitor, so it's recommended to use it on something like a tablet or just a small screen. It provides a nice overview of the moisture while also giving controls of the LEDs. Also includes a "Restore logic" button, which sets the correct LED that represents the current moisture and turns off the rest. Useful if you were playing around with the lights and just want to quickly set it to the state the device is supposed to be in.
# Special thanks and credits
@PLAUK on Makerworld for the esp32 enclosure (https://makerworld.com/ru/models/186291-esp32-wroom-32-usb-c-box-with-lid#profileId-205082)

SmartHomeScene for the filter on the soil moisture sensor(https://smarthomescene.com/diy/diy-capacitive-soil-moisture-sensor-v1-2-with-esphome/)
