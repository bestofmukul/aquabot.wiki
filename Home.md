Welcome to the aquabot wiki!

# Motivation
I'm a software engineer and a complete noob when it comes to electronics. During beer bash, I hear my colleagues talk about 
controlling motorboat navigation, their home lights, cooking food, etc. with electronics controlled by their weekend projects. 
Every now and then I see Bay area children playing with their self-made robots. If such an easy platform exists that 
children, with almost no programming experience, are building their own bots, why can't I?

Alas, thats not enough motivation for me. I needed a real use case. Soon I realize that my neighbor and I, both are 
going for long vacation at the same time. Who will water our plants? This was the right trigger. Lets create a watering 
bot or as I call it an AquaBot!


# Preparing Raspberry pi
I ordered Raspberry pi 3 and a starter kit from Amazon. Raspberry pi does not come with OS, you need to prepare a 
memory card. Being a noob, I started with NOOBS - an easy installer for Raspbian. It didn't turn out to be that easy. 
After inserting NOOBs loaded card into pi, the lights started flashing taking my hopes high. But even after 2-3 minutes 
I cannot ssh into it. I did not have monitor and keyboard handy, just my laptop. When I connect the pi with TV via hdmi cable, 
it became clear that  NOOBS is stuck at user prompt. It was asking to select OS from a wide list. Hmm... I dont care 
about that. I want to see it running. Show me the Raspbian desktop!

Figured out that I need an headless installation. Reformatted the SD card using Etcher with Raspbian stretch image, 
inserted to pi, but still no ssh access. Seems like its a security vulnerability and newer OS don't enabled it by default. 
So you need to drop a file name "ssh" in root filesystem. I added this file in my card and this time it works.

ssh access: 
```
ssh pi@pi.local
pi@pi.local's password:
```
Use password: "raspberry". You can change it later by

```
sudo raspi-config
```
When I was at configuration screen, I also expanded filesystem, changed timezone, etc.

Screen sharing: I want to see pretty Raspbian desktop and for that I need a vnc server and vnc client. 

VNC Client: Mac already comes with vnc application named: "screen sharing". Run it from your Spotlight and it asks you 
remote address. Use: <pi-ipAddress>:5901

VNC Server on pi: Use [this guide](https://www.raspberrypi.org/documentation/remote-access/vnc/)

# Phase 1: Bring light to my LED
Since now we are comfortable with our pi setup, we can start building things incrementally. First basic(and most 
rewarding) step is to light up an led using raspberry pi.

Hardware:

1. Breadboard
2. Male to Female wires
3. 330 ohm resistor
4. LED

I used GPIO pin 11 as power source as well as control signal. There are many tutorials on internet for this step. 
I followed [this one](https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins).

Dont worry about connecting LED the wrong way(anode-cathode mismatch). It wont break your breadboard or pi. If 
connection is wrong, LED wont light up.

[Breadboard diagram](https://github.com/bestofmukul/aquabot/blob/master/images/led_bb.png)

[Code reference](https://github.com/bestofmukul/aquabot/blob/master/examples/led.go)

Use the build script and scp the resulting binary to your pi to run it.

# Phase 2: Power Control
Since our end goal requires us to control components having power consumption > led, we cannot rely on raspberry pi as 
our only power source. Per my limited research, people use some electronic controllers/driver chipsets to manage 
current flow in circuit. For this to work, you need to know correct chipset matching external component. 
Not a generic solution, what I was looking for.

As an alternative, I used an electro-mechanical relay. A relay has 3 inputs:

1. VCC(5V input power from pi)
2. Ground(ground from pi)
3. Signal(GPIO pin 11 from pi)

On the output side, it can work as Normally Open(NO) and Normally Closed(NC). Read about relays [here](http://www.explainthatstuff.com/howrelayswork.html).

Hardware(in addition to Phase 1):
1. 5V Power adapter
2. Relay ([link](https://www.amazon.com/gp/product/B00E0NTPP4))
3. Male to male wires

We would be using relays in NO mode. Connect the relay and power source per following circuit.

[Breadboard diagram](https://github.com/bestofmukul/aquabot/blob/master/images/relay_bb.png)

[Code reference](https://github.com/bestofmukul/aquabot/blob/master/examples/relay.go)

# Phase 3: It works!
All this incremental work brought up confidence in me that I can control electrical component programmatically without 
damaging pi.

Hardware(in addition to Phase 2):
1. DC Motor([link](https://www.amazon.com/gp/product/B01M6A3YEP))
2. Misting sprinkler system([link](https://www.amazon.com/gp/product/B073LKZDY1))

Use the phase 2 breadboard setup and connect motor's black wire to breadboard's ground and red wire to hole in same 
column as resistor. See circuit below.

[Breadboard diagram](https://github.com/bestofmukul/aquabot/blob/master/images/motor_bb.png)

[Code reference](https://github.com/bestofmukul/aquabot/blob/master/cmd/aquabot.go)