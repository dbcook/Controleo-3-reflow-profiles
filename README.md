# Controleo3 Reflow Profiles - Improved for Small Ovens

Here you can find [Whizoo Controleo3](https://whizoo.com/) reflow profiles optimized for small ovens such as the ones suggested
in their [build guide](https://cdn.shopify.com/s/files/1/0597/9114/7215/files/Controleo_Reflow_Oven_Build_Guide_Rev_B.pdf).

The first important profile I dealt with is the one for lead-free Sn96/Ag3/Cu0.5 solder.  The new
profile provided here meets all of the important documented process parameters, and has been redesigned
to be readily modifiable to change those process parameters in a logical way.

## Using These Profiles

_NOTE: Do not use the small-oven profiles found here for high power reflow units!_. On more powerful ovens
it is not safe to use 100% power in the same way as we can for the small 15 amp ovens.

### Background on Controleo3 Profile Management

Profiles are pure text files with a `.txt` extension, and are stored on the Controleo3 in flash.
Up to 28 of them can be stored in the firmware.
You can add different profiles by loading from an
SD card; the card is _only_ read when you choose "Read SD Card" from the Profiles | Choose Profile screen.
The SD card is not otherwise used by the firmware.

The file extension of profiles must be `.txt` and the first line of the file has to be `Controleo3 Profile`.
The Controleo3 firmware locates all files anywhere on the SD card meeting those requirements
and indexes them according to the `Name` parameter inside the file.
The filename of the profile and its location in the folder structure of the SD card are irrelevant.

If you read a profile with the same `Name` as one that's already in the flash, the firmware replaces
the existing one with the new one from the SD card.  There are circumstances in which this will not
happen, so if you want to make sure that your new profile has been loaded, you should change the name
when revising the profile, and delete the old one from flash.

When preparing SD cards on a Mac, there are some serious pitfalls.
* You *must* remove the `.Trashes` folder before ejecting the SD card. The trash folder can be full of
.txt files that will mess up the loading of the SD card by the firmware.  The Controleo firmware
doesn't know to not read the .Trashes folder (and I consider that a serious bug).  In particular, if you have
a file on the card along with a file of the same Name in the trash, neither one will get loaded.
Likewise the .Trashes can hold zombie profiles that keep coming back even though they're nowhere
to be seen in the regular filesystem.
* The Mac .Trashes folder on the SD card cannot easily be seen or manipulated directly from the Finder.
The Trash icon in the Finder shows the contents of all .Trashes folders on all volumes in the system.
You need to use a terminal (I suggest iTerm)
```
cd /Volumes/CONTROLEO       # or whatever you named it
rm -rf .Trashes             # nuke it
cd                          # SD card can't be ejected while a terminal points at it
```


### Procedure

1. Copy the desired profiles from `small-oven/` and/or `utility-profiles/` to a FAT32-formatted SD card.
   You can copy the entire folders if you want all of the profiles.
1. If on Mac, use a terminal to delete the `.Trashes` folder from the SD card before ejecting it.
1. On the Controleo3 UI, erase any profiles that you are replacing.
1. Insert the SD card into the side of the Controleo3.
1. On the touchscreen, do Profiles | Choose Profile | Read SD Card and wait for it to finish.
1. The new profile names should appear in the UI list.
1. After the read operation is done, you can remove the SD card.

## Contributing

Please report problems by opening an issue in this repo.  If you have a solution or suggested change
and are familiar with GitHub operations, please open a PR with the fix.

## What is a "Small Oven"?

"Small ovens" are consumer toaster ovens represented by the Black & Decker TOxxxx series discussed in the Build Guide.
The typical characteristics are:
* Top element ~600W
* Bottom element ~550W
* Boost element 400W resistive (added by Controleo conversion kit)
* Total power with the boost element added ~1550W (near max for a 15A 120VAC circuit)
* Internal volume ~10 liters
* Reflow area 200 x 260mm (8 x 10.5")

My test oven is exactly this with maximal insulation - every interior surface is completely covered with
Floor & Tunnel Guard 2 insulation and the window is completely covered with ReflectaGold tape.  I did this
by buying the Whizoo convection oven conversion kit and using the extra insulation material provided.

My profiles should work well on any consumer toaster oven designed for a 15A circuit, which basically
means any USA market home toaster oven.  Ovens designed for 20A or 30A circuits are extremely uncommon
because very few kitchens have available outlets with that capacity.  All 15A ovens have about the same
power and rise rates, which means that the parameters I found for max rise rate, PID ramp lateness and full-power
overshoot should all be comparable across nearly all non-convection home toaster ovens.

### Results from the Parameter Learning Cycle for a Small Oven

* Power (duty cycle) to maintain 120˚C : 10%
* Temperature rise rate: 30˚C in 50 seconds (0.6˚C per second)
* Insulation rating: "As awesome as you are!" (i.e. the highest insulation score)

### Observed Small-Oven Rise Rates

Due to thermal inertia of the resistive heaters, the rise rate seen during major ramp-up phases starts
at only ~0.2˚C/sec but will later (after about 50 seconds) reach about 1.7˚C / sec when the maximum
duty cycle is 100/100/90.

The rate accelerates gradually as resistive elements heat up.  It's about 1.0˚C / sec after 30 seconds
and takes about 50 seconds to reach 1.7˚C per second.

## Process Parameters and Objectives

### Recommended Parameters for Reflow Soldering using Sn96/Ag3/Cu0.5 Lead-free Paste

See Fig. 1 of [this spec sheet from Avago Technologies app note 5558](https://docs.broadcom.com/doc/AV02-3737EN)

See also the JLCPCB [Reflow Soldering Profile Optimization Guide](https://jlcpcb.com/blog/reflow-soldering-profile-explained)

| Phase                               | Desired Value     | Purpose
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | volatization of solvents
| Thermal soak at 150 rising to 175˚C | 60 to 120 sec     | thermal equalizing of materials
| Time above liquidus (217˚C)         | 60-120 sec        | flux activation etc.
| Peak temperature                    | 255-260˚C         | not to exceed 260
| Ramp-down after reflow period ends  | 4˚C / sec max     | formation of soldered joint

* Total expected cycle time from start at 25˚C to dropping back below liquidus: about 5 mins

Other sources indicate the max rise rate from soak to peak should not exceed ~3˚C/sec.  Small ovens as 
defined here cannot even get close to this, so it is OK (necessary really, see below) to run them at 100%.

### Recommended Parameters for Reflow Soldering using Leaded Sn63/Pb37 Paste

The liquidus temperature is 183˚C for regular 63/37 paste.

| Phase                               | Desired Value      | Purpose
| ----                                | ----               | ----
| Pre-heat time to 150˚C              | ~80 sec            | volatization of solvents
| Thermal soak at 150˚C (end at 165)  | 60 to 120 sec      | thermal equalizing of materials
| Time above liquidus (183˚C)         | 30-90 sec          | flux activation etc.
| Peak temperature                    | 210-225˚C          | less critical because more margin
| Ramp-down after reflow period ends  | 4˚C/sec            | formation of soldered joint

### Rise Rate vs Minimum Time Above Liquidus Temperature for Lead-Free Paste

The rise rate is important to the defined process because the speed of the rise determines the
lower bound for time above liquidus.  With a rise rate of 1˚C/sec, it takes 40 seconds to go from
liquidus (217˚C) up to the desired peak of 257˚C, and with a post-peak decline of 4˚C/sec it
takes another 10 seconds to get back down below liquidus, making the _minimum_ achievable
time above liquidus to be 50 seconds. Some process guides recommend as little as 45 seconds for
time above liquidus, so 1˚C/sec rise is really the _minimum viable rise rate_ if you want to have
a fully adjustable process with respect to time above liquidus.  The small ovens will get up to
a 1.7˚C / second rise rate on a long full-power period, but with an overshoot of 12-18 degrees
that must be accounted for.

### Process Objectives for the Profiles

* Thermal soak time accurately controllable from 60 to 120 seconds
* Thermal soak time in-range can be measured (i.e. have "wait until" thresholds at bottom and top of range)
* Time above liquidus can be controlled from 40 sec (leaded) / 50 sec (lead-free) up to 120 sec
* Time above liquidus can be measured ("wait until" thresholds are used)
* Peak temperature target can be hit +/- 3˚C

## Why I made this Repo

I ran into trouble with the [default lead-free profile](originals/lead-free.txt).  Once every 8-10 runs the
reflow cycle would abort with "deviation exceeded" on the final ramp to 245C, and after passing the liquidus
temperature where the reflow had already begun.  That's bad because you now have improperly soldered board(s).
You can usually rescue the boards by running another successful reflow cycle, but now you've subjected your
boards to an extra cycle.

Detailed monitoring of the reflow cycles showed a number of issues that make it hard to hit your
process control objectives and difficult to make predictable adjustments.

### Problems

Overall the soak time, time above liquidus (TAL), and peak temperature are poorly controlled and can only
be adjusted by trial and error.  In addition, the rise rate is needlessly limited by the PID implementation.

The first problem that leaps out at you is that the recommended oven build uses all resistive metal elements,
but the build guide warns you near the top that ovens with these type of elements will have trouble following
profiles.  This is due to the high thermal inertia of the system, much of which is due to the slow response
of the system when power is first applied to the heating elements.

The consequence of the this inertia is that the PID ramps *never* reach the target temperature after the specified
time; instead they are always 20-30 seconds late.  This leads to deviation faults (deviation is evaluated when
allowed time expires) if the threshold is 20-25 degrees.
Even the very gentle soak ramp from 150-175C is always 20+ seconds late.

Another observation is that the self-tuning determines a
temperature rise rate that is only about 30% of the actual max rise rate of ~1.7˚C / second.  If the PID
constants (Kp, Kd, Ki) are set with respect to this value, they will be incorrect for both slow rises
and fast ones, which are the more common cases.
The documentation of the command language notes that the PID constants are conservative and favor undershoot
rather than overshoot, but the observed errors seem excessive.

A third observation is that the PID control "lets off the gas" long before the target temperature is
reached, causing the elapsed rise time to be substantially longer than necessary.  This directly interferes
with the desire to support having the time above liquidus on the shorter end of the useful range.

[This file](docs/pid_tuning_inertia.md) gives a Gemini summary (captured December 2026) on doing PID control for
high inertia systems.  It notes that pure PID intrinsically struggles with high inertia and that
architectural mitigations such as derivative-of-measurement, feed-forward, and clamping the integral term
when nearing the target can be effective. 

There have been no updates to the [Controleo3 firmware](github.com/engineertype/Controleo3) in 7 years.
It is clear from the above observations that the PID control logic is not sophisticated enough.
If I get to making my own version of the firmware, I will be looking closely into the PID math and logic.

### Related Firmware Features

New firmware features that could benefit profile analysis and monitoring:
*  Edit PID parameters (kP, Kd, Ki) on the setup screen
*  PID implementation improvements for inertia handling
*  Timer splits with 3-4 values kept on the screen (e.g. soak time, above-liquidus time, total cycle time)

There are several forks of the firmware with worthwhile features.  Most of them only have one feature,
and thus far I have not found any forks that address PID implementation issues.

These non-PID related features from various forks would each make a good PR into a new composite firmware fork:
*     Add plaformio support: change file layout and add platformio.ini
*     Serial monitor output of progress thru phases
*     Format code more consistently
*     Add screen-blanking timeout
*     Add Home Automation output from Bake mode (requires IO hookups in the controller box)

## Profile Improvements for Small Ovens

Here are the things I changed in the profile design to help address the problems identified above.

* Increased deviation tolerance to 35 degrees.  This should prevent aborts due to thermal lag and PID
  slow response while still catching serious situations like a dead element.
* Eliminated use of the PID ramp for boosting to peak; instead just turning on all the elements
  to a fixed duty cycle and using "wait until above xxxC" to throttle down when we get there.
  Data point: on a 70C rise at full power the overshoot is 15-17 degrees beyond the "wait until" value.
* Added phases with boundaries at the liquidus temperature to aid timing.
* Adjusted the soak ramp parameters to make the soak phase actually take the desired amount of time.
* Eliminated bias commands as they confound the PID control more than they help.

### Lead-Free Paste

Here are the results obtained for the lead-free Sn96/Ag3/Cu0.5 solder [profile](small-oven/leadfree_245_small.txt):

| Phase                               | Desired Value     | Profile Achieved Value
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | 120 sec (oven power limited, little consequence)
| Thermal soak at 150 rising to 175˚C | 60 to 120 sec     | 120 sec
| Time above liquidus (217˚C)         | 60-120 sec        | 80 sec
| Peak temperature                    | 260˚C +0 -5       | 255˚C
| Ramp-down after reflow period ends  | 4˚C / sec max     | 4˚C / sec max (fully open door)

### Leaded Paste

Here are the results obtained for the leaded Sn63/Pb37 solder [profile](small-oven/leaded_TAL_60_small.txt):

| Phase                               | Desired Value     | Profile Achieved Value
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | 120 sec (oven power limited, little consequence)
| Thermal soak at 145˚C               | 60 to 120 sec     | 100 sec
| Time above liquidus (217˚C)         | 60-120 sec        | 67 sec
| Peak temperature                    | 260˚C +0 -5       | 253˚C
| Ramp-down after reflow period ends  | 4˚C / sec max     | 2˚C (servo ajar) / 4˚C / sec (fully open door)

## New Profiles Created

[cooldown_dinger](utility/cooldown_dinger.txt)

This simple profile just lets the oven cool off to below 50˚C and plays a tune at the end.  Helpful if you
cancel a reflow cycle and want a reminder when you can start a new one.