This is the project page for Barrett and Amara's Pi in the Sky project.
The media and files for this project are located [here](https://drive.google.com/drive/folders/1esaPi3y6qm1p5ZarPjROJN2QxnBNeMxv?usp=sharing).

## Project Goal
The goal for this project is to get a Raspberry Pi into the air by any means necessary, collecting data along the way.

We will be using a model rocket to launch our Raspberry Pi ~1000ft into the air.

## Materials
To create our project, we will be using:
* A 3d printer + plastic
* A laser cutter + 3.75mm acrylic
* An Estes model rocket kit
* A Raspberry Pi Zero
* A PowerBoost 500C (to power the Pi)
* A 3.7v battery
* An Adafruit LSM303DLHC accelerometer
* A soldering iron

## Initial Design
Luckily enough, the Sigma Lab already has some model rocket kits so we will not have to purchase any. 

We will be designing an apparatus to attach all components to the rocket. It will fit around its body snugly so that it cannot slide off. All components, including the Raspberry Pi, battery chip, lithium battery, and accelerometer should fit onto this apparatus.

## Potential Roadblocks
We may run into a few problems during the course of our project that we will need to solve. These include:
*Model rockets are very precise and the addition of extra components may prevent it from taking off properly
*Since we can't drill any holes into the rocket itself, we will have to design an apparatus to attach the Pi to the rocket

## Planned Schedule
We will try to complete each phase of our project by the following deadlines:

| Goal | Part of project | Actual completion
--- | --- | --- 
October 26, 2018 | We will have completed all planning for our project. We will have a clear idea of how each component will work and we will be able to begin designing. |
November 2, 2018 | All components that will be 3d printed will be fully designed in SolidWorks so we can print and test. A rough draft of our code will be written as well. |
November 16, 2018 | We anticipate that revisions to our design will be necessary, so we will have the final draft of all components designed in SolidWorks. |
November 30, 2018 | We are giving ourselves two weeks of testing to ensure that our design is complete. It is too early to anticipate how well our design will work, but we hope to complete our project by this date. |
December 7, 2018 | By this point, our project will be complete and all documentation will be written. If our project is not complete for any reason, we will begin wrapping it up. |

## Work Log
Milestone? | Date | Summary
--- | --- | --- 
Initial Pi holder design completed | Mid-October? | Finished the initial design of the part which attaches all of our chips to the rocket
Lightened Pi holder completed | 11/15/18 | Finished lightening the Pi holder, separating it into two parts, and started printing
Chip models made | 11/19/18 | Finished and uploaded Solidworks versions of Powerboost and accelerometer, which the library didn't have models of
Battery sleeve started | 11/26/18 | Made a small part to test dimensions of a sleeve to hold the battery. The original part didn't have anything to hold the batter in place, and making a separate part to test meant we could get it right without wasting material of a full pi holder
Battery sleeve printed | 11/29/18 | Printed the finalized prototype battery sleeve and incorporated the design into the Pi holder
Code written | 12/13/18 | Finished code
Rocket assembled | 12/13/18 | Fully assembled model rocket 
Wired everything | January | Added all sensors and chips to the rocket, fixed the ones that didn't work
Pi Holder 2 finished | January | Printed bigger holder and got it wired
First launch | 2/7/19 | First launch of the rocket
Second launch | 3/4/19 | Second launch
Third launch | 3/27/19 | Third launch, rocket went straight
Fourth launch | 4/22/19 | Fourth launch

## First Launch
The first launch was more of a test than a proper launch. Since the C6 engine was rated for a maximum weight of 113 grams and our rocket weighed 164, we weren't even sure it would get off the ground. It did successfully lift off, but not quite according to plan. The rocket pitched forward soon after it cleared the launch rod, flew in a half circle before righting itself, then flew up several more meters before falling back over and firing straight into the ground. This was before the parachute could deploy or the engine could even cut off, so it continued firing sideways for another second or so. 

The Pi and all sensors stayed securely in place, including the wiring. The rocket itself was mildly damaged: a fin snapped off on impact with the ground and the elastic cord attaching the cone came out.  

Video: https://www.youtube.com/watch?v=kVO9uL9ZAFs

### Data

Temperature, pressure, and magnetometer data not included. Data starts two seconds before liftoff and ends two seconds after hitting the ground

Time | Altitude | Acccel X | Acccel Y | Acccel Z
--- | --- | --- | --- | --- 
16:46:08 |	101.4808837 |	106 |	1048 |	67
16:46:09 |	101.4808837 |	109 |	1047 |	65
**16:46:10** |	101.1782373 |	491 |	2035 |	-469
**16:46:11** |	108.0404508 |	114 |	1200 |	-384
**16:46:12** |	109.8071957 |	20 |	-23 |	-521
**16:46:13** |	103.4987712 |	-39 |	-18 |	-817
**16:46:14** |	101.4808837 |	-202 |	26 |	955
16:46:15 |	100.5561496 |	-347 |	64 |	991
16:46:16 |	100.9764731 |	-350 |	59 |	992

Max height: 8.629 m

Max Y acceleration: 9.351 m/s^2

### Takeaways
We decided the pitching over was likely due to it having an off-center center of mass. For the next launch, we'll switch back to the lighter Pi holder, use Solidworks to make sure the CoM is centered, and switch to an engine with a shorter burn time. If there is a same-sized engine  with a higher thrust, we'll use that. In addition, we'll shorten the time between measurement from 1 second to as quickly as possible in order to get more accurate data.  

## Second Launch
We made a number of changes for the second launch. The biggest was switching back to the smaller Pi holder and measuring data five times every second instead of one. After making a Solidworks model, we also glued a nickel underneath the PowerBoost as a counterweight to recenter the rocket's center of mass and make for a more stable flight. 

The nickel didn't seem to have the effect we hoped, but the launch was a definite improvement nonetheless. The rocket went faster and higher and higher thanks to the decreased weight, and we got much more data. It still had the problem of turning sideways almost as soon as it was no longer held vertical by the launch rod, then corkscrewing through the air until it slammed into the ground like an especially dangerous lawn dart.

Once again, the Pi and all the sensors and wiring were intact. No fins snapped off the rocket body this time,  but the parachute was melted and singed slightly by the engine. We'll probably replace it for the next launch. 

Videos: 
https://www.youtube.com/watch?v=qaJJW--wObI&feature=youtu.be
https://www.youtube.com/watch?v=-XhZyA5f_r4 (slo mo)

### Data
Time | Altitude | Acccel X | Acccel Y | Acccel Z
--- | --- | --- | --- | ---
14:30:52.8 |	127.4069043 |	-5 |	1023 |	49
14:30:53.0 |	126.8169576 |	-13 |	1020 |	54
14:30:53.2 |	126.9012336 |	-6 |	1019 |	57
14:30:53.4 |	126.3113156 |	-8 |	1022 |	57
14:30:53.6 |	126.9855104 |	-10 |	1021 |	53
14:30:53.8 |	126.6484075 |	101 |	1208 |	341
14:30:54.0 |	130.2728364 |	-89 |	1800 |	83
14:30:54.2 |	142.4196763 |	16 |	1980 |	203
**14:30:54.4** | 127.7440317 |	1204 |	2025 |	-95
**14:30:54.6** | 139.1285042 |	276 |	2037 |	-1018
**14:30:54.8** | 132.2963235 |	194 |	2040 |	-848
**14:30:55.0** | 140.7317655 |	-767 |	2040 |	-1213
**14:30:55.2** | 144.8676345 |	-321 |	2040 |	-1415
**14:30:55.4** | 146.8939674 |	-160 |	2040 |	-1261
**14:30:55.6** | 154.9187514 |	-690 |	778 |	-1575
**14:30:55.8** | 141.6600825 |	-200 |	530 |	-1754
**14:30:56.0** | 140.8161545 |	-190 |	337 |	-1718
**14:30:56.2** | 137.694217 |	-97 |	105 |	-1848
**14:30:56.4** | 136.428834 |	-132 |	-70 |	-1822
**14:30:56.6** | 135.8383747 |	-35 |	-70 |	-1366
**14:30:56.8** | 136.5131881 |	23 |	-84 |	-735
**14:30:57.0** | 131.453156 |	 -113 |	-171 |	-771
14:30:57.2 |	130.8629794 |	118 |	-436 |	 102
14:30:57.4 |	130.6943637 |	-95 |	-794 |	334
14:30:57.6 |	130.9472883 |	-104 |	-877 |	408
14:30:57.8 |	130.4414453 |	-118 |	-899 |	432
14:30:58.0 |	131.2845307 |	-122 |	-903 |	433
14:30:58.2 |	130.2728364 |	-119 |	-903 |	434
14:30:58.4 |	130.6100569 |	-119 |	-906 |	433

Max height: 28.149 m 

### Takeaways
Despite our attempts to center the CoM, the rocket is still highly unstable. To fix this, for the next launch we'll try putting the Pi holder higher on the rocket. This raises the center of mass and should give the fins a better chance of correcting any tipping. We'll also find a more accurate way to weigh our parts (the scale in the mech lab only measures grams to the ones place), which will give us a more accurate SolidWorks model to work off of. Actually rebalancing the rocket could be difficult. More counterweight weighs the rocket down even more, and a complete redesign is time consuming. If nothing works out, we could just add more engines. That always works.

## Third launch

We reweighed all our parts to two decimal places and rebalanced the Solidworks model, but decided not to reprint anything for this launch. We also did a Flow Simulation, but didn't get any useful information from it. The only changes we made were attaching the holder near the top of the rocket instead of the bottom. We also patched the holes in the parachute with tape and removed the nickel (the fully assembled rocket turned out to be heavier on the nickel side, so keeping it would have made the tilt worse), but these changes were small enough they probably didn't contribute much to the results. 

This time, the rocket launched almost vertical. We had angled the heavy side into the wind hoping to counteract any listing. Even though it listed anyway, the rocket was much better able to correct itself. The rocket went high enough and stayed in the air long enough that the parachute _should _have been able to deploy, but didn't because the engine exhaust had melted a part of it together. The rocket crash landed point first on a road (nearly hitting a car), so the damage was much worse than the other launches. The rocket body was crumpled, a fin had snapped off, the Pi Holder was  folded in at the top and all three alignment pegs snapped off, the altimeter header bent (though still usable), and the parachute fused together. Unfortunately, we didn't get any data from this launch, and lost the launch tower after leaving it outside. The SD card came out of the Pi on hitting the ground, and a bad connection might've kept the sensors from initializing properly.

For the next launch, we'll rebuild the entire rocket body, reprint the Pi Holder with the altimeter moved to the other side for improved balance, and add an LED indicator light so we can make sure the sensors are working.

## Fourth Launch 

The only major changes we made for this launch were the reprint of the Pi holder to switch the altimeter to be on the same side of the holder as the battery. Wiring got a little annoying, but the rocket was much better weighted for this launch.  The new rocket body, launch tower, and launch signal thing were made out of parts scavenged from the model rocket bin to save assembly time. The SD card was taped in place.

The rocket was much better balanced this time. I could balance the full rocket on a finger for a few seconds, as compared to the last iteration where it would immediately fall. The flight was noticeably straighter too, not drifting nearly as far against the wind. The parachute didn't deploy again, leaving the rocket to good old fashioned lithobreaking, but it hit the field instead of asphalt. We have another crumpled rocket, a loosening accelerometer header, and sensor data that, while saved this time, ends on impact. 

For launch hopefully-final number five, we're going to try and make sure the parachute deploys. This might mean adding more recovery wadding, tying it closer to the cone, or just packing it tighter. We'll also look into ways of making a more resilient rocket body so that if/when it crashes again, we won't have to make a new one. We were lucky to have left an almost fully-constructed rocket body from earlier in the year, but now, rebuilds will take way more time.

### Data

Bolded times are engine firing. Data cuts off just as rocket hits the ground.

Time | Altitude | Acccel X | Acccel Y | Acccel Z
--- | --- | --- | --- | ---
14:55:06 |	29.8 |	100323 |	84.09284354 |	33 |	1019 |	-34
14:55:06 |	29.8 |	100317 |	84.34463657 |	32 |	1018 |	-35
14:55:06 |	29.8 |	100317 |	84.09284354 |	33 |	1018 |	-33
14:55:06 |	29.8 |	100314 |	84.59643569 |	26 |	1017 |	-31
14:55:06 |	29.8 |	100332 |	84.51250197 |	32 |	1018 |	-34
14:55:07 |	29.8 |	100317 |	83.75712898 |	33 |	1020 |	-32
14:55:07 |	29.8 |	100320 |	84.26070488 |	30 |	1020 |	-35
14:55:07 |	29.8 |	100317 |	84.68037009 |	30 |	1020 |	-35
14:55:07 |	29.8 |	100314 |	84.34463657 |	29 |	1022 |	-32
**14:55:07** |	29.8 |	100316 |	84.93217734 |	113 |	1198 |	-77
**14:55:08** |	29.8 |	100235 |	91.649288 |	235 |	1830 |	-596
**14:55:08** |	29.7 |	100128 |	102.2375456 |	110 |	1988 |	-488
**14:55:08** |	29.5 |	100038 |	111.4059379 |	94 |	2027 |	-486
**14:55:08** |	29.3 |	99918 |	116.9613757 |	122 |	2037 |	-641
**14:55:08** |	29.1 |	99794 |	131.453156 |	119 |	2040 |	-919
**14:55:09** |	28.8 |	99635 |	140.9005442 |	526 |	1971 |	-1136
**14:55:09** |	28.5 |	99523 |	152.1304917 |	489 |	1929 |	-1433
**14:55:09** |	27.5 |	99389 |	163.5417461 |	649 |	1864 |	-1603
**14:55:09** |	27.9 |	99252 |	175.6429209 |	631 |	1827 |	-1454
14:55:09 |	27.6 |	99232 |	174.9655593 |	526 |	-398 |	-1394
14:55:10 |	27.4 |	99271 |	173.2723489 |	492 |	-780 |	-1140
14:55:10 |	27 |	99294 |	169.6328816 |	313 |	-736 |	-871
14:55:10 |	26.9 |	99300 |	170.9023183 |	338 |	-609 |	-725
14:55:10 |	26.7 |	99244 |	172.2565552 |	249 |	-485 |	-532
14:55:10 |	26.5 |	99225 |	174.4575672 |	222 |	-387 |	-443
14:55:11 |	26.5 |	99247 |	174.7115602 |	140 |	-300 |	-352
14:55:11 |	26 |	99065 |	195.8995187 |	182 |	-238 |	-312
14:55:11 |	26.2 |	99192 |	177.3365182 |	140 |	-159 |	-230
14:55:11 |	26.2 |	99223 |	176.4050055 |	124 |	-110 |	-158
14:55:11 |	26.2 |	99236 |	175.0502271 |	54 |	-82 |	-144
14:55:12 |	24.4 |	98782 |	189.0298801 |	84 |	-68 |	-126
14:55:12 |	25.6 |	98870 |	198.3601253 |	36 |	-44 |	-128
14:55:12 |	26 |	99191 |	179.2844969 |	25 |	-4 |	-92
14:55:12 |	26 |	99187 |	180.2162682 |	19 |	5 |	-59
14:55:12 |	26.2 |	99246 |	173.9495999 |	21 |	-7 |	-46
14:55:13 |	26.3 |	99275 |	172.5104943 |	51 |	-30 |	-52
14:55:13 |	25.4 |	99062 |	212.6261732 |	73 |	-56 |	-53
14:55:13 |	24.7 |	98837 |	194.2028886 |	88 |	-41 |	-21
14:55:13 |	25.7 |	99193 |	180.4704022 |	205 |	-147 |	178
14:55:13 |	25.6 |	99196 |	178.2681146 |	-11 |	-165 |	93
14:55:14 |	25.3 |	99142 |	185.554389 |	57 |	-206 |	29
14:55:14 |	25.3 |	99227 |	169.548258 |	-19 |	-284 |	-45
14:55:14 |	25.7 |	99373 |	163.5417461 |	14 |	-287 |	-209
14:55:14 |	25.4 |	99324 |	175.2195647 |	49 |	-406 |	-172
14:55:14 |	23.8 |	98874 |	200.5666829 |	203 |	-404 |	-146
14:55:15 |	24.7 |	99220 |	183.7747102 |	260 |	-483 |	-194
14:55:15 |	25.2 |	99506 |	150.9478199 |	476 |	-384 |	-126
14:55:15 |	25.2 |	99539 |	149.0896077 |	278 |	-354 |	1
14:55:15 |	24.9 |	99354 |	176.5743652 |	20 |	-2 |	407
14:55:15 |	23.9 |	99317 |	155.0877609 |	320 |	-407 |	-202
14:55:16 |	24.8 |	99646 |	140.8161545 |	108 |	-644 |	-933
14:55:16 |	23.4 |	99481 |	149.1740647 |	149 |	-799 |	-1070
14:55:16 |	24.6 |	99700 |	142.5884825 |	206 |	-1402 |	-1261
14:55:16 |	24.1 |	99774 |	133.7298654 |	-203 |	-604 |	236
14:55:16 |	24.4 |	99822 |	124.4575057 |	369 |	-683 |	-418
14:55:17 |	22.9 |	99431 |	121.0035604 |	88 |	-1124 |	-830
14:55:17 |	24.2 |	99901 |	120.0770875 |	162 |	-1069 |	-1209
14:55:17 |	23.8 |	99930 |	113.0049262 |	-178 |	-844 |	-1702
14:55:17 |	23.4 |	99729 |	132.7179329 |	-13 |	-1095 |	-1886
14:55:17 |	23.7 |	100012 |	122.5197852 |	-716 |	-1050 |	-2001
14:55:18 |	23.8 |	100353 |	82.33046303 |	-530 |	-1029 |	-1455
14:55:18 |	23.7 |	100322 |	84.09284354 |	-178 |	-291 |	-400
 
### Pictures 
![The smaller pi holder](https://github.com/agreen09/Engineering_4_Notebook/blob/master/Small%20Pi%20holder.PNG)

The smaller Pi holder

![the smaller pi holder with sensors](https://github.com/agreen09/Engineering_4_Notebook/blob/master/Small%20Pi%20Holder%20Wired.PNG)

Smaller Pi holder, now with sensors!

[[https://github.com/agreen09/Engineering_4_Notebook/blob/master/rocket%20assembly.PNG|the rocket assembly with the small pi holder]]

Full rocket assembly with the small Pi holder

## Code
````python
from subprocess import call
from time import sleep
import time
import socket
import os
import sys
import time
import datetime
import Adafruit_LSM303
import Adafruit_BMP.BMP085 as BMP085
import RPi.GPIO as GPIO
import gspread
import math
from oauth2client.service_account import ServiceAccountCredentials
 
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)
 
sensor = BMP085.BMP085()
lsm303 = Adafruit_LSM303.LSM303()
 
ipaddr = "---.---.---.---"
online = False
 
worksheet = None
string = None
freq = 1
 
fileName =  datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
dataFile = "Data/" + fileName
f = open(dataFile, "w+")
f.close()
data = []
pointer = 0
 
errorFile = "log.txt"
#f = open(fileName, "w")
#f.close()
 
EMAIL = ['bcrusse13@charlottesvilleschools.org',
         'agreen09@charlottesvilleschools.org']
NAME = str("[PI_DATA] " + datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
 
scope = ['https://spreadsheets.google.com/feeds',
         'https://www.googleapis.com/auth/drive']
 
def login_open_sheet(email, spreadsheet):
    """Connect to Google Docs spreadsheet and return the first worksheet."""
    	#gc = gspread.login(email, password)
    credentials = ServiceAccountCredentials.from_json_keyfile_name('pi-in-the-sky-13-ca776cc8e6db.json', scope)
    gc = gspread.authorize(credentials)
    sh = gc.create(spreadsheet)
    for i in range(0, len(EMAIL)):
        sh.share(EMAIL[i], perm_type='user', role='writer', notify=False)
 
    print ('Logged in successfully. New worksheet created\n')
    return sh.sheet1
 
def isOnline():
    gw = os.popen("ip -4 route show default").read().split()
    if(len(gw) > 0):
        return True
    else:
        return False
 
def getLine(index, incPointer=True):
    global pointer
    f = open(dataFile, "r")
    d = f.readlines()
    f.close()
    if(index == -1):
        return d
    else:
        pointer += 1
        return d[index]
 
def fileLen():
    f = open(dataFile, "r")
    d = f.readlines()
    f.close()
    return len(d)
 
def fileWrite(string):
    f = open(dataFile, "a")
    f.write(string)
    f.close()
    return 1
 
 
start = time.time()
loopStart = None
timeCheck = None
 
def elapsed():
    return time.time() - start
 
def getTime():
    return datetime.datetime.now().strftime("%H:%M:%S")
 
def main():
    global worksheet
 
    elapsed()
 
    if worksheet is None:
        print ('Logging in...')
        worksheet = login_open_sheet(EMAIL, NAME)
        worksheet.append_row(('Time', 'Temp', 'Pressure', 'Altitude', 'Accel X', 'Accel Y', 'Accel Z', 'Mag X', 'Mag Y', 'Mag Z'))
 
    temp = sensor.read_temperature()
    pressure = sensor.read_pressure()
    altitude = sensor.read_altitude()
 
    accel, mag = lsm303.read()
    accel_x, accel_y, accel_z = accel
    mag_x, mag_y, mag_z = mag
 
 
    tempStr = str(temp)
    pressureStr = str(pressure)
    altitudeStr = str(altitude)
 
    print ('Temperature: ' + str(temp) + ' C')
    print ('Pressure: ' + str(pressure) + ' Pa')
    print ('Altitude: ' + str(altitude) + ' m')
 
    #try:
    #json.dumps(my_dictionary, indent=4, sort_keys=True, default=str)
 
    fileWrite(getTime() + ", " + tempStr + ", " + pressureStr + ", " + altitudeStr + ",  [" + str(accel_x) + ", " + str(accel_y) + ", " + str(accel_z) + "], [" + str(mag_x) + ", " + str(mag_y) + ", " + str(mag_z) + "]\n")
    if(isOnline()):
        #timeCheck = elapsed()
        #while(pointer < len(getLine(-1)) and elapsed() - timeCheck < freq - 0.5 and isOnline()): 
            #data = getLine(pointer).split(", ")
            #worksheet.append_row((str(data[0]), str(data[1]), str(data[2]), str(data[3])))
            worksheet.append_row((getTime(), tempStr, pressureStr, altitudeStr, str(accel_x), str(accel_y), str(accel_z), str(mag_x), str(mag_y), str(mag_z)))
            #print ('Wrote a row to ' + NAME + '\n')
            #print(str(data[1]), ", ", str(data[2]), ", ", str(data[3]))
 
    #except:
        # Error appending data, most likely because credentials are stale.
        # Null out the worksheet so a login is performed at the top of the loop.
        #print ('Append error, logging in again')
        #worksheet = None
        #time.sleep(freq)
        #continue
 
while True:
    try:
        loopStart = elapsed()
        main()
        while(elapsed() - loopStart < freq):
            sleep(0.01)
        print("\n___\n")
    except Exception as e:
        f = open(errorFile, "a+")
        f.write(str(fileName) + "\n")
        f.write(str(e) + "\n\n")
        f.close()
        print(e)
        exit()
````