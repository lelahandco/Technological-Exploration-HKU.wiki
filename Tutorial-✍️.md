# E-textile Pompom + TeensyDuino & Max tutorial!

## Steps 🪜

**0️⃣ [What you need to prepare](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#what-you-need-to-prepare)**

**1️⃣ [Making a pompom](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#1️⃣-making-a-pompom)**

**2️⃣ [Making the Teensy-Circuit](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#2️⃣-teensy-circuit)**

**3️⃣ [Setting up TeensyDuino](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#3️⃣-teensyduino)**

**4️⃣ [Downloading and running the code](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#4️⃣-downloading-and-running-the-code)**
- [TeensyDuino Code](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#open-teensyduino-code)
- [Testing Hardware](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#testing-the-hardware--code)
- [Running Max 8](https://github.com/lelahandco/Technological-Exploration-HKU/wiki/Tutorial-✍️#opening-and-running-max-8)

# What you need to prepare:

**Hardware**
- Teensy 
- 1K Ohm resistor
- Breadboard
- 2-3 alligator cables
- Jumper wires
- E-Textile (ideally thick ones, You can use more than one kind of E-textile for colours)
- Stainless Thin Conductive Thread (0 resistive)
- A small cardboard box
- Thread and a needle (X conductive)
- Pieces of Leftover Cloth

**Software** (explanation  how to download in **step 3**) 
- [Max 8](https://cycling74.com/downloads)
- [Arduino IDE](https://www.arduino.cc/en/software)
- Teensy Loader


# Step-by-step Tutorial

## 1️⃣ Making a Pompom

<b>01</b> 

To make a pompom, we need E-Textile(s)

![00 2kinds](https://user-images.githubusercontent.com/87419398/228292251-6df7d498-0338-45b5-a341-eeff190aabe6.jpg)

and a pompom maker.

![10](https://user-images.githubusercontent.com/87419398/228292394-708012fd-163e-4300-9f79-73fc1eb41ce0.jpg)


> ❗Tips
> - You can buy E-textiles from [Bart Francis](https://www.bart-francis.be/nl/etextile-high-tech-garen-co/g-128)
> - Download the 3d model code from here: [Parametric Pompom Maker](https://www.thingiverse.com/thing:2749511).
> Import it with [Cura](https://www.createeducation.com/software/cura/) to 3d print it.
> - To customize the size and shape, use [OpenSCAD](https://openscad.org/).
> - If you're not able to 3d print, cut cardboards in donut-shapes with [this method](https://youtu.be/zok9hqyhTQ4).

***

<b>02</b>

Put two half-donut shaped pieces together and wind the thread tight around them.
Repeat it with the rest two pieces.

![11](https://user-images.githubusercontent.com/87419398/228295486-d8f1afd2-d51b-42b1-b07f-86f2cc82805f.jpg)

***

<b>03</b>

Put two ring pieces on and below to hold the yarns and keep the shape. Cut the donut all the way around. 
Cut a length of yarn about 10cm, slip the strand of yarn in-between, and tie off a pompom to be secure.

![12](https://user-images.githubusercontent.com/87419398/228295660-d2bd7cc0-a30a-4efc-8500-62816ce06877.jpg)

***

<b>04</b>

With some leftover cloth and a cardboard box, make a fluffy surface for kids to play with it !

Sew and attach conductive thread (0 resistive) to the left and right sides of the pom-pom and pierce 2 small holes (with a needle) so that the circuit goes inside the box.

![15](https://user-images.githubusercontent.com/87419398/228301853-8b7d5eb8-ee2d-4e7f-8df4-e17c6679182e.jpg)
![13](https://user-images.githubusercontent.com/87419398/228300448-4b1a2893-b1a3-4374-975d-b8f6719fbdc5.jpg)
![14](https://user-images.githubusercontent.com/87419398/228300486-ef6ceba4-0025-4871-b385-b9a0ef3a492a.jpg)


## 2️⃣ Teensy-Circuit

![Teensy circuit](https://user-images.githubusercontent.com/87419398/228326723-727b4669-7519-4bd9-965e-bfd06880e177.png)

Resistance Measurement.
Connect the two lines from a pompom to the circuit. 

## 3️⃣ TeensyDuino

After making your own e-textile pompom & setting up the hardware circuit as shown above, we can start with setting up the software part of this build.
Let's start with downloading the first coding program we'll need: 

> Download: [Arduino IDE](https://www.arduino.cc/en/software) **Version Legacy IDE (1.8.X)**

Arduino IDE is a program where we can code for different microcomputers like the Arduino or **Teensy**! After downloading Arduino IDE we can set it up for use with our teensy:

> Follow this short tutorial for the full setup: [Tutorial 1: Software Setup](https://www.pjrc.com/teensy/tutorial.html).

Have you been able to run the "Blink" program? Amazing! Then it's time for our next step.

_Make sure that you've downloaded max 8 as well, you can [Try it for free for 30 days](https://cycling74.com/downloads)_

## 4️⃣ Downloading and running the code

Coding can seem daunting, but don't you worry, most of the work is done for you! :)

> Open the [Code page of the GitHub](https://github.com/lelahandco/Technological-Exploration-HKU)

Click on the green box that says: _**Code**_, then click on _**download ZIP**_
After the ZIP has downloaded, open the map and UNZIP it in a place on your device (wherever you like!)

> Open **"PompomTeensy > PompomTeensy.ino"** with the Arduino IDE

You should now see code, the basis of reality, the fabric of space and time...

***

### Open TeensyDuino Code

Now that you've opened the code and have the hardware ready, we can test the system and see if it's ready for our wonderful sounds.
Connect the Teensy to your device via USB.

> In Arduino IDE, make sure that under _**Tools > Board**_ & _**Tools > Port**_ the teensy is connected. 
If you don't see them as an option, make sure your USB is connected and make sure you've followed [Tutorial 1: Software Setup](https://www.pjrc.com/teensy/tutorial.html).

> Now, uncomment the code under "VALUE TEST" by deleting the slashes "//" before the code or select lines 38-41 and press _**Ctrl+/**_
> Then Verify the code by pressing ✅ in the upper-left corner, and then we can upload the code on to the teensy.

> *Press the button on the teensy to put it in programmer mode* and then press ➡️ in the upper-left corner of Arduino IDE to upload the code. You should see a loading bar, give it a minute.

***

### Testing the hardware & code

Now that we've uploaded the code, let's see what values we are getting from our pompom!

> In Arduino IDE, open _**Tools > Serial Monitor**_ or press _**Ctrl+Shift+M**_
See the numbers flying through the screen?? That's good!

Now look at how big the numbers are, squeeze the pompom that connected to the Teensy Circuit, does the number change? GOOD!

**Do the numbers not change when you squeeze the pompom?**
- Sometimes e-textiles can be not 100% reliable, if the number seems to hang high, touch the pompom and move it around to bring it back
- Check if everything is connected (in the right place).* 
- If that doesn't seem to be the problem, test your pompom, cables and teensy with a multimeter to check if nothing is faulty.

> Corrispond the numbers you are getting with the code under "VALUE OUTPUT"

What is the number it gives when you touch nothing? Where does it change to when you do touch it? What is the line it goes over, change the 30 behind "touchValue > ..." to that number.
If while playing around with your hardware this baseline changes, you can always test it like this again and change the threshold number.

After doing this, put everything under "VALUE TEST" in comment again by selecting lines 38-41 and pressing _**Ctrl+/**_ or putting "//" in front of the lines. Now upload it again by pressing the button on the teensy to bring it into programming mode and clicking ➡️ in Arduino IDE.

**Make sure to close the Serial monitor when you are done with it!**

***

### Opening and running Max 8

Make your way back to the UNZIPPED map

> Open **"PompomTeensy > PompomTeensy.maxpat"**

You should see the wonderful colours of the Max patch. But don't be overwelmed, i'll show you where everything is!
The Max Patch (what you see now) contains lots of comments to show you through the process.

**View reminders before we start**
> Make sure the teensy is still connected and you've uploaded the code with the "VALUE TEST" code commented with "//"
> Make sure you've closed the Serial monitor in Arduino IDE
> Go to _**Options > Audio Status...**_ and choose your output (and input device)

Time to set up our Max Code, we are almost done!!

> Press "print" in the red box. Check the max console by clicking the hamburger menu/5 stacked lines on the right hand of the screen in Max 8.
> Now check which port contains a Standard USB Device, change "j" (by "Ctrl+click" an empty space to start editing/unlocked mode & double clicking the _**"serial j 9600"**_ box) to the letter in the _**"serial j 9600"**_ box so that it corrisponds with that port.

After you've done this exit the editing/unlocked mode by "Ctlr+click" an empty space!

Now press the X/Toggle in the red box... You should see the butting on the bottom of the red box light up every 33 ms.
**if not?**
- Check if the Serial monitor in Arduino IDE is still open, close it!
- Check if the code is uploaded correctly, after uploading change the letter in the "serial j 9600" box to the one that it shows when you press "print"

**If everything is connected correctly, you should be able to see the number in the orange box change when you squeeze the pompom**

Follow the comments in the Max patch and play around!

# ✅ Questions?
If you can't figure out a specific part, or you have feedback for us, don't be afraid to contact Lelah at:
- LvanEijnsbergen@outlook.com
for all your questions!






