This is the log page. Here we will keep track of our weekly progress and log any findings to use later.

# Planning

### Febuary 27
Working on prototype. Smaller scale with an Arduino.

### March 22
Presentation of artifact(s) + feedback and pointers for improvement

### March 29th
Delivery of artifact(s)

# Week 0️⃣
_Feb 6 -> 12_

FEB 8 After going through the assignment and assessing what we wanted to learn in this class, we found that we share an interest in interactive works that rely on touch. We both wanted to learn how to use the Raspberry Pi to link hardware and (musical) coding languages together.

FEB 10 We sat together and previewed the already existing work (that Hwanhee made). Then we made a MoSCoW and discussed our options for different microcontrollers. Lastly, we configured the GitHub, so we can both use it.

## MoSCoW
### Must
* Textile as intractable material
* Using a microcontroller to make a standalone system
* System makes sound with incoming data from textile 

### Should
* Make new textile object(s)
* Do research on the interactive aspect

### Could
* Make algorithmic composition (in musical coding language)
* Make is usable for performance

### Would
* Fashion runway show
* Make a garden of intractable cloth flowers

# Week 1️⃣
_Feb 13 -> 19_

<b>FEB 15</b>
We presented our concept and MoSCoW. We asked to change our MoSCoW to exclude a specific musical coding language, and be more specific with what microcontroller/computer to use.

# Week 2️⃣
_Feb 20 -> 26_

<b>FEB 20</b>
We went to visit Michelle Vossen in their workshop. They showed us a lot of different things like: Different types of conductive threads, techniques for using these threads, concepts on fabrics and analoge & digital sensors and code we can use. We decided we will make an e-textile sweater with multiple analogue resistors (conductive thread) that encourage the connecting of bodies. The different parts would make their own sound and together make a concert of sounds. 

### Prototype deliverables
* Sweater approximately the size of a handhttps://github.com/lelahandco/Technological-Exploration-HKU/wiki/_new
* 2 different resistive patches connected via alligator clips to the Arduino
* Arduino code to test how strong the resistance is (and make funky noises).

# Week 3️⃣
_Feb 27 -> Mar 4_

<b>FEB 28</b>
A small hiccup in our plans: Michelle Vossen was sick on monday, which resulted in us not being able to ask her questions and experiment with her fabrics for our first prototype. We changed our vision for the project from a wearable piece to something with more play potential. This could be balls that can be touched (together) or something else with an open/toy like design. We purchased conductive fabric to experiment with on our own. Getting the right Microcontroller and planning what code to use is a big obstacle at this point in time.

[CONDUCTIVE POMPOM](https://www.kobakant.at/DIY/?p=2028)
![IMG_8942](https://user-images.githubusercontent.com/87419398/221888678-5e3fe239-d13c-4bc2-a8fe-5ef5c8a9683b.jpg)

<b>MAR 1</b>
We presented our progress on class. The teachers are helping us get the materials we need and were positive about our progress.

# Week 4️⃣
_Mar 6 -> Mar 11_

<b>MAR 6</b>
Working in the HKU Texspace. Testing different e-textiles (with Arduino UNO) and setting up Daisy Seed with Arduino IDE, MAX gen~ and Plugdata. Looking through the available documentation for the Daisy Seed exploring the possibilities (and seeing up an account on the Daisy Seed Forum).

![IMG_20230306_153907](https://user-images.githubusercontent.com/102801343/223677502-812bc831-9fce-442f-8178-1140839e17d6.jpg)

<b>MAR 8</b>
After having problems with the example blink code (Arduino IDE 1.8) [I got help](https://forum.electro-smith.com/t/arduino-ide-setup-not-going-well/2683/11) on the Daisy Seed Forum, and it turned out that I needed to use Arduino IDE 2.0. It works!🎆

# Week 6️⃣
_Mar 20 -> Mar 24_

<B>MAR 20</b>
Lelah did research on [DaisyDuino🌼](https://github.com/electro-smith/DaisyDuino) and put first version of code together for more experimentation with the actual e-textiles the following day 

Hwanhee made 5 kinds of pompom with 3 different e-textiles.

![00 3kinds](https://user-images.githubusercontent.com/87419398/226587581-60c90ce0-a581-4732-a7e3-d7dffda6ecce.jpg)
We have 3 types of e-textiles with different conductivity.
1)
2)
3)

![01 measureresist](https://user-images.githubusercontent.com/87419398/226587586-119256e4-1944-45ac-856d-fc3f70258850.jpg)
12m(=15cm*80) : 85 ~ 100 Ohms

![03 pompomdonut](https://user-images.githubusercontent.com/87419398/226587589-a1d183a5-3d6c-49c1-b419-e04afca04d57.jpg)
![04 pompomthread](https://user-images.githubusercontent.com/87419398/226587592-e71ca0cd-a9ed-440f-be76-99a4852804e6.jpg)
![05 pompom process](https://user-images.githubusercontent.com/87419398/226587595-cbdafe7d-ce60-4da0-9176-0ec2dcf4e343.jpg)
![06 pompom1](https://user-images.githubusercontent.com/87419398/226587596-45a1f84c-0cb3-42bd-addc-a1c20f81b35b.jpg)
I made pompoms using this method: [How to make a pompom](https://youtu.be/zok9hqyhTQ4)

![07 pompoms](https://user-images.githubusercontent.com/87419398/226587597-579fe5f2-b7a8-4846-bd26-a5aff12cc913.jpg)
There are now 5 types of Pom Poms.
The red thread wasn't thick, but I was able to make pompoms with it.
The Naivy yarn was too hard and the gray yarn too fine to make pompoms. So we will have to make red pompoms mixed with naivy&grey.

<b>MAR 21</b>
![circuit tryout](https://user-images.githubusercontent.com/87419398/226665094-7468c2c1-a2b4-4103-9cfe-187b1d0951ce.jpg)

https://user-images.githubusercontent.com/87419398/226666443-5336e7aa-de05-4412-9838-b5a5a7e3787d.mp4

We combined the hardware and the Daisyduino code. I seems to work some of the time but the hardware connection was irregular, resulting in a constant value most of the time. We'll have to bring this problem to class tomorrow.

<b>MAR 22</b>
Testing the faulty setup, the problem is found in how the daisy interprets the message or the software. The sensor seems to work as intended.

Completely disconnecting the daisy seed from the circuit and linking the 3.3v to the A0 (or A1) directly, it still doesn't read any meaningful data.

even with the simplest code (in Arduino / Daisy):
```
void setup() {
  // put your setup code here, to run once:
  pinMode(A1,INPUT);
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  int in = analogRead(A1);
  Serial.println(in);
  delay(10);
}
```


<b>MAR 23</b>
Lelah made a prototype with a teensy 3.2, arduino IDE & Max msp. It can be found in the code under "teensyTest" 🧪 (updated code under "PompomTeensy")

<b>MAR 27</b>
Hwanhee made a sustainable cloth toy box that can hold teensy and a breadboard. At Texspace, Michelle gave some useful tips and lent a 3D printed pompom maker so we could make even more fluffy pompoms! She shared the 3D model code for Pompom Maker: [Parametric Pompom Maker](https://www.thingiverse.com/thing:2749511)

In [thingivers](https://www.thingiverse.com/), people share files for 3D printer, laser cutter, or CNC.
[OpenSCAD](https://openscad.org/) is a software to load and customize 3d models.
[Cura](https://www.createeducation.com/software/cura/) is a software used for printing 3d model files.



![10](https://user-images.githubusercontent.com/87419398/228202577-27572740-291d-44d2-a750-8bd345d289e3.jpg)
![11](https://user-images.githubusercontent.com/87419398/228202585-4eda3504-10a0-4dff-ae55-6403c3fd8042.jpg)
![12](https://user-images.githubusercontent.com/87419398/228202588-a60bbcd2-6f37-40b3-8432-2fafd31d6f48.jpg)
![13](https://user-images.githubusercontent.com/87419398/228202589-448133dc-154e-4a25-bddb-5f68b633d6c6.jpg)
![14](https://user-images.githubusercontent.com/87419398/228202590-511adf2d-a3c8-43a2-b628-e8259ee40340.jpg)
![15](https://user-images.githubusercontent.com/87419398/228202593-5ee4c1df-0731-460e-843f-b05b71ade72d.jpg)


<b>MAR 28</b>
Lelah worked on the arduino IDE/Teensy & Max msp code. The files can be found at "PompomTeensy"🌸.



<img width="272" alt="Max_mutpwqZYo7" src="https://user-images.githubusercontent.com/102801343/228217242-7b89de4f-49d4-4a16-895f-f92061752da6.png">

_A screenshot of the max msp code_

## Links

### Thread/Material
* [E-Textile Bart-francis](https://www.bart-francis.be/nl/etextile-high-tech-garen-co/g-128)
* [Resistive thread India Mart](https://www.indiamart.com/proddetail/resistive-thread-8573341612.html)

### Reference
* [Textile-academy](https://class.textile-academy.org/classes/2022-23/week05/)
* [Kobakant](https://www.kobakant.at/DIY/?p=7639)
* [Sound Lab Amsterdam](https://www.muziekgebouw.nl/pQoxDSw/wat-is-soundlab)

### Daisy Seed
* [Daisy Seed GitHub Documentation](https://github.com/electro-smith)
* [Daisy Seed Forum](https://forum.electro-smith.com)
* [Daisy Seed Pure Data](https://www.reddit.com/r/puredata/comments/vdomfc/turn_your_pure_data_patcher_into_a_hardware_synth/)
* [Buy Daisy Seed 1](https://midiamsterdam.nl/electrosmith-daisy-seed.html)
* [Buy Daisy Seed 2](https://www.electro-smith.com/daisy/daisy)

### Lelah Interaction Design Research
* [Dutch Notion](https://lelahhku.notion.site/Sid-2c-De-Gebruiker-142ac928320d421fa4853505bbb37b1b)

### ETC
* [Arduino Resistance Measurement](https://circuits4you.com/2016/05/13/arduino-resistance-measurement/)
* [Raspberry Pi setup](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)
* [Raspberry Pi audio setup](https://projects.raspberrypi.org/en/projects/raspberry-pi-using/4)
* [Plug Data](https://plugdata.org/)
