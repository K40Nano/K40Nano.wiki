
# Documentation

Contributions to this project in the future may require a certain amount of understanding of the formatting used. While the goal of this project is to make that understanding unneeded for the programmer or end user. Contributing to the core of the project or fixing a bug or misunderstanding or improving the code or porting it to another language, may require a more in depth understanding. I have documented the format here to the best of my understanding. 

The API requires mapping the permitted states and giving the user commands to get access those states. The API here is crafted to approximate the allowed states. 

# K40 Nano Board Operations

The K40 board connects via a USB wire.  It has an idVendor=0x1a86, and idProduct=0x5512. The device reads at address 0x82 and writes at address 0x2.

The written data is 34 bytes of data, 30 bytes of payload prepended with 0xA6 0x00 and postpended with 2 bytes 0x00 and the CRC code. 

The CRC is onewire CRC coded data across bytes [2-32).

A packet may also consist of just 0xA0 (`HELLO`). When this happens the read will return a particular response code.

* 206: `OK`. Everything is fine, we're ready.
* 238: `BUSY`. Cannot accept a packet just now.
* 207: `CRC_ERROR`. The CRC of that packet was wrong, and it was not processed.
* 236: `TASK_COMPLETE`. The 'F' command was sent and the stuff the K40 was doing has finished.
* 239: `POWER`. The board is just booting up or shutting off and doesn't have enough power.
* 204: `UNKNOWN_ERROR`. This can be produced by sending `FNSENSE` to the machine.

# LHYMICRO-GL Format

There are primarily two different modes for the Nano board: default and compact (可压缩). These modes share some of the same commands and states, but work in some fundamentally different ways.


## Default Mode
In default, we can set the speed, laser operation, and direction flags. We cannot unset the speed without a clear (unless there's an unknown command to clear speeds). All commands and states trigger at the end of of a block, this is in default, usually the command `N`. The final flagged state and magnitudes are executed. The X magnitude and Y magnitude are independent of each other and combine values at execution.

Note that in default mode, the last flagged direction gets the magnitude so `RzzzzL` assigns the 1024 mils (4 * 256) of distance to the `L` command (Top / -Y direction). Setting the laser `D` in default can leave the laser on without the head moving. Sending `IDS1P` will simply turn the laser on. Sending `IUS1P` will turn the laser off. The default state for the laser is off so `I@S1P` will also reset the states and turn the laser off, and clear the other states, like direction, speed, raster step. The commands in default are executed with `N`. It is best to execute anything remaining in a command state before switching modes or doing something that might object be weird if some left over magnitude is somewhere. Different directions also combine and trigger as a block, so `RzzTzzN` is a diagonal move. All moves in default-mode are performed at full speed.

## Compact
Switching to compact mode uses `S1E`. Switching into and out of this mode can be used to reset the lasers states (it will always be turned off). Compact mode will always utilize the speed value and step values set with `V` and `G`. Within compact the permitted commands are `D`,`U`,`L`,`R`,`T`,`B`,`M`,`F`,`@` anything else will likely cause the mode to stop and often can result in non-understood behaviors. When you exiting compact mode with `S1E` we usually end with a mode exit command (`F` or `@`) and that command will be relevant only after doing command `SE` in default mode the `N` command exits the mode and `SE` sends the commands. If we ended compact with a `F` command, then the state will become locked until the queue finishes and querying the device returns a `TASK_COMPLETE` signal. If we send a `@` command then we are reset and must set our desired modes again. These changes only apply after calling `SE`. Since these are taken together we usually end a mode with `@NSE` or `FNSE`. Simply exiting compact mode requires an `N` command. This will allow you to change the value of G or V (step and velocity), but you cannot unset a `C` which will override the `G` and changes the behaviors. So if we are expecting to use a different speed, or are unsure, we should just reset or finish.

Within compact mode, every command is executed as soon as it's sent. So D turns the laser on. Rzz moves +Y zz (512 mils) immediately. To perform a diagonal, the M command is added (in default_mode `M` does the same as no command, causing the momentum to be assigned to the default `R` (+Y) and executed). In compact, diagonal M is the in the last x direction set and last y direction set. So `RRLTB` is LB and goes (+x,-y). It is customary to assign these values just before `S1E` initialing the compact made. So usually we enter compact mode with `NRBS1E` this sets the initial states to RB.

### Harmonic Steps

While we can set the values within the compact mode block, this is problematic with regards to the `G` command, with raster-step harmonic motions. When we set our modes, The harmonic motion `G` trigger on sign change within compact mode. So, if we change modes within the compact block, it can trigger a harmonic step. So these mode changes are done outside compact blocks initially.

The `G` setting operates only within compact mode and triggers a step between 0-63 mills, which is set during default mode. It can be set again without harm. But, the `C` setting causes `G` to become void and there's no way to unset C without calling reset `@`. The `G` parameter triggers when we switch directional modes. So if we're going `B` (+X) and trigger a `T` command (-X). The step is triggered. If we gave a magnitude during this step, the distance applied to the step, and it is performed diagonally like an M command with that particular distance. If we wish to just make the given step set by the `G` we should always change direction flags without a distance. Also during the steps the laser state is always set to off. It has an implicit `U` command. The harmonic motion usually requires us to go B(somedistance)TD(somedistance)BD(somedistance)... this will cause us to go +X, then the switch to `T` from state `B` will cause a step, moving us in the currently set Y direction (`R` or `L`). Let's say the Y direction is R(+Y) and step distance is 10 `G010`), the state switch from 'B' to 'T' will step us +Y by 10 and turning off the laser. Then we turn the laser back on 'D' and go the somedistance -X (`T`) back. Then state change from `T` to `B` will move +Y by 10 again and turn the laser off, we turn it back on and repeat. This will cause the K40 to have parallel horizontal lines 10 mils apart.

The step is the same in each direction, so if we do an `L` or `R` commands to change the vertical we will invoke the step operations (moving in the X direction, and turning off the laser) when we change the Y-direction currently set in `G` mode. This means we should be careful to set all the desired modes before entering the `S1E` Compact mode as we cannot change them with impunity within compact mode while steps are set. If `C` is set, the value of `G` is ignored and the direction state changes. 


### Distance Magnitude
The distance magnitude can be a 3 digit number below 256, `|`, with `z` being a slightly special case of being +256 rather than +26 (`a`=1, `b`=2, etc). 

## Commands

Calling `S1P` triggers instant execution ignoring any commands that occur after that. This kind of suffix is usually used for 1 off commands like move right `IR<distance>S1P` After the P, rest of commands in the packet don't matter unless there is another P. Whenever there are two P commands in the same packet the device rehomes. Unless the second `P` command was flushed out with an `I` command. `IPP` will rehome the device, but `PIP` will not. If the `P` commands are in different packets they won't cause a rehome. `S2P` works like `S1P` but unlocks the rail so that it move more freely.

* `I`: Deletes the buffer. Any commands currently in the stack are deleted. This includes all commands preceding the I within the same packet. This does not reset any modes. Turning the laser on with IDS1P then sending any additional I commands does not turn the laser off.
* `R`,`L`: +Y, -Y direction flags. Set the direction flags for execution of the directional magnitude.
* `B`,`T`: +X, -X direction flags. Set the direction flags for execution of the directional magnitude.
* `M`: In compact mode, performs a 45° move in the direction of the last set direction flags. (Does nothing in default, R (+Y) gets the magnitude, doing `L<distance>T<distance>N` in default will do an angle in that mode)
* `D`,`U`: Laser On and Laser Off. Can be done in default or compact. Leaving or entering compact mode turns the laser off. When a step is invoked within compact, the laser is also disabled.
* `C`,`G`: Cut, Raster_Step. Can be set in default mode (in any order at any point in default), by C overrides the G value and prevents any steps from happening.
* `V`: Speedcode. Differs a bit by controller board, making some EGV files generally less compatible with each other as they are board dependent.
* `@`: Resets modes. Set all the set modes to the default values. Behaves strangely in default mode. Usually this is invoked while in compact mode, calling `@` which resets, then `N` which exits compact mode, then `SE` which sends the resets.
* `F`: Finishes. Behaves strangely in default. In compact, requires we exit `N` then call `SE` to take effect. Then the device waits until task is complete then signals the `TASK_COMPLETE` flag.
* `N`: Executes in default mode, in compact mode, causes the mode to end. We can then issue rapid moves and return to compact mode with `S1E`. We could override the speed(`V`) or `G` value, but cannot unset the `C` without a reset and additional `C` can modify the speed setting.
* `S1E`: Triggers Compact Mode.
* `S1P`: Executes command, ignores rest of packet. Locks rail.
* `S2P`: works like S1P but does not lock the rail.
* `PP`: If within the same packet, causes the device to rehome and all states are defaulted.
* `S2E`: Goes weird, but sometimes returns the device just to the left (might be rehomed device with an unlocked rail).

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

The calculated gearing equations where T is the millisecond delay between ticks, for various boards and speeds are as follows, with zero points in mm/s:

* A, B, B1
    * 0: 64752 - (T * 2000), 0.78453175191499876451692611811218
    * 1: 64752 - (T * 2000), 0.78453175191499876451692611811218
    * 2: 64752 - (T * 2000), 0.78453175191499876451692611811218
    * 3: 64640 - (T * 2000), 0.78589108910891089108910891089109
    * 4: 64512 - (T * 2000), 0.7874503968253968253968253968254
* B2:
    * 0: 64752 - (T * 2020), 0.7923770694341487521620953792933
    * 1: 64752 - (T * 24240), 9.5085248332097850259451445515196
    * 2: 64752 - (T * 24240), 9.5085248332097850259451445515196
    * 3: 64640 - (T * 24240), 9.525
    * 4: 64512 - (T * 24240), 9.5438988095238095238095238095238
* M:
    * 0: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 1: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 2: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 3: 59904 - (T * 12120), 5.1390224358974358974358974358974
    * 4: 59392 - (T * 12120), 5.1833243534482758620689655172414
* M1:
    * 0: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 1: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 2: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 3: 59904 - (T * 12120), 5.1390224358974358974358974358974
    * 4: 59392 - (T * 12120), 5.1833243534482758620689655172414
* M2:
    * 0: 65528 - (T * 1010), 0.39149676474178976925894274203394
    * 1: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 2: 60416 - (T * 12120), 5.0954713983050847457627118644068
    * 3: 59904 - (T * 12120), 5.1390224358974358974358974358974
    * 4: 59392 - (T * 12120), 5.1833243534482758620689655172414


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
* M2: [0 - 7)

The B2 board is actually not valid between [7 - 9.50853] as using the first equation there causes negative values.

The M and M1 boards do not have suffix-C notation and simply go negative below a certain point. In both cases it should be 5.0955mm/s.
* M: [0 - 6)
* M1: [0 - 6) or with raster [0 - 7)

The values for A, B, and B1 have a slope of 2000 and that can properly denote low values correctly and does not appear to use the C notation. The minimum value permitted with those values is 30Hz which is stated in an FAQ by the Chinese manufacturer to be the minimum allowed speed about 0.76 mm/s.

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

### Known Errors
There are several known errors from the Chinese software which are duplicated in this description and in the K40Nano API. There is not a consensus as to whether these should be or how they could be corrected.

* The diagonal correction value constant ratio of `0.2611990` is wrong. `0.41421356` (sqrt(1)-1) is correct.

* Some speedcode values produced by Chinese software are negative. The boards cannot and does not validly permit negative values. The negative values produced by the chinese software are 24 bit numbers in the upper bits of the ascii string. This API copies this known flawed functionality. However the control boards do not accept these values.

* The value calculated for B2 at a speed of 9mm/s uses the equation `64752 - (T * 24240)`. `9mm/s` is `0.35433 in/s` (mm/25.4), thus we get a T value `(1/speed)` of `2.8222...` which gives us `64752 - 68410.667` which is negative. The calculated value in the Chinese software for a B2 board at `9mm/s` is invalid. This produces a speedcode `CV167772011821010006250` which is wrong. However a value of `2mm/s` for a B2 board produces a valid value with suffix-C notation. The B2 numbers become invalid after the end of suffix-C at `7mm/s` until the first gear equation becomes valid at `9.50853mm/s`. Extending the C notation above that limit may fix that problem. 

* M and M1 boards do not have suffix-C notation (or no examples are produced by the chinese software) and the value zeroes out at 5.0955mm/s. So speed below this are not permitted, without becoming negative (which aren't allowed).

* The codes produced when using `G` harmonic movement at very low speeds where suffix-C notation would also be required are not permitted. As such, if it needs to use the suffix-C slope, without the suffix, the code is in error. This will result in significantly faster speeds than are actually than are requested.