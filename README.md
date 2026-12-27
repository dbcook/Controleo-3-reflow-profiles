# Controleo3 Reflow Profiles - Improved for Small Ovens

Here you can find Controleo3 reflow profiles optimized for small ovens such as the ones suggested
in their [build guide](https://cdn.shopify.com/s/files/1/0597/9114/7215/files/Controleo_Reflow_Oven_Build_Guide_Rev_B.pdf).

These ovens are the Black & Decker TOxxxx series and typically have
* Top element ~600W
* Bottom element ~550W
* Boost element 400W resistive (added by Controleo conversion kit)
* Total power ~1550W (near max for a 15A 120VAC circuit)
* Internal volume ~10 liters
* Reflow area 200 x 260mm (8 x 10.5")

My test oven is exactly this with maximal insulation - every interior surface is completely covered with
Floor & Tunnel Guard 2 insulation and the window is completely covered with ReflectaGold tape.  I did this
by buying a convection oven conversion kit and using the extra insulation material provided.

## Results from the Parameter Learning Cycle

* Power (duty cycle) to maintain 120˚C : 10%
* Temperature rise rate: 30˚C in 50 seconds (0.6˚C per second)
* Insulation rating: "As awesome as you are!" (i.e. the highest insulation score)

### Observed Rise Rates

Due to thermal inertia of the resistive heaters, the rise rate seen during major ramp-up phases starts
at only ~0.2˚C/sec but will later (after perhaps 1 minute) reach 0.8 - 0.9˚C / sec.

Even on an extended ramp I have not seen this oven exceed about 1.0˚C per second rise rate.

### Recommended Parameters for Reflow Soldering using Sn96/Ag3/Cu0.5 Lead-free Paste

See Fig. 1 of [this spec sheet from Avago Technologies app note 5558](https://docs.broadcom.com/doc/AV02-3737EN)

| Phase                               | Duration/Rate     | Purpose
| ----                                | ----              | ----
| Pre-heat time to 150˚C              | ~80 sec           | volatization of solvents
| Thermal soak at 150 rising to 200˚C | 60 to 120 sec     | thermal equalizing of materials
| Time above liquidus (217˚C)         | 60-120 sec        | flux activation etc.
| Peak temperature                    | 255-260˚C         | not to exceed 260
| Ramp-down after reflow period ends  | 6˚C / sec max     | formation of soldered joint

* Total cycle time to dropping back below liquidus: about 5 mins

Other sources indicate the max rise rate from soak to peak should not exceed ~3˚C/sec.

## Why I made this Repo

I ran into some trouble with the [default lead-free profile](originals/lead-free.txt).  Once every 8-10 runs the
reflow cycle would abort with "deviation exceeded" on the final ramp to 245C, and after passing the liquidus
temperature where the reflow had already begun.  That's bad because you now have improperly soldered board(s).
You can usually rescue the boards by running another successful reflow cycle, but now you've subjected your
boards to an extra cycle.

### Problems

The first problem that leaps out at you is that the recommended oven build uses all resistive metal elements,
but the build guide notes near the top that ovens with these type of elements will have trouble following
profiles.  This is due to the high thermal inertia of the system, much of which is due to the slow response
of the heating elements when power is applied.

Another consistently seen problem is that the ramps *never* reach the target temperature after the specified
time; instead they are always 20-30 seconds late.  This leads to deviation faults (deviation is evaluated when
allowed time expires) if the threshold is 20-25 degrees.  The documentation of the command language notes
that the PID constants are conservative and favor undershoot rather than overshoot, but this seems excessive.

Even the very gentle soak ramp from 150-175C is always 20+ seconds late.

### Best Practices

[This file](docs/pid_tuning_inertia.md) gives the Gemini provided information on doing PID control with
high inertia systems.  It notes that pure PID intrinsically struggles with high inertia and that
architectural mitigations such as derivative-of-measurement and clamping the integral term when nearing
the target are highly effective.