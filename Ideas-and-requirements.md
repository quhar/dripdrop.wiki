# Why

I have a garage which needs some automation. There is "dump" Orbit irrigation controller, which allows me to setup a few schedules based on time etc. It's not bad. It's main problem is the location. It's in the garage. When it rains and I want to skip one irrigation cycle I need to go to the garage and press some buttons, like a caveman! It's unacceptable.

Additionally I have garage door (shocking!), which uses Chamberlain garage door opener, which old enough to not have WiFi included, but new enough to have "yellow antenna wire" - meaning simple relay is not enough to control it. I do have it integrated into my car, so I don't need to cary the remote, but what's a smart home without garage door automation? 

I do put my car into the garage. I know that I can use ultrasonic distance sensor to figure out if the car is there. Why? I have no idea yet, but I can! Technically I can park two cars there, so it means that two sensors are required.

In my garage I have old gas powered water heater. It's "dump" and I don't need it to be smart, however I like graphs and it would be awesome to know how often and for how long my water heater is running. I don't want to mess with it's electronics so I have an idea to attach termistor to the exhaust pipe. I can then monitor the temperature and determine if WH is running or not. Will it work? No idea, but worth to try.

Of course I could just buy MyQ for the garage door opener (or OpenGarage or any other) and one of many available smart irrigation controllers, but how else am I going to use countless hours on DYI route?

# Loose design

The whole node is going to be based on ESP32 (Nodemcu-32S) running ESPHome.

## Irrigation

Use 8-channel relay module, controlled by GPIO extender MCP23008 controlled by I2c. Simple. 

## Garage door opener

This one is a bit more tricky. As I mentioned simple relay won't work with this garage opener. Which is almost true. I do have additional remote which is just laying there unused. I could hack it and use MOSFET to simulate button press and reed switch to make sure that garage doors are closed. When I want to open a garage ESP32 will for 250ms put a high signal on one of GPIO ports, which will be connected to MOSFET's gate. MOSFET will allow current to flow to ground from button simulating the press. There will be another MOSFET to control power to the remote.

## Car presence sensor

Ultrasonic distance sensor mounted on the garage ceiling. If object is closer than X car is there, if not, car is absent.

### WH sensor

Termistor, connected with a resistor to from voltage divider, will be connected to ADC port. Once temperature raises or reaches specified treshold, it means WH is on. Once it drops, WH is off.

