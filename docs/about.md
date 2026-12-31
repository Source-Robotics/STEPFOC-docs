# About this manual

## Scope and audience

The STEPFOC Manual covers the STEPFOC stepper driver from unpacking to a tuned motor on a CAN bus: what the driver
is, how to mount it on a motor and wire it, the first setup over the serial terminal, calibration and tuning, how
the driver is controlled over UART and CAN or from Python, and how its firmware is updated. The Reference lists
every CAN message and UART command of the firmware release named on the landing page. The Guides are worked
examples.

It is written for someone who builds a robot or a machine with STEPFOC: a maker, a student or an engineer who can
solder four motor wires and open a serial terminal. It does not assume any knowledge of field-oriented control; the
Theory corner in the appendix explains the concepts the control modes rely on.

Read the Safety chapter before you power anything. The [Quick start](quick-start/index.md) is the whole first setup, in four short parts; the chapters are in the order you need them and go deeper.

## Finding your way

--8<-- "navigation.md"

## Warnings and notes

Three kinds of highlighted text appear in this documentation. Read every Danger and Notice before you act on the
step it belongs to.

--8<-- "symbols.md"

## Related documents

<!-- documents-table -->

The Spectral Micro BLDC driver has similar hardware and firmware and is run the same way; its documentation is at
[docs.source-robotics.com/Spectral-BLDC-docs](https://docs.source-robotics.com/Spectral-BLDC-docs/). The grippers
driven by STEPFOC electronics are documented at
[docs.source-robotics.com/MSG-gripper-docs](https://docs.source-robotics.com/MSG-gripper-docs/).

## Document history

The STEPFOC Manual describes one firmware release; one revision is kept per release, and the version selector in
the header switches between them. The earlier version of this site, for firmware 103, is kept as version `103`.

The text and the images of this documentation are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), the code examples under the [MIT licence](https://github.com/Source-Robotics/STEPFOC-docs/blob/main/LICENSE-CODE). The Source Robotics name, the product names and the logos are not covered by either.

| Revision | Date | Changes |
|---|---|---|
| 2026.E | 2026-12-13 | Firmware 112: an encoder table from a host (parameter 102, buffer kind 5) and the Python library's measurement from the back-EMF, a speed error threshold (103), a d current that follows the load (104), the speed loop's anti-windup (105), the voltage limit of old boards, Python library 1.24, Motor GUI 0.9.0; the upgrade from 111 |
| 2026.D | 2026-12-08 | Firmware 111: calibration over CAN and the offset check (parameters 97 to 100, 61), smoother motion between commands (94), the anti-cogging and a speed limit in PD and torque modes (95, 101), the overcurrent error (96), a save that checks itself, the gripper's calibrated bit, Python library 1.23, Motor GUI 0.8.0; the upgrade from 110 |
| 2026.C | 2026-11-13 | Firmware 110: the gripper (each end read under a light push, 0 and 255 clear of the stops, the soft start, a clean arrival and hold, an object after 50 ms, its own current limit), `#Estop` over UART, `#Close` during a calibration, brake or coast kept by Save, the watchdog while idle, parameters 90 to 93; the upgrade from 109 |
| 2026.B | 2026-11-10 | Firmware 109: the parameters and buffers (CAN 36 to 43), the identity and telemetry frames, the watchdog actions, the calibration followed by the encoder table and the anti-cogging, the current loop from R, L and a bandwidth, the speed estimate, the commutation delay compensation, the EEPROM blocks, status and diagnostics, sound through the motor (CAN 44 and 45, `#Tone`), upgrading from older firmware; new pages Encoder table and anti-cogging, The watchdog, Status and diagnostics, Sound, Upgrading from older firmware, Parameters and buffers, Sound (CAN) |
| 2026.A | 2026-11-03 | First version in this form: the manual chapters, the generated CAN and UART reference, firmware 108 |
