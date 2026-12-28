# Controleo3 Reflow Profiles - Improved for Small Ovens

Here you can find [Whizoo Controleo3](https://whizoo.com/) reflow profiles optimized for small ovens such as the ones suggested
in their [build guide](https://cdn.shopify.com/s/files/1/0597/9114/7215/files/Controleo_Reflow_Oven_Build_Guide_Rev_B.pdf).

The first important profile I dealt with is the one for lead-free Sn96/Ag3/Cu0.5 solder.  The new
profile provided here meets all of the important documented process parameters, and has been redesigned
to be readily modifiable to change those process parameters in a logical way.

## What is a "Small Oven"?

These "small ovens" are the Black & Decker TOxxxx series and typically have
* Top element ~600W
* Bottom element ~550W
* Boost element 400W resistive (added by Controleo conversion kit)
* Total power ~1550W (near max for a 15A 120VAC circuit)
* Internal volume ~10 liters
* Reflow area 200 x 260mm (8 x 10.5")

My test oven is exactly this with maximal insulation - every interior surface is completely covered with
Floor & Tunnel Guard 2 insulation and the window is completely covered with ReflectaGold tape.  I did this
by buying the Whizoo convection oven conversion kit and using the extra insulation material provided.

## Results from the Parameter Learning Cycle

* Power (duty cycle) to maintain 120˚C : 10%
* Temperature rise rate: 30˚C in 50 seconds (0.6˚C per second)
* Insulation rating: "As awesome as you are!" (i.e. the highest insulation score)

### Observed Rise Rates

Due to thermal inertia of the resistive heaters, the rise rate seen during major ramp-up phases starts
at only ~0.2˚C/sec but will later (after perhaps 1 minute) reach 0.8 - 1.1˚C / sec.

Even on an extended ramp I have not seen this oven exceed about 1.1˚C per second rise rate.

### Recommended Parameters for Reflow Soldering using Sn96/Ag3/Cu0.5 Lead-free Paste

See Fig. 1 of [this spec sheet from Avago Technologies app note 5558](https://docs.broadcom.com/doc/AV02-3737EN)

| Phase                               | Desired Value     | Purpose
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | volatization of solvents
| Thermal soak at 150 rising to 200˚C | 60 to 120 sec     | thermal equalizing of materials
| Time above liquidus (217˚C)         | 60-120 sec        | flux activation etc.
| Peak temperature                    | 255-260˚C         | not to exceed 260
| Ramp-down after reflow period ends  | 6˚C / sec max     | formation of soldered joint

* Total expected cycle time from start at 25˚C to dropping back below liquidus: about 5 mins

Other sources indicate the max rise rate from soak to peak should not exceed ~3˚C/sec.  Small ovens as 
defined here cannot even get close to this, so it is OK to run them at 100%.

## Why I made this Repo

I ran into trouble with the [default lead-free profile](originals/lead-free.txt).  Once every 8-10 runs the
reflow cycle would abort with "deviation exceeded" on the final ramp to 245C, and after passing the liquidus
temperature where the reflow had already begun.  That's bad because you now have improperly soldered board(s).
You can usually rescue the boards by running another successful reflow cycle, but now you've subjected your
boards to an extra cycle.

### Problems

The first problem that leaps out at you is that the recommended oven build uses all resistive metal elements,
but the build guide warns you near the top that ovens with these type of elements will have trouble following
profiles.  This is due to the high thermal inertia of the system, much of which is due to the slow response
of the system when power is first applied to the heating elements.

The consequence of the this inertia is that the ramps *never* reach the target temperature after the specified
time; instead they are always 20-30 seconds late.  This leads to deviation faults (deviation is evaluated when
allowed time expires) if the threshold is 20-25 degrees.
Even the very gentle soak ramp from 150-175C is always 20+ seconds late.

Another observation is that the self-tuning determines a
temperature rise rate that is only about 60% of the actual max rise rate of ~1.0˚C / second.  If the PID
constants (Kp, Kd, Ki) are set with respect to this value, they will be incorrect for both slow rises
and fast ones, which are the more common cases.
The documentation of the command language notes that the PID constants are conservative and favor undershoot
rather than overshoot, but the observed errors seem excessive.

[This file](docs/pid_tuning_inertia.md) gives the Gemini provided information on doing PID control with
high inertia systems.  It notes that pure PID intrinsically struggles with high inertia and that
architectural mitigations such as derivative-of-measurement, feed-forward, and clamping the integral term
when nearing the target are highly effective. 

There have been no updates to the Controleo3 firmware (github.com/engineertype/Controleo3) in 7 years.
It is clear from the above observations that the PID control logic is not sophisticated enough.
If I get to making my own version of the firmware, I will be looking into the PID math and logic very closely.

There are several forks of the firmware with worthwhile features.  Most of them only have one feature.
Each of these would make a good PR into a new composite firmware fork:
*     Add plaformio support: change file layout and add platformio.ini
*     Format code more consistently
*     Add screen-blanking timeout
*     Serial monitor output of progress thru phases
*     Add Home Automation output from Bake mode (requires hardware IO hookups inside the controller box)

Additional features could include:
*  Edit PID parameters (kP, Kd, Ki) on the setup screen
*  PID implementation improvements for inertia handling
*  Timer splits with 3-4 values kept on the screen (e.g. soak time, above-liquidus time, total cycle time)

I have not found any firmware forks that address PID implementation issues.

Increasing perforations in the build plate should help temperature balance top vs bottom.

### Best Practices

## Profile Improvements for Small Ovens

_NOTE: Do not use the small-oven profiles found here for high power reflow units!_. On more powerful ovens
it is not safe to use 100% power in the same way as we can for the small 15 amp ovens.

* Increased deviation tolerance to 35 degrees.  This should prevent aborts due to thermal lag and PID
  slow response while still catching serious situations like a dead element.
* Eliminated use of the PID ramp for boosting to peak; instead just turning on all the elements
  to a fixed duty cycle and using "wait until above 2xx" to throttle down when we get there.
* Added phases with boundaries at the liquidus temperature to aid timing.
* Adjusted the soak ramp parameters to make the soak phase actually take the desired amount of time.
* Eliminated bias commands as they confound the PID control more than they help.

Here are the results obtained for the lead-free Sn96/Ag3/Cu0.5 solder [profile](small-oven/leadfree_245_small.txt):

| Phase                               | Desired Value     | Profile Achieved Value
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | 140 sec (oven power limited, little consequence)
| Thermal soak at 150 rising to 200˚C | 60 to 120 sec     | 120 sec
| Time above liquidus (217˚C)         | 60-120 sec        | 80 sec
| Peak temperature                    | 260˚C +0 -5       | 255˚C
| Ramp-down after reflow period ends  | 6˚C / sec max     | 4˚C / sec max

## New Profiles

[cooldown_dinger](utility/cooldown_dinger.txt)

This simple profile just lets the oven cool off to below 50˚C and plays a tune at the end.  Helpful if you
cancel a reflow cycle and want a reminder when you can start a new one.