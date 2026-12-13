# Motor parameters and calibration

Calibration teaches the driver its motor. It:

- checks the magnet and the supply;
- takes the motor's resistance, inductance and pole pairs from you;
- computes the current loop gains;
- spins the motor in open loop to learn the direction of the wiring;
- finds the angle offset between the encoder and the motor's electrical zero;
- measures the motor constants Kt, KV and the flux linkage.

More runs then follow by themselves: the [encoder table and the anti-cogging](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/anti-cogging/) from firmware 109, and
a [check of the angle offset](#the-offset-check) between them from 111. Then the driver saves everything. It runs once
per motor; the result is kept by saving.

!!! danger "The motor turns"
    Calibration spins the motor in both directions, fast at times. Fix the motor to the bench and take everything
    off the shaft.

!!! warning "Leave the cables alone until it has saved"
    Do not unplug the UART adapter, or any other cable, while a calibration runs: pulled under current, the UART
    cable can destroy the microcontroller ([Safety](https://docs.source-robotics.com/STEPFOC-docs/112/02-safety/)). Wait until the whole run has finished and
    saved, two to three minutes after `#Cal`, then switch the supply off before you unplug anything.

!!! tip "Supply voltage"
    Calibrate at 24 V. From firmware 109 KV and Kt no longer depend on the supply or on `#Vlim`: the spins that
    measure them run at their own 6 V limit, and yours is put back afterwards.

## 1. Check the stored settings 

If the board has only its bootloader, [flash the STEPFOC application](https://docs.source-robotics.com/STEPFOC-docs/112/07-firmware/update/) first.
At first boot this firmware initializes blank motor settings. On a new board with blank EEPROM, go straight to
the motor parameters below, then calibrate.

Flashing an application preserves the separate EEPROM. If the driver ran another motor, its settings and
compensation tables may still be present. Before discarding that setup, note the hardware version and batch date from
`#Info`. Use the board label or provisioning record for its serial number. Send `#Default` before applying the new preset.
Also use this procedure if old motor settings are implausible, such as a negative pole-pair count.

=== "Motor GUI"
    For a deliberate reset, connect over UART. In **Calibration**, click **#Default** and confirm.

=== "Terminal"
    ```
    #Default
    ```

This also resets the serial number, hardware version and batch date stored in the EEPROM, and clears an
encoder table and an anti-cogging set from another motor; note the hardware version and batch date `#Info`
prints if you need them. From firmware 109 the CAN node ID is kept. [Saving the configuration](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/saving/) says
what else it does.

## 2. Enter the motor parameters

STEPFOC does not measure the resistance and inductance of a stepper (the Spectral Micro does for a BLDC); you
enter them from the motor's datasheet, as the values of **one coil**, and the pole pairs. Calibration fails on a
value left at 0, and accepts only 50, 75, 100 or 125 pole pairs.

!!! tip "We recommend a Motor GUI preset"
    In Motor GUI's **Presets** tab, a preset enters these values for you, with safe limits and gains. For a Source
    Robotics product, pick its preset. For any other stepper, pick *Generic motor* and type the pole pairs, the
    resistance and the inductance from the datasheet: the preset writes them with a low current limit and soft
    loops, so the motor calibrates safely. More: [Motor GUI](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/motor-gui/).

=== "Motor GUI"
    In the motor settings enter *Pole pairs* (50 for a 1.8° motor, 75 for 1.2°, 100 for 0.9°, 125 for 0.72°),
    *Resistance* in ohms and *Inductance* in henries, and apply them.

=== "Terminal"
    ```
    #PP 50          1.8° stepper: 50; 1.2°: 75; 0.9°: 100; 0.72°: 125
    #R 1.1          phase resistance in ohms
    #L 0.0026       phase inductance in henries (2.6 mH)
    ```

=== "CAN"
    Parameters 78 (pole pairs), 76 (resistance in mΩ) and 77 (inductance in µH) hold the same values, for a
    host that sets a drive up over the bus: Send_Parameter(78, 50), Send_Parameter(76, 1100),
    Send_Parameter(77, 2600). From firmware 111 the calibration runs over the bus too:
    [Calibrating over CAN](#calibrating-over-can).

![The three values on a typical datasheet, here for the 17HS16-2004S1: 1.8°, 1.1 Ω, 2.6 mH.](https://docs.source-robotics.com/STEPFOC-docs/112/assets/Motor_specs.webp){ width="900" }

Calibration computes the current loop gains from R, L and the current loop bandwidth, 160 Hz by default:
Kp = ω·L and Ki = ω·R, with ω = 2π × the bandwidth.

The firmware keeps Ki per control loop, so `Ki_iq` in the
log is about ω·R × 160 µs. Leave the bandwidth for now;
[Current limit and loop tuning](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/tuning/) comes back to it. (Firmware 108 and older divided both gains by 7,
which gave a loop of about 70 Hz.)

## 3. Run it

=== "Motor GUI"
    Over the serial adapter, start the calibration. The driver enters *Calibration mode* and the GUI shows its log
    step by step; when it finishes, the phase order and direction, Kt, KV and the flux linkage it found appear in the
    settings.

    Over the CANvas adapter, from firmware 111: [Calibrating over CAN](#calibrating-over-can).

=== "Terminal"
    ```
    #Cal
    ```

=== "CAN"
    From firmware 111. The motor spins, and over the bus there is no log: read
    [Calibrating over CAN](#calibrating-over-can) first.

The LED flashes fast while the routine runs, and the driver prints each step as it goes:

```
----------------
Calibration mode
----------------
Pole pair test: Passed
Magnet test: Passed
Vbus test: Passed
Resistance = 1.100000Ohm
Inductance = 0.002600H
Kp_iq = ...
Ki_iq = ...
Open loop direction: good
Calibrating angle offset... stage 1/13, sweep point 0
...
Angle offset is: ...
Alignment check: ... ticks/s, flipped ..., offsets ... / ...
Phase order is good!
KV is: ...
Kt is: ...
KV runs: ... ... ... ... (same direction within ... %)
Flux linkage is: ...
----------------
Calibration success!
Next, by itself: the encoder table, the offset check, then anti-cogging (a minute or two; keep the shaft free). Everything is saved when they finish (#Encal state, #Cogcal state)
Going to idle!
----------------
```

`#Calonly` runs the same calibration and nothing after it; it ends with `Save config with #Save` instead.

From firmware 110 `#Estop` or `#Close` stops a running calibration; `#Idle` does not. It ends as a failed
calibration (`Calibration failed!`): the motor is released, and the driver is not calibrated until it calibrates
again. After `#Estop`, send `#Clear` first.

On firmware 109 a reset (`#Reset`) was the only clean way over UART: `#Close` switched the mode under the running
calibration and left it half done.

What the steps are:

| Step | What happens | Fails with |
|---|---|---|
| Pole pair test | the entered pole pairs are one of 50, 75, 100, 125 | `Pole pair test: Failed` and the list of values |
| Magnet test | the encoder sees enough field: a magnet is there and close enough. The test says nothing about centring, the gap or the glue | `Magnet test: Failed`: magnet missing, too far, or axially magnetised |
| Vbus test | the supply is within limits | `Vbus test: Failed` |
| Resistance, inductance | the entered values are not 0; they are printed back and Kp_iq, Ki_iq computed from them and the bandwidth | `Resistance test: Failed` / `Inductance test: Failed`, with `Please enter your stepper resistance by using #R command` |
| Open loop | the motor is stepped open loop at a fixed 5000 mV. The direction the encoder saw is remembered, so a reversed coil is compensated from here on | nothing in this firmware: the step always reports `good`, and a motor that did not turn fails the next step |
| Angle offset | a short spin checks that the motor turns (two tries, 90 electrical degrees apart); then the field locks the rotor and a sweep finds the offset at which both directions turn alike. It prints `Calibrating angle offset...` with its progress every half second | `Phase order is wrong!` / `Switch motor phases and try again!`: the motor did not turn on either try. A line `Spin-confirm delta: … ticks (need > 8192), Vbus: … mV` says how far it turned and at what voltage. When the lock or the check after it fails instead, `Angle alignment gave up:` names the reason (`it timed out`, `the rotor did not turn under current` or `the rotor turned the wrong way, also after flipping`), followed by `Check speed … ticks/s (need > 1000), flipped …, offsets … rad` and `Try again; if it repeats, check the motor, its wiring and that the shaft is free` |
| Kt, KV, flux linkage | four spins from standstill at 500 mA, about a second each and alternately forward and back, at a 6 V limit; KV is the mean speed per volt, Kt follows as 8.27 ÷ KV and the flux linkage from Kt. `KV runs:` in the log shows all four and how far they agree | nothing: `KV runs differ by more than 5 %: calibrate again, and check that the shaft is free` is a warning, and the calibration still succeeds |

A whole run takes up to about a minute, most of it in the angle-offset search. When a step fails, the log ends
with `Calibration failed!`, the driver goes to idle, the motor counts as not calibrated and the LED stays on
steadily. Nothing is saved; fix the cause and run `#Cal` again.

!!! note "The 'Switch motor phases' message"
    It is left over from firmware 103, which needed the coils wired a particular way. Since firmware 105 the
    wiring is detected and compensated, so `Phase order is wrong!` / `Switch motor phases and try again!` means the
    motor did not turn or did not respond: a coil not connected or shorted, a supply too weak, or a magnet that
    slips. Swapping wires does not fix it. (`Open loop: Failed` with the same advice cannot appear in this
    release.)

!!! note "The measured values are estimates"
    KV, Kt and the flux linkage come from one short spin and differ a little from one run to the next, more on
    motors with uneven windings. For the loops this does not matter; for a torque estimate in newton-metres,
    measure Kt yourself.

## What follows the calibration

Half a second after `Calibration success!` of a `#Cal` the driver starts more runs on its own:

1. the **encoder table**, about 20 s;
2. the **offset check**, 7 to 10 s (from firmware 111);
3. the **anti-cogging** with the current-sense zero trim, about 25 to 70 s.

When they succeed, everything is saved.

Keep the shaft free for a minute or two more. The encoder table and the anti-cogging turn the motor slowly, one turn
forward and one back. The offset check turns it faster, about five turns each way. `#Info` shows `running: …` under
`In force:` while they go.

A speed error threshold (parameter 103, from firmware 112) watches these runs too. Set it above 60,000 ticks/s, the
fastest the offset check turns, or to 0 while you calibrate.

A command from a host (a motion command, `#Idle`) stops them. Then nothing is saved, and the calibration is kept only
if you `#Save` it. `#Cal` always runs them; `#Calonly` never does.
[Encoder table and anti-cogging](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/anti-cogging/) explains the two slow runs and how to check them.

!!! warning "Set the current limit before you calibrate"
    The encoder table turns the field with a current of 80 % of the current limit, for about 20 s. Calibration uses
    its own 1600 mA for its steps and puts the limit that was in force back when it ends, before the encoder table
    runs; after `#Default` that is 1700 mA, about 1.4 A in the coils, more than a small motor is rated for. So set
    `#Ilim` for the motor before `#Cal` (a Motor GUI preset does; known issue KI-19).

!!! note "Not yet tested on the bench"
    The runs after a calibration and `#Calonly` were tested on the bench on 2026-11-10 (`#Calonly` 25 times on a
    20 mm motor, `#Cal` with both runs on a 40 mm and a 60 mm motor). Parameters 76 to 79 and `#Par` came last in
    firmware 109 and had not been tested on the bench when this page was written.

### The offset check

The calibration finds the angle offset at low speed. From firmware 111 the driver then checks it at speed, and
corrects it.

It turns the motor at a steady speed and looks at the voltage the motor generates. A wrong offset shows as
a part of that voltage on the wrong axis. Both directions are averaged.

The driver corrects the offset until the error is at most 2 electrical degrees. An error over 45 degrees, or one that
the corrections do not bring down, fails the check. The driver then puts the offset back, saves nothing, and
`#Encal state` prints `failed: the offset check after it`.

## 4. Save

=== "Motor GUI"
    **Save**. The GUI marks *Unsaved changes* until you do.

=== "Terminal"
    ```
    #Save
    ```

After `#Cal` the driver saves by itself when the runs succeed; save anyway once they are done, or after
`#Calonly`. Without a save the calibration is gone at the next power cycle.
The driver goes to idle and the LED shows normal operation; the state shows *Calibrated* and the constants.

!!! warning "The current limit"
    Calibration uses its own 1600 mA for its steps. From firmware 109 it puts the limit that was in force back when
    it ends, so a save stores your limit; firmware 108 and older left 1600 mA in force (known issue KI-2). If the
    limit is still the 1700 mA of `#Default`, set it for your motor with `#Ilim` and save again
    ([Current limit and loop tuning](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/tuning/)).

!!! success "Check"
    After a power cycle `#Info` prints `Calibrated` and the constants calibration found, and Motor GUI shows
    *Calibrated*. `Not calibrated` means the save did not happen: calibrate and save again.

## Calibrating over CAN

From firmware 111 the whole calibration also runs over the bus: from Motor GUI, from Python, or with parameter 97. No
serial adapter is needed.

!!! danger "The motor spins several turns"
    Parameters 97 and 98 turn the motor in both directions, fast at times. The shaft must be free. Never use them on an
    assembled robot or gripper.

The driver starts only when all of this is true:

- the driver is idle;
- it has no error, except "not calibrated";
- gripper mode is off (parameter 92 = 0);
- no other calibration is running.

Otherwise it refuses the start. Over CAN a refusal has no answer, so read parameter 97 back. Motor GUI does that for
you and says *Not started*.

1. Set the pole pairs, the resistance, the inductance and the current limit (parameters 78, 76, 77 and 16). A Motor GUI
   preset sets them all.
2. Take everything off the shaft.
3. Put the driver in idle: **Idle** in Motor GUI, or Send_Idle.
4. Start the calibration:

    === "Motor GUI"
        Connect over CAN and pick the driver's node. Open **Calibration** and click **Run full calibration**. The GUI
        names the node whose motor will spin: check it, then click **Start full calibration**.

        **Stop** ends it. **Run motor only** runs the calibration alone, as `#Calonly`.

    === "Python"
        ```python
        import Spectral_BLDC as Spectral
        from Spectral_BLDC import helpers

        comms = Spectral.CanCommunication(bustype='slcan', channel='COM41', bitrate=1000000)
        motor = Spectral.SpectralCAN(node_id=0, communication=comms)

        result = helpers.calibrate_motor(
            motor, on_change=lambda t, s: print(f"{t:.0f} s: {motor.CALIBRATE_STATES[s]}"))
        print(result.message)
        motor.Send_Idle()                    # the motor holds at the end; this lets go
        ```
        Library 1.23 or newer. Ctrl+C stops the motor.

    === "CAN"
        Send_Parameter(97, 1001) runs everything, as `#Cal`. Send_Parameter(97, 1002) runs the calibration alone, as
        `#Calonly`. A start that was taken reads 1 at once.

5. Wait about two minutes. Motor GUI shows which part is running. So does parameter 97; 0 written to it stops the
   motor.

At the end the motor holds its position. **Idle** or Send_Idle lets go.

!!! success "Check"
    Motor GUI says *Calibrated and saved*, and parameter 97 reads 5. After the calibration alone they say
    *Calibrated, not saved* and 6: then **Save config** or Send_Save_config keeps it.

### What parameter 97 reads

| 97 | Meaning | What to do |
|---|---|---|
| 0 | no calibration since power-up | |
| 1 to 4 | running: 1 the motor, 2 the encoder table, 3 the offset check, 4 the anti-cogging | wait |
| 5 | done and saved | |
| 6 | done, not saved (after 1002) | save |
| 10 | stopped, by 0 written here, an E-stop or `#Close` | start it again |
| 11 | the pole pairs are not 50, 75, 100 or 125 | parameter 78 |
| 12 | the magnet test failed | [The encoder magnet](https://docs.source-robotics.com/STEPFOC-docs/112/04-mounting/magnet/) |
| 13 | the supply is out of its limits | check the supply |
| 14, 15 | the resistance (14) or the inductance (15) is not set | parameters 76 and 77 |
| 16 | the motor did not turn as it should | the four wires, the supply, the shaft |
| 20 | the encoder table failed | parameter 52 says why |
| 21 | the offset check failed | parameter 98 says why |
| 22 | the anti-cogging failed | parameter 43 says why |
| 23 | another command came before the runs after the calibration | send nothing meanwhile |

Three things are easy to miss:

- **The driver can be silent** for about half a second while it saves.
- **A refused start leaves the last result.** After a good run 97 still reads 5. Read it before and after the start.
- **After 10 and above nothing is saved.** After 11 to 16 the driver is "not calibrated" until a restart brings the saved
  calibration back; do not save before that, or the saved one is lost. After 20 to 23 it runs with the new calibration.
  After 10 it can be either: the calibrated bit of Send_Respond_State_of_Errors tells.

### Checking the offset alone

Parameter 98 runs the offset check on a calibrated driver. It needs no idle, but a free shaft, gripper mode off and no
error.

In Motor GUI it is **Offset check** in **Calibration**: **Measure**, or **Measure and correct**. With the parameter:

- **98 = 1** measures. Parameter 99 gives the error, in 0.1 electrical degrees.
- **98 = 2** measures and corrects. Parameter 100 gives what is left. Send_Save_config keeps the correction.
- **98 = 0** stops it.

98 reads 1 while it runs and 3 when it is done; the [parameter table](https://docs.source-robotics.com/STEPFOC-docs/112/reference/can/parameters/#every-parameter)
lists the failures. At the end the motor holds at speed 0.

A joint that cannot spin cannot run the check. There you can write the offset itself, parameter 61, in 0.1 electrical
degrees (*Offset 0.1°* in Motor GUI's **Tuning**):

- A positive error (99) means that 61 has to go down by it.
- The driver takes at most 30 degrees (300) from the saved offset and from the one in use.
- 61 reads back as 0 to 3600: -50 comes back as 3550.
- Send_Save_config keeps it.

From firmware 112 a host can also give such a motor an encoder table it measured
([An encoder table from a host](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/anti-cogging/#an-encoder-table-from-a-host)).

## When to calibrate again

- After changing the motor, the magnet or the wiring.
- After restoring the defaults.
- After a firmware update that clears the calibration (a release note says so when it does).
- When a driver has behaved oddly since a calibration with firmware 109 or 110: its save could store a wrong value
  ([Saving the configuration](https://docs.source-robotics.com/STEPFOC-docs/112/05-setup/saving/)). Update to 111 first, and calibrate only where the motor can turn freely.

A calibration that reports success but a motor that runs badly afterwards usually means the magnet moved on the
shaft between calibration and use: fix the magnet and calibrate again.

## Troubleshooting

| Message | Cause |
|---|---|
| `Magnet test: Failed` | no magnet, magnet too far (more than about 1.5 mm), or an axially magnetised magnet |
| `Vbus test: Failed` | supply off, too low, or the cable the wrong way round (if the driver survived it) |
| `Resistance test: Failed`, `Inductance test: Failed` | the resistance or the inductance still 0 |
| `Phase order is wrong!` | see the note above: the motor did not turn on the spin check; check the four wires and their solder joints, the supply and its current limit, and the magnet |
| `Angle alignment gave up:` after `Phase order is wrong!` | the lock or the check after it failed, and the line names the reason; run `#Cal` again, and if it repeats check the motor, its wiring and that the shaft is free |
| `failed: the offset check after it` in `#Encal state` | the angle offset could not be confirmed at speed: check that the shaft is free and the magnet does not slip, then run `#Cal` again |
| `Cal: not started, the E-stop is latched (#Clear first)`, or `Stopped by an E-stop: #Clear, then calibrate again.` after `Calibration failed!` | an E-stop is latched or ended the calibration: `#Clear`, then `#Cal`; the alignment starts again from its first stage |
| the routine stops in a step and prints nothing more | stop it with `#Close` (firmware 110) or reset the driver (`#Reset`), and try again; the angle-offset search prints a progress line every half second, so wait for a minute before you decide |
| success, but the LED stays on and no error is reported | Check the calibration state and motor parameters with `#Info`. If a motor setting is implausible, such as a negative pole-pair count, [restore defaults](#1-restore-the-defaults), reapply the motor settings and calibrate again. An unwritten hardware version or batch date can read `-1` on a healthy new board. |

`#Calangle` runs an angle-offset search on its own, with an older routine than the one `#Cal` uses: it gives up
after about two minutes and keeps the offset it reached. From firmware 109, when parameter 56 is not 0, the
anti-cogging is identified again afterwards and everything is saved, because the anti-cogging depends on the
offset.

After a timeout nothing follows and nothing is saved. From firmware 109 `#Calangle` is refused while the
driver is in error: it prints `Calangle: not started, the drive is in error (#Error, #Clear)`. After a change of
motor, magnet or wiring, run the whole `#Cal` instead.

Before firmware 111 calibration runs over the serial connection only: a terminal, or Motor GUI over the serial adapter,
not over CAN.
