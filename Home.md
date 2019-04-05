
# Documentation

Contributions to this project in the future may require a certain amount of understanding of the formatting used. While the goal of this project is to make that understanding not required for the programmer or end user, and they should be able to simply add the module, import NanoPlotter and then send it a bunch of commands and have it just work. Contributing to the core of the project or fixing a bug or misunderstanding or improving it or porting it to another language, may require a more in depth understanding, so I have documented the format to the best of my understanding. 


LHYMICRO-GL Format
---

A fully working version requires some mapping of the permitted states and the commands to get to those states, then the API should be crafted to approximate those states. There are primarily two different modes for the Nano board: default and compact (可压缩). These modes share some of the same commands and states, but work in some fundamentally different ways.

In default, we can set the speed, cut/raster step, laser operation, and direction flags. We cannot unset cut mode. That has to be cleared (unless there's an unknown command to turn it off). All the commands and states trigger at the block end usually an (N) command, and the final flags states is what is executed. The X magnitude and Y magnitude are independent of each other, and combine values, these can be a 3 digit number below 256, |, with z being a slightly special case of being +256 rather than +26 (a=1, b=2, etc). Note that the last flag gets the magnitude so "RzzzzL" in default mode assigns the 1024 mils of distance to the "L" command (Top / -Y direction). Setting the laser in default can leave the laser on without the head moving. Sending "IDS1P" will simply turn the laser on. Sending "IUS1P" will turn the laser off. The default state for the laser is off so "I@S1P" will also reset the states and turn the laser off, and clear the other states, like direction, speed, raster step. The commands in default are executed with N. It is best to execute anything remaining a command state before switching modes or doing something that might object be weird if some left over magnitude is somewhere. These also combine and trigger as a block, so RzzTzzN is a diagonal move. All moves in default-mode are performed at full speed.

Switching to compact mode uses S1E. Switching into and out of this mode will reset the laser position (it will always be turned off) and will always utilize the speed value, cut setting, and step values set with V and C/G. Within compact the permitted commands are D,U,L,R,T,B,M,F,@ anything else will likely cause the mode to stop and often can result in non-understood behaviors. When you exiting S1E we usually end with a mode exit command (F or @) will be relevant only after doing command "SE" in default mode the N command exits the mode and SE sends thing we wanted. If we ended with the F command, then the state will become locked until the commands finish and querying the device returns a TASK_COMPLETE signal. If we send a @ command then we are reset and must set the correct modes again. These changes only apply after calling SE. So usually we end a mode with @NSE or FNSE. Simply exiting compact mode requires an N command. This will allow you to change the value of G or V (step and velocity), but you cannot unset a C (cut-mode) which will override the G and change the behaviors. So it's if we are expecting to use a different speed, we should be sure to reset.

Within compact mode, every command is executed as soon as it's sent. So D turns the laser on. Rzz moves +Y zz (512 mils) immediately. To perform a diagonal the M command is added (in default_mode it does the same as no command, causing the momentum to be assigned to R (+Y) and executed). The diagonal M is the in the last x direction set and last y direction set. So "RRLTB" is LB and goes (+x,-y). It is very often customary to assign these values just before S1E. So usually we see NRBS1E this sets the initial states to RB. And is highly relevant with raster-step harmonic motions. We don't want our mode sets to affect the previous commands, and more pressingly the harmonic motion G triggers on sign change within compact mode. So it matters heavily for M within compact mode, and when G is set.

With G set. The G setting operates only within compact mode and triggers a step between 0-63 mills, set during default mode. It can be set again without harm. But, the C setting causes G to become void and I see no way to unset C without calling reset @. The G parameter takes effect when we switch directional modes. So if we're going B (+X) and and trigger an T command (-X). The step is triggered. If we gave a magnitude for this step, the distance applied to this step is performed diagonally like an M command with that particular distance. If we wish to just transition to the given step given in G to the Y direction we should always transition without a distance. Also during the steps the laser state is always set to off. So often the harmonic motion requires us to go B(somedistance)TD(somedistance)BD(somedistance)... this will cause us to go +X, then the transition to T will cause a step, moving us (let's say the Y direction is R(+Y) and step distance is 10 G010) +Y by 10, turning off the laser. Then we turn the laser back on and go the distance -Y back. Then the transition from T to B will move +Y by 10 again and turn the laser off, we turn it back on and go back. Causing us to have parallel horizontal lines 10 mils apart. The step is in the direction set, so if we do L or R commands to change the vertical we will invoke the step operations (moving in the X, and turning off the laser) if we change the Y-direction currently set. This means that we should have these correctly set before entering the S1E Compact mode as we cannot change them within Compact mode without invoking a step. If C is set, the value of G is ignored and the direction transition tend to click more on the device.

Calling "S1P" triggers instant execution ignores any commands that occur after that. So this is usually used for 1 off commands like move right "IR(distance)S1P" then the rest of commands in the packet don't matter unless 1 of them is another P. Whenever there are two P commands in the same packet the device resets. Unless flushed out with an 'I' command. IPP will reset, but PIP will not. As it only had one P command. If the P commands these are in different packets they won't behave this way. S2P works like S1P but unlocks the rail so it moves more freely.

* I: Deletes the buffer. Any commands currently in the stack are deleted. This includes all commands preceding the I within the same packet. This does not reset any modes. Turning the laser on with IDS1P then sending any additional I commands does not turn the laser off.
* R,L: +Y, -Y direction flags. Set the direction flags for execution of the directional magnitude.
* B,T: +X, -X direction flags. Set the direction flags for execution of the directional magnitude.
* M: In compact mode, performs a 45° move in the direction of the last set direction flags. (Does nothing in default, R (+Y) gets the magnitude, doing LdistanceTdistanceN in default will do an angle in that mode)
* D,U: Laser On and Laser Off. Can be done in default or compact. Leaving or entering compact mode turns the laser off. When a step is invoked within compact, the laser is also disabled.
* C,G: Cut, Raster_Step. Can be set in default mode (in any order at any point in default), by C overrides the G value and prevents any steps from happening.
* V: Speedcode. Differs a bit by controller board, making some EGV files generally less compatible with each other as they are board dependent.
* @: Resets modes. Set all the set modes to the default values. Behaves strangely in default mode. Usually this is invoked while in compact mode, calling @ which resets, then N which exits compact mode, then SE which sends the resets.
* F: Finishes. Behaves strangely in default. In compact, requires we exit (N) then call SE to take effect. Waits until task is complete then signals the TASK_COMPLETE flag.
* N: Executes in default mode, in compact mode, causes the mode to end. We can then issue rapid moves and return to compact mode with S1E. We could override the speed or G value, but cannot unset the C without a reset.
* S1E: Triggers Compact Mode.
* S1P: Executes command, ignores rest of packet. Locks rail.
* S2P: works like S1P but does not lock the rail.
* PP: If within the same packet, causes the device to rehome and all states are defaulted.
* S2E: Goes weird, but sometimes returns the device just to the left (might be rehomed device with an unlocked rail).

![nano-new](https://user-images.githubusercontent.com/3302478/50664116-de28be80-0f60-11e9-8e7d-ca4cf5c5f6ba.png)

# Speed Codes

The units in the LHYMICRO-GL speed code have particular bands/gears which use different equations. It's unknown why it is implemented this way or why or how these equations come about. It the accuracy of these values is also unknown. They are largely emulated from the chinese software but there are many errors in that software. Doing real-world physical timing the device speed would be the only way to prove the values, or to know precisely how the device is doing this. However, as is, these equations can be used to convert between values and speeds.

The gear 0 isn't a real gearing. Rather in these gear-1 values, but the formatting of the speed code is `CV<speedcode>1C` where the appended C actually results in a slowed value seemingly with a changed slope of 1/12 the gearing slope.

The fundamental units within the speed code value is the period, the time between steps. All values are linearly related to the delay between ticks. The K40 is controlled with a stepper motor and the speed a stepper motor travels at is the result of the time between ticks. We are dealing with a 1000 dpi stepper motor, so, for example, to travel at 1 inch a second requires that the device tick at 1 kHz. This speed requires a delay 1 ms between ticks.


## Encoding
The speed codes are in the form `CV<SpeedCode><Gearing><Stepping><Diagonal Correction>C?` for boards M1, M2, B1, B2.

Speed codes are in the form `CV<SpeedCode><Gearing>` for boards A, B, M, as these later boards do not require diagonal corrections.

The speed code values are encoded as a 16 bit number which broken up into two 3-digit ascii strings between 0-255. For a value of `36176`, we encode this as `141` for the high bits and `80` for the low bits. In hex, `36174` equals 0x8D50 and 0x8D is 141 and 0x50 is 80 So the resulting speed code is `141080`. If we're using gearing 1 this would be encoded as `CV1410801`.

The stepping is a 3-digit ascii number between 0 and 128 which is used as a factor for the diagonal corrections.

The diagonal correction values are encoded just as the 16 bit number of the speed code is encoded (two 3-digit ascii numbers, denoting a 16 bit value). It denotes an added delay amount that is appended to the orthogonal delay amount, for when the device moves diagonally. 

## Gearing Equations

The calculated gearing equations where T is the millisecond delay between ticks, for various boards and speeds are as follows:

* A, B, B1
    * 0: 64752 - (T * 2000)
    * 1: 64752 - (T * 2000)
    * 2: 64752 - (T * 2000)
    * 3: 64640 - (T * 2000)
    * 4: 64512 - (T * 2000)
* B2:
    * 0: 64752 - (T * 2020)
    * 1: 64752 - (T * 2020)
    * 2: 64752 - (T * 24240)
    * 3: 64640 - (T * 24240)
    * 4: 64512 - (T * 24240)
* M:
    * 0: 60416 - (T * 12120)
    * 1: 60416 - (T * 12120)
    * 2: 60416 - (T * 12120)
    * 3: 59904 - (T * 12120)
    * 4: 59392 - (T * 12120)
* M1:
    * 0: 60416 - (T * 12120)
    * 1: 60416 - (T * 12120)
    * 2: 60416 - (T * 12120)
    * 3: 59904 - (T * 12120)
    * 4: 59392 - (T * 12120)
* M2:
    * 0: 65528 - (T * 1010)
    * 1: 60416 - (T * 12120)
    * 2: 60416 - (T * 12120)
    * 3: 59904 - (T * 12120)
    * 4: 59392 - (T * 12120)


## Speeds for gearing:

The typical breakdown of which gearing is used when depends on the speed requested. Some equations cannot logically denote some speeds. In some cases the value created will be negative. The Chinese software tended to bitshift the value anyway and put it in the higher-bit value as 1677???? as a negative 24 bit number. These are not actually accepted by the boards as correct values. Using some gearing at some speeds cause the device to be louder. The Chinese software used the following speeds to determine the correct gear to use. However, it is possible to use a different gear for many other valid speeds.

* Non-Raster:
    * 1: [0 - 25.4]
    * 2: (25.4 - 60]
    * 3: (60 - 127)
    * 4: [127 - max)
* Raster:
    * 1: [0 - 25.4]
    * 2: (25.4 - 127]
    * 3: [127 - 320)
    * 4: [320 - max)

The optional suffix-C notation is seen when values fall below a given minimum, this minimum value changes between board utilized.
* B2: [0 - 7)
* M: [0 - 6)
* M1: [0 - 6) or with raster [0 - 7)
* M2: [0 - 7)

The values for A, B, and B1 have a slope of 2000 and that can properly denote low values correctly and does not appear to use the C notation.

## Speedcode Values
The speedcode value is converted into two 3-digit ascii strings, but the value itself is derived from using a T value in terms of millisecond delay, in the correct gearing for the correct board. See the `Examples` section for examples.

## Step Values
The step value only given when there are diagonal corrections used by the speedcode is between 0 and 128 and usually it is the rounded-up value of the speed as expressed in mm/s so if we are going 1 inch a second, that's 25.4 mm/s which would give us a step value of 26. Which would be encoded as `026`. The step value is used as a factor which divides the diagonal correction.

## Diagonal Corrections
Since there is a horizontal and vertical stepper motor, they will, if given the same step-ticks, go at diagonal with the same delay as an orthogonal move. However this is a problem, a step of 1 mil horizontal and 1 mil vertical is actually a step of not 1 mil, but `sqrt(2)` mils. If both steps are made we have travelled 1.4142... mils rather than 1 mil. This means since laser's cut depth is a product of the time spend firing a lasering a particular point, diagonals will travel further over the same time and thus natively cut less deeply.

The speed codes add in a factor to correct for this in the M1, M2, B1, and B2 boards. This value adds in an additional delay when moving in a diagonal move. This value is added on top of the orthogonal delay value denoted by the speedcode.

This diagonal correction is calculated with the equation `diagonal_correction = R * -m * period_in_ms / S` where `R` is the ratio constant used and `m` is the slope in the gearing equation and `period_in_ms` is the amount of delay in the orthogonal value and `S` is the step value.

### Examples

If we want a speed of 0.5 inches a second, on an M2 board. That's is 12.7 mm/s which inside the first gear. So we are going to use the first gearing equation. We need 500 ticks a second, since we are moving 500 mils / second, so 0.5kHz gives us 2ms delay between ticks. Our use a T value is 2 ms so we plug that into the first gearing equation `60416 - (12120 * T)` so `60416 - (12120 * 2)`, `60416 - 24240` or 36176.

In hex, `36174` equals 0x8D50 and 0x8D is 141 and 0x50 is 80 So the resulting speed code is `141080` we used gearing `1` so we'd encode `1` for gearing.

Since M2 boards use horizontal corrections, we have to calculate that.

We're going at 12.7 ms/s that'll give us a step value of 13 encoded as '013'.

We need to calculate the value of the diagonal correction so use the equation `diagonal_correction = R * -m * period_in_ms / S` which is `0.4142 * 12120 * 2 / 13` or `772.32369...` which we'll call `772` which is 0x0304 in hex, 0x03 is 3 and 0x04 is 4 so this gets encoded as 003004 giving us a final speed code of:
`CV1410801013003004`. 

The value I used as the constant to calculate the horizontal correction is `sqrt(2) - 1` which is how much longer a diagonal is from a orthogonal. This has been checked empirically to be the correct factor however the automatic amount in the chinese software uses a ratio of `0.261199033289`. I do not know why the Chinese software does that. However this functionality is, at present, implemented exactly as it is in the Chinese software to perfectly duplicate their values.