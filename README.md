# INAV Configurator: Grumpy's Unofficial Beta

> [!CAUTION]
> ## Safety, all betas up to 1.5.4
> **Please install [Beta 1.6](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/releases/tag/grumpys-unofficial-beta-1.6) and, unless you come from 1.5.4, flash its firmware before you use the Servo Wizard, the Throws Wizard or "Reorder motors" again.** Installing it does not change what is saved on your flight controller: remove the propellers and check your model, the changelog of 1.5.1 says what to look for.
>
> **Remove all propellers before you change the mixer or start the Servo Wizard, not only when it asks for it.** This also applies to 1.5.1 and all versions after it.
>
> - **Fewer motors than before:** Disconnect the ESCs from outputs you no longer use as motors. After the reboot these outputs can drive servos, and an ESC there can get about half throttle.
> - **Two motors with differential thrust:** Do not skip the motor step ("Keep order and rotation"). With right rudder, the left motor must speed up.
> - **Flight controller used on a multicopter before:** In the Mixer tab use "Load and apply", not only "Save and Reboot". The roll and pitch sticks must not change the motor speed.
> - **Flight controller with a VTOL mixer:** Do not run the Servo Wizard for a normal airplane on it. In airplane mode the throttle can then drive a lift motor.
> - **Two mixer profiles:** Leave the mixer profile switch on your radio alone while a wizard is open. If it moved while a wizard was writing, the other profile can be overwritten for good, and "Abort and restore" does not bring it back.
>
> **1.5.1 has the fixes for these points. Three things were still missing there and come with 1.5.2:**
>
> - **Multicopter sorted with "Reorder motors":** If a motor rule got lost while it was written, two outputs can have the same rule, and the multicopter can flip at take-off. Remove the propellers and turn up each motor on its own in the Outputs tab: right place, right direction?
> - **VTOL after an interrupted "Reorder motors":** The two mixer profiles can have different motor orders, and an output then drives another motor after the transition. Do not fly. Remove the propellers and check each motor, the changelog of 1.5.2 says how.
> - **A warning after an error:** If the profile switch moved and an answer of the flight controller got lost while a wizard was writing, you may only see an error. Take USB **and** battery off before you save anything in another tab.
>
> **1.5.3 fixes one more point for VTOL models:**
>
> - **"Reorder motors" in 1.5 to 1.5.4:** the rotation check could skip a motor. Not sure that you saw every motor turn? Remove the propellers and check the direction of each motor, see the changelog of 1.6.
> - **VTOL, "Reorder motors" or the Servo Wizard was interrupted, and then the power went?** The hover profile can be saved half written: two outputs with the same motor rule, a lift motor without one. Do not fly. Remove the propellers, install 1.6, connect with the same computer and have the old mixer written back, see the changelog of 1.5.3.
>
> **Gliders: switch on "nav_fw_soaring_motor_stop" (Advanced Tuning) only with the firmware of 1.5.4 or later.** With older firmware, if it is on and the radio link is lost while Soaring mode is active, the flight controller disarms in the air instead of running your failsafe. Installing the Configurator is not enough, please flash: `version` in the CLI must end with "Grumpy's Unofficial Beta 1.5.4". Leave `failsafe_throttle_low_delay` at 0, its default. With a higher value it still disarms with the throttle down.
>
> **Airplanes: leave `inav_allow_gps_fix_estimation` off.** It is off by default and can only be switched on in the CLI. If it is on, the GPS fails for more than 7 seconds during a waypoint mission and you move the roll, pitch or yaw stick, the flight controller freezes in flight and no longer reacts to the radio. With `failsafe_stick_threshold = 0` it freezes without touching a stick. To check, type `get inav_allow_gps_fix_estimation` in the CLI. To switch it off, type `set inav_allow_gps_fix_estimation = OFF`, then `save`. This is a known INAV bug (iNavFlight/inav#12410). A fix is proposed there but not merged yet, so 1.5.4 does not have it.
>
> **Geozones: do not switch ANGLE and NAV ALTHOLD on together.** This concerns you only if you have set up a geozone with an action. With both modes on, an airplane flies through the border of the zone as if it were not there, and NAV RTH does nothing until you switch ANGLE off. **If your model does not react to NAV RTH, switch ANGLE off.** The dead switches can also happen on a multirotor, and in a waypoint mission with ANGLE on. Return to home after a lost radio link still works. With NAV ALTHOLD alone the zone is ignored as well, but NAV RTH works. This is an INAV bug (iNavFlight/inav#12432 and iNavFlight/inav#12394). Fixes are proposed there but not merged yet, so 1.5.4 does not have them.
>
> **VTOL with logic conditions of your own (1.5 to 1.5.3):** Does one of your conditions use a condition of the VTOL switch, for example to switch a light in hover? Then a second run of the VTOL wizard could move the switch to other slots, and your condition points to an empty one, without a message. The VTOL switch itself works. **1.5.4 fixes this: the switch keeps its slots. It does not repair a condition that already points to an empty slot.** If you ran the wizard more than once with 1.5 to 1.5.3, check your conditions in the Programming tab before you fly.

> [!CAUTION]
> ## WARNING: TEST BUILD
> **No warranty of any kind, crashes included. You flash it and you fly it at your own risk.**
>
> - **Mixer weights:** I do not know whether the weights are right for every single mixer preset. This applies above all to **VTOL**. I need your help to figure this out.
> - **PID and FF:** I do not know whether the stock PID and FF values fit every mixer preset. This applies above all to **larger wingspans**.
>
> This is a simple test build.

> [!IMPORTANT]
> ## I NEED YOUR LOGS
> **This build exists to collect experience, and mine alone is not enough. I need testers**, above all for **larger wingspans, VTOL and tail sitters**.
>
> **If you download it, please be so kind and send me your logs.** Good flights and bad ones. Without logs I cannot check the presets, and I cannot fix them.
>
> **[Send logs here](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/issues/new/choose)**

**This is not an official INAV release and not supported by the INAV project.** Please do not report problems with it to the INAV developers, report them [here](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/issues).

**Where I would like this to go:** my goal is to make these features good enough to meet the quality standards of the INAV developers, so that they could become part of INAV one day. This build is an offer and a way to test, nothing more. If the features prove themselves, maybe they get merged. If not, that is fine too. The decision is entirely up to the INAV developers, so please do not use this build to push them.

It is a complete Configurator with matching firmware for 295 flight controller targets inside. It installs next to an official INAV Configurator and keeps its own settings.

**Which INAV is inside:** the firmware contains INAV 10.0 RC2 plus the INAV development state of 26 December 2026 and three later INAV fixes, the Configurator the state of 27 December 2026. **The final INAV 10.0 can be different** and can have bug fixes that are missing here.

**[Download the latest version](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/releases)**: Beta 1.6, see the [changelog](#changelog)

**Source code** (GPL v3): [Configurator](https://github.com/GrumpyOldNerd/inav-configurator/tree/grumpys-unofficial-beta-1.6) and [Firmware](https://github.com/GrumpyOldNerd/inav/tree/grumpys-unofficial-beta-1.5.4), see [license and all changes](#source-code-and-license)

> [!WARNING]
> **Coming from 1.5.4? Nothing to flash, the firmware is the same.** Coming from any other version, please flash it. With "Full chip erase" switched off, your settings stay as they are. Coming from Beta 1.0 or an official INAV, switch it on and restore your backup.
>
> **Coming from Beta 1.4.1 or earlier?** If you use butterfly, camber or spoilers, run the Servo Wizard again and apply it.
>
> **Do you use "Maiden & Tuning" on an EdgeTX radio? Write the radio AND the flight controller again, both, before you arm.** With only one of them new, the switch position for ANGLE can turn on loiter, and after arming that starts the motor on the ground, even with the throttle closed. Before the first flight, check every switch position in the Modes tab, without propellers.

## Watch it first

[![Video: INAV setup without the mixer headache](https://img.youtube.com/vi/fDtDe4TRv8Q/maxresdefault.jpg)](https://www.youtube.com/watch?v=fDtDe4TRv8Q)

**[Watch the video on YouTube](https://www.youtube.com/watch?v=fDtDe4TRv8Q)** (5 minutes): what the new features look like.

## Why I made this

INAV can do almost everything. Getting there means thinking the way the flight controller does: channels, mixer rules, outputs, weights, logic conditions. Most of us think in airplanes. So I turned it around: **the Configurator follows the way you build a model**, and the numbers are its job.

**1. Build phase: servo tester included.**
The first thing you need on the bench is not a mixer. You want to center the servos, fit the horns, make the linkages and see how far a surface can travel. That is what a servo tester is for. They cost money and not everybody has one, but everybody who builds a model for INAV has a flight controller. Now it does the job, before anything is configured.

It can be **any flight controller** with a firmware file in this build. It does not have to be the one that goes into the model, and it does not have to be installed anywhere. Put it on the bench and connect only what you are working on:

- one wing, to center its servos and set the linkages
- only the tail, with just the tail servos plugged in
- a single servo, to see whether it still works

So that old board in the drawer, an F411 Wing or an F722 nobody wants to fly any more, becomes your servo tester. Flash it once with full chip erase, plug in the servos from **S3** on, done. The servo tester **never drives S1 and S2**, because that is where the motors usually are. Servos need their own power from a battery or BEC, USB is usually not enough.

**2. The model is built: set it up by looking at it.**
Select your airplane type. Then one servo moves at a time, and you click on a 3D model which surface moved and in which direction. You do not need to know which channel or output it is on, or whether it is reversed. The wizard works that out and writes the complete mixer. This is most useful where mixing by hand gets hard:

- large models with several ailerons and flaps per wing
- gliders with camber and butterfly
- V-tails, flying wings, differential thrust
- VTOL models, with both mixer profiles and the transition

At the end you go through every function and compare. Roll stick right: the right aileron goes up, the left one down. A reversed aileron shows up on the bench and not at takeoff.

After that you set the throws with sliders, on the same picture: up, neutral and down for every surface, as the manual of your model says. That also helps to close spoilers properly.

**3. The radio: put the functions where your fingers are.**
You see a drawing of your transmitter, click a switch and choose what each position does. The Configurator writes the modes to the flight controller and creates the matching model for the radio. You do not have to build mixes, channels and outputs in the radio yourself.

**Where the idea came from:** the INAV Fixed Wing Group had its OpenTX models, developed by Darren and Marc. They made it easy to get up in the air, and they made tuning in flight possible. I wanted to bring them back to the front, translate them to EdgeTX and make them user-friendly. That was the spark for the Radio Wizard. The preset "Maiden & Tuning" is there for exactly that: first flight and in-flight tuning. The presets set up the OSD for it as well: layouts ALT 1 to 3 for minimal, navigation and tuning. So choose your **video system** in the wizard too, because the size of the OSD depends on it. Layouts you have already set up stay as they are.

The second preset, "Flight & Navigation", is for the time after tuning and keeps the switches uncluttered. So far the two presets are there for seven radios: FrSky Horus X10, RadioMaster TX16S Mark III, TX15, Boxer, Pocket and GX12, and Jumper T15. On all others you assign the switches yourself.

- **EdgeTX:** every handheld transmitter with two gimbals in the EdgeTX source code (version 2.12), except those with only four switches
- **Ethos (beta):** FrSky Tandem, Twin X Lite and X14, KAVAN V15 and V20, Turnigy T14, in all their variants
- **Your own radio:** add it from its `radio.yml`, or place the switches yourself

**4. The many small things** in between: clearer messages, backups that are complete, and errors that are shown instead of swallowed.

The focus is on one thing: **user-friendliness**. If you got stuck somewhere, that is a bug report too. Please send it.

## Please send me your logs

**Everyone who downloads this build: please send me a log.** Even if everything worked, a log of a good flight tells me that a preset is right. The bigger or the more unusual your model, the more I need it. [Open a report](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/issues/new/choose) with:

- **The aircraft:** type, wingspan, weight, motors and propellers, number of servos, airspeed sensor yes or no
- **The setup:** flight controller, mixer preset, `diff all` from the CLI
- **The flight: a blackbox log**, the most important part, and what you noticed (oscillation, sluggish, drops a wing, wrong surface, transition)
- **What you changed:** your PID, FF and rates, if you tuned them

What I want to do with it: check the mixer weights, and work out a basic PID tune for every preset that takes the all-up weight and the wingspan into account.

**Before you post a file:** `diff all` and blackbox logs can contain your home position (GPS coordinates, safehomes, missions). Remove what you do not want to be public. GitHub takes attachments up to 25 MB, zip your logs.

## Features

Everything here is work in progress.

### Setting up an aircraft

- **Servo Wizard** (Mixer tab): select your airplane type, then each servo moves once and you click on a 3D model what moved and where to. The wizard writes the servo mixer and the servo directions. Covers flying wings, conventional tails, V-tails and models without rudder, with up to 4 aileron segments per wing, flaps, differential thrust with two or more motors, butterfly, camber, snap flaps, flaperons, spoilers, landing gear, retractable motor and gimbal.
- **Tied to your flight controller:** what the Servo Wizard remembers about an aircraft, including the backup of an unfinished run, belongs to the unique chip ID of that one flight controller. Two models with the same type of board do not get mixed up. This does not cover a `diff all` or backup file: that one you can still load onto any board, so check that it is the right one.
- **Throws Wizard** (Mixer tab): endpoints and neutral position of every control surface with sliders, left and right separately, while the 3D model shows the surface.
- **VTOL presets** (Mixer tab), set up with the Servo Wizard: tilt rotors with 3 and 4 motors, tail sitters with 2, 3 and 4 motors, X-wing, and a quadplane with a pusher. Both mixer profiles are written together. **Tail sitters are experimental.**
- **VTOL switch** (Modes tab): airplane, hover and position hold on one 3-position switch.
- **Reorder motors** (Outputs tab): one motor twitches, you click where it sits on the frame, followed by a check of the direction of rotation. Known from Betaflight. Also for coaxial frames and VTOL.
- **3D preview** of your aircraft in the Mixer, Status and Alignment views, with your motor and servo numbers.
- **Craft name** is asked for at the first start and shown in the header.

### Radio and modes

- **Radio Wizard** (Modes tab): click a switch in the drawing of your radio and choose what each position does, or start from a preset (seven EdgeTX radios and the FrSky X20 series so far). It writes the modes to the flight controller and creates the matching model file for the radio. 47 EdgeTX entries, 27 Ethos variants (beta) and your own radios. I have tested it on four real transmitters: FrSky Horus X10, FrSky Taranis X9 Lite, RadioMaster GX12 and RadioMaster Pocket. **If you use voice output:** not all new modes and functions have an announcement yet. I am working on it. **Check every switch in the Modes tab with the propellers off before you fly.**
- **Glider modes** (Modes tab): camber (speed, neutral, thermal) and butterfly, once the Servo Wizard has set up the flaps. In failsafe they switch off and spoilers retract, if you set the model up with the Servo Wizard of 1.5 or later.

### Servo tester

- **Servo Tester** (button next to Connect): any flight controller becomes a servo tester, to center servos and set up linkages, inside or outside of the airframe. One slider per output from S3 on, PWM and S.Bus. **Propellers off and ESCs unplugged.** It never drives S1 and S2. With a saved mixer, motor outputs stay motor outputs and may still carry their normal idle signal. Without a mixer it cannot know whether an ESC is connected to one of the outputs from S3 on.

### Firmware

- **Differential thrust you can change in flight** (new in 1.5): a knob or slider on the radio sets how much two or more motors help with yaw. In failsafe the value from the mixer is used. Set it up in the Servo Wizard.
- **Head tracking with DJI Goggles 3 and N3** (new in 1.5): your head moves the camera gimbal or a pan servo. The work of KyokushinPL, open INAV pull requests [12291](https://github.com/iNavFlight/inav/pull/12291) and [2877](https://github.com/iNavFlight/inav-configurator/pull/2877). I have not tried it on real goggles.
- **More servo mixer rules** per mixer profile: 72 on H7 boards, 42 on all others, instead of 36.
- **Servo autotrim** also trims ailerons and elevons with differential, and moves the endpoints together with the neutral point, so the throws stay the same. Leave some mechanical travel beyond the endpoints.
- **Arming is blocked** when a DShot motor output gets no DMA and its motor would stay silent.
- **Motor sequence in the firmware** for "Reorder motors": the flight controller itself stops the motor when the connection is lost. Based on the open INAV pull request 12247 by error414.

### Fixes in the Configurator

- A setting the flight controller refuses is reported instead of shown as saved.
- The automatic backup before flashing is complete, and you are asked when it failed.
- The connection stays up while the window is minimized or hidden.
- Port detection no longer stops working with "Manual Selection".
- Hex and Octo Flat: the click targets of the Mixer Wizard sit on the right arm.
- Logic conditions can no longer be saved to the wrong slot after a lost reply or from the JavaScript Programming tab.

## Install and flash

1. **Back up first:** connect with your current Configurator, enter `diff all` in the CLI and save the text. Note the motor direction and the tables of the Mixer tab.
2. **Install** the file for your system from the [download page](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/releases). The files are not signed, so Windows and macOS show a warning.
3. **Flash:** Firmware Flasher, choose your board, "Load Firmware", switch on **Full chip erase**, "Flash Firmware". The firmware comes with the Configurator, no internet needed.
   - **Coming from Beta 1.5.4?** Skip this step, the firmware is the same.
   - **Coming from Beta 1.1 to 1.5.3?** Switch "Full chip erase" **off**, then your settings stay as they are.
   - **No DFU device on an F4 board?** A GPS or receiver on UART1 or UART3 can block the boot loader while it has power. Unplug it for flashing.
   - **Linux:** if the board does not show up in the port list, your user is missing in the group `dialout`: `sudo usermod -aG dialout $USER`, then log out and in again.
4. **Set up** as usual and compare the Mixer tab with your notes. **Switch on blackbox logging**, on the SD card or the flash of the board.
5. **Click "Disconnect" before you pull the cable**, otherwise the flight controller stays locked and does not arm. Forgot it? Connect and disconnect again, or unplug battery and USB for a moment.
6. **Before the first flight, propellers off:** every surface in MANUAL and in a stabilised mode, motor order and direction, arming, failsafe. Then a range check.
7. **First flight** high enough, in the mode you know best, one new thing at a time.
8. **After the flight: [send me the log](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/issues/new/choose).** Please.

The complete instructions are in `README-TESTERS.txt` in every download.

**Keep the beta Configurator and the beta firmware together.** The firmware reports version 10.0.0, but it is not that release. You recognise it by "Grumpy's Unofficial Beta 1.5.4" in the CLI (`version`) and "GRUMPYS UNOFFICIAL BETA" in the OSD. To go back, flash an official firmware with full chip erase and restore your backup.

## Changelog

### Beta 1.6, 1 January 2027

The firmware is the same as in 1.5.4. Coming from 1.5.4, install the Configurator and you are done. Coming from any other version, please flash the firmware as well.

#### Modes & Radio Wizard: choose the voice

- **"Voice output" is now a list of voices:** None, Default, Peter and Livia. The voice announces the flight modes when you switch to them. It works with the two presets for airplanes, "Maiden & Tuning" and "Flight & Navigation", on the seven EdgeTX radios that have them and on the FrSky X20 series. Custom models have no announcements.
- **Default** is the EdgeTX voice you know. It speaks Spanish on a radio that is set to Spanish, otherwise English. "English" and "Spanish" are no longer separate entries. Did you write a model with the English voice to a radio set to Spanish before? Then Default stays English there, because files that are already on the radio are not replaced.
- **Peter and Livia** are new artificial voices made for this beta. They speak English. Their recordings are GPL v3, like the Configurator.
- **Two downloads to choose from:** the standard one has Default, Peter and Livia. The one **with extra voices** has 16 more: Guy, Michelle and Sara (US English), Libby and Ryan (UK English), Cantonese, Chinese, Chinese (Taiwan), Danish, French, Italian, Korean, Portuguese (Brazil), Russian, Spanish (Chile) and Swedish. Everything else is the same. You can install one over the other.
- **The extra voices do not cover the new functions of this beta.** Nine of them also lack some flight modes, OSD pages or trim modes. You then hear Default instead, in English, with the Chilean voice in Spanish. French has the fewest recordings of its own: only acro, launch and cruise. Camber, butterfly and the VTOL switch have no announcements yet, in any voice.
- **The extra voices are not mine.** You find them as free voice packs on [TX Sound Packs](https://txsoundpacks.com/product-category/free/), the site of Scott Schwarz. They were made by the [EdgeTX project](https://github.com/EdgeTX/edgetx-sdcard-sounds/tree/v2.12.3) and its contributors, the Korean one by [siyeongjang](https://github.com/siyeongjang). Thank you! I only matched the loudness and the file format.
- **Have a look at [TX Sound Packs](https://txsoundpacks.com/), and please shop there if you like what you hear.** There are many more amazing voices for your radio, and you can listen to them first. The free packs there also cover the announcements of the radio itself. The pack called "Amber" there is Default here.
- Not included from the free packs: the Google TTS ones, because the site does not allow passing them on, GLaDOS and Polish, because I am not sure that I may pass them on, and Czech and German, because they have none or only one of the announcements the wizard uses.
- **The sound files on your radio stay as they are.** The wizard adds its own files with their own names, nothing is replaced or deleted. The radio's own announcements, such as battery and timer, keep their voice.
- **To change the voice of a model you already have,** choose the voice and write the model to the radio again. This makes a **new** model. The old one stays as it is and keeps its old voice. Select the new model on the radio and set up the RF module again. Changes you made on the radio itself are not in it. Check every switch without propellers before you fly.

#### "Reorder motors"

- **No motor can be skipped in the rotation check any more.** In 1.5 to 1.5.4, a click on a later motor in the picture or a double click on a button could skip motors. "Save" then appeared, or the double click even pressed it. **Did you sort your motors with one of these versions, and are you not sure that you saw every motor turn? Do not fly. Remove the propellers and check the direction of every motor in the Outputs tab.** Compare it with the arrows in the picture there. Motors you have not checked yet are now grey in the picture.
- VTOL models have no rotation check in "Reorder motors". Check the direction of their motors yourself, without propellers.
- All buttons fit into the window without scrolling.
- If the flight controller refuses to run a motor, the message now also names a Smart ESC that is not ready yet. Wait a moment and try again.

#### Firmware Flasher

- **Another board chosen while one is being flashed:** the firmware loaded for the first board could still be flashed, now to the wrong board. "Flash Firmware" is now switched off and the version list shows the new board at once. Load its firmware when flashing is finished.
- **A file from your computer that cannot be read:** the firmware loaded before could still be flashed. Nothing is left to flash now: "Flash Firmware" is switched off and the status line says "Firmware not loaded".

#### VTOL

- If the flight controller answers without any mixer rules, the VTOL wizard and "Reorder motors" no longer take that for an empty mixer. They stop. If something was already written, they put the old mixer back. If that fails, the backup stays on your computer: connect again and have it written back before you fly.

### Beta 1.5.4, 1 January 2027

This version has a new firmware. Save your settings first (`diff all` in the CLI tab), then flash the firmware and install the Configurator.

#### New: the flight controller does not arm while the Configurator is connected

- **Click "Disconnect" before you pull the cable.** That releases the lock. Then switch ARM off, close the throttle and arm as usual.
- **Cable pulled without "Disconnect", app crashed, link lost?** The lock stays. Connect and click "Disconnect", or unplug battery and USB for a moment.
- It blocks every way to arm: the switch, emergency arming, turtle mode, arming by throttle on airplanes and arming by a logic condition.
- The OSD shows "LOCKED BY CONFIGURATOR", and "Pre-arming checks" in the Status tab has a new line for it.
- **Motors and servos can still be tested while connected, so the propellers still have to come off.**
- An aircraft that is armed already stays armed. The lock comes no sooner than 5 seconds after you disarm, so you can arm again after an accidental disarm in flight. With the Configurator connected in flight, it stays locked after that.
- It needs the Configurator **and** the firmware of 1.5.4 or later. With older firmware the Status tab says "Arming not locked, remove propellers".

#### Firmware: radio link lost while soaring

This concerns you if you fly with SOARING and `nav_fw_soaring_motor_stop = ON`.

If the radio link was lost while the motor stood still, the flight controller disarmed in the air, about one second later. It did not matter which failsafe you had chosen.

- It now does what you set: return to home, emergency landing or keep soaring. If the link comes back, you go on flying.
- If you have set `failsafe_throttle_low_delay` to more than 0, it still disarms with the throttle down. The default is 0.

#### Firmware: BMP388 and BMP390

- The pressure of these two barometers is read correctly now.

#### Firmware: CLI

- If a line was refused after `batch start`, the warning wrote past the end of its buffer when you saved. A `diff all` starts with `batch start`, so a backup from another version was enough. Fixed.

#### Firmware: D-term filter

- A changed `dterm_lpf_type` or `dterm_lpf_hz` works as soon as you save or switch the control profile. Until now it needed a restart, and with the type `LULU` the flight controller could crash on the ground.

#### Servo Wizard and VTOL

- **Tilt servos:** if the step to the motors failed, the Configurator no longer watched whether you arm. A tilt servo you moved after that could stay held on the armed flight controller. It is now watched all the time, also after an error.
- **VTOL switch and your own logic conditions:** if one of your conditions uses a condition of the VTOL switch, a new run of the wizard could move the switch to other slots. Your condition then pointed to an empty one. The switch now keeps its slots. If you have such a condition and ran the wizard more than once, please check it in the Programming tab.
- **"Continue" after an interrupted VTOL run** first puts the servo settings back, as it does for an airplane.
- **Differential thrust, "Adjust in flight":** the wizard refuses an RC channel that an adjustment already uses. Before, one knob would have changed both.
- **"Identify again"** while armed is refused as before, but the check buttons still work afterwards.
- **Apply removes old butterfly rules on the elevator or V-tail.** 1.4.1 and earlier had set them, 1.5 and later take them out again. The wizard cannot tell them from a rule of your own with exactly the same value (-4, V-tail -2). It now names the rules before you apply, so that you can set your own again.
- **The craft name** is optional now when you load a preset.
- **Small screens (1366 x 768):** the page now scrolls to the next step and to an error message. Before, they could lie outside the window, also while the motors twitched.
- **After a restart with rules written only in part,** the log tells you what to check, and the calibration tab no longer reports a calibration that never began.

#### Mixer tab

- **Tricopter:** opening the Mixer tab could change the platform type to multirotor, and "Save" stored it. Nothing changes in flight, but the tail servo then moves while disarmed, even with `tri_unarmed_servo = OFF`. Do you have a tricopter, and did you save the Mixer tab with 1.5 to 1.5.3? Then choose your tricopter preset once in the Mixer tab and click "Save".
- "Load and apply" now also sets the platform type of the preset you load.
- **"Reorder motors":** if saving failed on a model with one mixer profile, the message spoke of two. Fixed.

#### Configuration tab

- Every "Save and Reboot" put a red "Not saved. The flight controller refused MSP_SET_ACC_TRIM" into the log, although everything was saved. INAV does not know this command, and the Configurator no longer sends it.

#### Servo tester

- With DShot ESCs, a beep of the flight controller could make the motors twitch while the servo tester was running. This motor command is blocked now as well.

#### Radio Wizard

- You can save a radio of your own without a 3-position switch. Its models then start without ANGLE and MANUAL, and the wizard tells you so.

#### Status tab

- In a low, wide window the airplane was only a few pixels wide or not there at all. Fixed.

#### CLI tab

- If you clicked another tab within about 0.3 s after opening the CLI tab, the Configurator could not talk to any flight controller until you restarted it. Fixed.

#### Firmware Flasher

- **"Save Anyway" after errors during a restore:** the Configurator said "Configuration restored", but the flight controller had refused to save. Most settings were stored anyway, some could be missing, for example those of battery profile 3. All settings except the rejected lines are saved now, and the message only comes when the flight controller has confirmed it.
- **"Abort" after such errors** said that nothing had been saved. That was wrong: the flight controller stores a part during the restore. The text now tells you to check all settings before you fly.
- If you restored a backup with an earlier beta and saw the error list, please compare your settings with the backup (`diff all` in the CLI tab).
- If the page of the flasher could not be loaded, all other tabs stayed locked. They now open again, and the log says what happened.

**Please keep the propellers off until everything on the bench is right.**

The three INAV fixes in this firmware are the work of Style12341 ([soaring failsafe](https://github.com/iNavFlight/inav/pull/12329)), MrScothh ([BMP388 and BMP390](https://github.com/iNavFlight/inav/pull/12297)) and sensei-hacker ([D-term filter](https://github.com/iNavFlight/inav/pull/12421)).

### Beta 1.5.3, 31 December 2026

A safety update for VTOL models. Nothing changes for multicopters and airplanes with one mixer profile. The firmware is the same as in 1.5, 1.5.1 and 1.5.2, so coming from one of these you only need to install the Configurator.

#### VTOL: two interruptions in a row

This concerns "Reorder motors" and the Servo Wizard on a VTOL, in every beta up to 1.5.2.

Both write two mixer profiles, one after the other. If something interrupts them in the second one, the Configurator writes the old mixer back. While doing that, the flight controller saved the half written profile for a moment. Usually this does not matter, because the old rules replace it right away. But if the power goes in exactly that moment, the half written profile stays. In a test, two outputs then had the rule of the pusher and one lift motor had no rule at all. Such a model can flip at take-off.

- 1.5.3 starts with the profile that is active. A half written one is no longer saved on the way back.
- If the flight controller does not answer a save command, the Configurator repeats it. A late repeat could save a half written profile as well. It now stops as soon as the way back begins.
- **Was "Reorder motors" or the Servo Wizard interrupted on your VTOL, and did the flight controller lose its power after that? Do not fly.** Remove the propellers, install 1.5.3 and connect with the same computer. Answer the question with "Yes", or choose "Abort and restore" in the Servo Wizard.
- **The Configurator offers neither, but you are not sure?** Remove the propellers and compare the motor rules of both mixer profiles in the Mixer tab: every motor must be on the same output in both. Then turn up each motor on its own in the Outputs tab.

#### VTOL switch in the Modes tab

- While mixer rules are written only in part, the switch cannot be saved. The tab now says "Not saved, the flight controller is unchanged". Before, it reported that writing the old state back had failed, which was not true.

### Beta 1.5.2, 31 December 2026

A safety update for "Reorder motors", the Servo Wizard, the VTOL wizard and the Throws Wizard. The firmware is the same as in 1.5 and 1.5.1, so coming from one of these you only need to install the Configurator.

#### Reorder motors: rules are now checked before they are saved

This concerns multicopters whose motors were sorted with "Reorder motors" (Outputs tab) in 1.5.1 or earlier.

The dialog sent the motor rules one by one and saved them without reading them back. If the connection dropped a rule at that moment, two outputs could end up with the same motor rule. The multicopter can then flip at take-off. This is unlikely, but nothing would have told you.

- The dialog now reads all rules back and only saves them if they are right.
- If something goes wrong, it puts the old rules back or tells you to take the power off.
- The dialog cannot be closed while it saves. Before, you could close it too early and save half of the new rules with "Save and Reboot".
- While "Reorder motors" or one of the wizards has written only a part of its rules, no other tab can save. You then see "Not possible now, nothing saved" in the log. The CLI tab stays closed, no new wizard run starts, and the flasher does not flash, back up or restore meanwhile (flashing in DFU mode still works). This stays until all rules are read back, or until you take USB and battery off and connect again. If the message comes once more after that, take the power off a second time.
- If you close the Configurator in between, connect once before you use the flasher. Only then does it know again that rules are missing.
- The flight controller can still save by itself, for example with a stick command or when you disarm. So if the Configurator tells you to take USB and battery off, do it right away.

**Did you use "Reorder motors" before? Remove the propellers and check it:** open the Outputs tab, turn up each motor on its own, and compare its place and its direction of rotation with the picture. If one is wrong, load the mixer preset again with "Load and apply" and repeat "Reorder motors" with 1.5.2.

#### VTOL: after an interrupted "Reorder motors"

This only concerns you if "Reorder motors" was cut off on a VTOL in 1.5 or 1.5.1, for example by a lost connection.

The next connection should then have written the old mixer back. This failed, with "The flight controller holds 0 mode ranges at most" in the log. After that, the first mixer profile could keep the new motor order while the second one still had the old one. The switch between the two could be missing as well. After the transition, an output would then drive another motor than before.

- 1.5.2 asks when you connect, writes both profiles and the switch back, reads them back, and restarts.
- **Did this happen to you? Do not fly.** Remove the propellers, install 1.5.2, connect and answer the question with "Yes". Everything you have changed since then in the mixer, the modes, the servos and the logic conditions is put back too. Then run "Reorder motors" once more.
- **1.5.2 does not ask, but you are not sure?** Remove the propellers and compare the motor rules of both mixer profiles in the Mixer tab: every motor must be on the same output in both. Then turn up each motor on its own in the Outputs tab.

#### Two mixer profiles: a warning that was missing in 1.5.1

This only concerns you if your flight controller uses two mixer profiles and a switch on your radio changes between them.

If that switch moved while a wizard was writing, 1.5.1 shows a window and tells you to take the power off. If an answer of the flight controller got lost during the same write, that window could be missing, and you only saw an error like "No answer to MSP…". The wizard saved nothing wrong in that case, but wrong rules could stay in the memory of the flight controller until the next power off. Saving in another tab would have kept them.

- The window now also comes after such an error.
- The Throws Wizard stays locked until this check is through.
- If the connection is so bad that the check gets no answer either, you still only see the first error.

**What to do if you are not sure, in any version:** after an error while a wizard was writing, take USB **and** battery off before you save anything in another tab. The flight controller then starts with what was saved last. Connect again and go on in the wizard.

**If you did save in another tab after such an error:** remove the propellers, open the Mixer tab and compare both mixer profiles with your model: platform type, motors and servos.

Best leave the profile switch alone until the wizard is through.

#### Armed flight controller: the wizards no longer write

This concerns a run of the Servo Wizard or VTOL wizard that was cut off, for example by a lost connection, if you then armed the model and connected again.

In 1.5.1 and earlier, the wizard could then put the old servo settings and the old mixer back while the flight controller was armed: right after connecting, when you left the wizard, or with "Abort and restore" on a VTOL. The servos could move at that moment.

- While the flight controller is armed, the wizard no longer starts to write a mixer or your old servo settings. It tells you to disarm first. This now goes for "Apply" too.
- What it still does while armed is to let go: of a servo that it holds itself, and of the MANUAL mode that it has switched on. Then your radio has control again.
- If the connection was lost while the wizard was moving a servo, that surface can stay where it is until you disarm and use "Abort and restore".
- After disarming, "Abort and restore" works as before. Use it even if you have taken the power off: some flight controllers save by themselves when you disarm, and then they also keep what the wizard had written.

**In any version: disarm before you connect the Configurator.**

#### VTOL: the wizard asks before it restarts the flight controller

- **After a failed write:** if the restart takes the motor signal away from an output, the wizard now waits until you have ticked "Propeller removed". 1.5.1 restarted right after the message.

#### Other

- **Error messages** in the Servo Wizard and the Throws Wizard showed codes like `&quot;` instead of quotation marks. Names of your own channels are shown correctly as well.
- **Questions with "Yes" and "No"** now keep the window behind them locked until you answer.
- **Differential thrust:** ticking "Adjust in flight" could be interrupted by a reload of the Mixer tab if the profile switch moved at that moment. The tab now waits.

**Please keep the propellers off until everything on the bench is right.**

### Beta 1.5.1, 30 December 2026

**This is a safety update for the Servo Wizard. Please install it before you use the wizard again.** The firmware is the same as in 1.5. Coming from 1.5, you only need to install the Configurator.

#### Did you set up a model with the Servo Wizard of an earlier beta? Please check it

Installing 1.5.1 does not change what is saved on your flight controller. **Remove the propellers**, open the Mixer tab and look at the motor mixer:

- **Roll and pitch must be 0 for every motor of an airplane.** If not, the flight controller still has rules of a multicopter. Run the Servo Wizard again and apply it. If the other mixer profile has motors too, the wizard refuses to change them: then set roll and pitch to 0 in the Mixer tab yourself.
- **Two motors with differential thrust:** disconnect the Configurator, arm on the bench and give right rudder. The left motor must speed up. If the right one does, stop and run the wizard with the motor step.
- **Two mixer profiles:** look at both of them in the Mixer tab, platform type, motors and servos. If you moved the profile switch while a wizard was writing, one of them can have wrong rules.
- **VTOL:** if you once ran the Servo Wizard for a normal airplane on this flight controller, check in airplane mode which motor the throttle drives. If it is a lift motor, set up the VTOL again. The wizard points out a motor that runs in both mixer profiles, but it cannot repair this by itself, because on a tilt rotor it is right.

#### Servo Wizard: motors

- **Propellers off before a reboot that frees motor outputs.** With fewer motors than before, former motor outputs can become servo outputs, and an ESC still connected there can get about half throttle. The wizard now names these outputs where the flight controller reports them, asks you to unplug the ESCs, and waits for "Propeller removed". This also applies to "Abort and restore".
- **No multicopter values left on an airplane.** Roll and pitch are taken out of the motor rules, and you see before what changes.
- **A running motor keeps its output.** Before, the throttle of an airplane could end up on a lift motor of a VTOL.
- **No guessing which motor is left.** If the wizard does not know the sides, it locks the slider and writes no yaw. With new rules for two motors it tells you which motor counts as the left one.
- **The wizard refuses when it cannot be sure:** a gap between the motors in the mixer, motor rules it would have to change while the other mixer profile has motors too, or a motor mixer it could not read.
- "Continue" and "Abort and restore" let go of the servos first and then refuse to write while the flight controller is armed.
- **"Continue" and "Abort and restore"** of an airplane only work in the mixer profile in which you started. If you changed the mixer in between, the page tells you that "Continue" overwrites it.

#### Two mixer profiles

If a switch on your radio changed the mixer profile while the Servo Wizard or the Throws Wizard was writing, rules could end up in the wrong profile without a warning. In the simulator the Servo Wizard replaced the motor mixer and the platform type of the other profile that way, and "Abort and restore" did not bring them back.

- Both wizards now read both mixer profiles back before they save. If something is not as planned, they save nothing, and a window tells you what to do.
- If you see this window, take USB and battery off first, and do not save in any other tab before that.
- After such a flip in the Throws Wizard, a VTOL run does not start either until the flight controller had its power off once.
- Best leave the profile switch alone until the wizard is through.
- An interrupted run from an earlier beta asks you once to take the power off before you can continue or restore it.

#### Differential thrust

- If you have set up your own differential thrust in the Programming tab, the wizard names it on the last page of a model with two motors and leaves it on.
- While the other mixer profile has motors too, the wizard sets no differential thrust.
- The last page now says that the rule of this firmware steers markedly less than the plain yaw values at the same percentage. For more yaw, set a higher value.

#### VTOL

- The wizard now asks for "Propeller removed" before it reboots with the provisional mixer. "Abort and restore" releases the tilt servos first.
- If you repeat the motor step and choose "Keep order and rotation", the sides you found are kept.
- "Identify again" while armed is refused before anything is written.
- The last page now names the flight settings that Apply changes besides the mixers. The values are the same as before. Only the change of `tpa_on_yaw` was not mentioned anywhere until now, it is in the log as well.

#### Other

- **JavaScript Programming:** the tab did not open when a logic condition used itself, directly or through others. That is fixed.
- The help on "Transmitter" and "Video system" in the Radio Wizard was wrong in one point each. Corrected.

**Please keep the propellers off until everything on the bench is right.**

### Beta 1.5, 30 December 2026

**This time the firmware is new too. Please flash it**, and keep the beta Configurator and the beta firmware together. Make a backup first. Coming from Beta 1.1 to 1.4.1, switch "Full chip erase" off, then all your settings stay as they are. I have checked that in the simulator. Please check everything on the bench without propellers first.

#### If you use the Servo Wizard: please run it once again

The points below only reach your aircraft when you run the Servo Wizard again and apply it. Updating the Configurator does not change what is saved on your flight controller.

- **Butterfly and camber now switch off in failsafe by themselves.** You no longer have to save the Modes tab after the wizard. As long as they do not, the Modes tab tells you, and one click on Save there is enough.
- **Spoilers retract in failsafe.** Before, they stayed where they were when the radio link was lost. When the link is back, they follow the lever again. If you have set up your own override for the spoiler channel, the wizard leaves it alone and tells you: then the spoilers do not retract.
- **Butterfly, spoilers and spoilerons no longer move the elevator.** How much elevator an airplane needs with them differs from model to model, and a wrong value pitches it up or down. Set it on your radio if you need it, and try it high up first. Until you run the wizard again, the elevator mix of the earlier betas stays.
- **Your own servo rules:** the wizard writes the servo mixer new, as before. The last page now lists the rules that will go. Add back only those you made yourself, for example for a servo the wizard does not know. For all others it has its own rules, a second one can cancel them out.
- You can give the free channels your own names.
- On a busy computer the wizard could stop with "No arming status from the flight controller" although nothing was wrong. That is fixed.
- On a slow connection the servos could jump back in the middle of the Throws Wizard, and the values for flying could fail to be saved. That is fixed.

#### Differential thrust you can change in flight

For airplanes with two or more motors: a knob or slider on the radio sets how much the motors help with yaw. At full throttle and full rudder the outer motor runs at 100 % and the inner one at 50 %. At part throttle the outer motor speeds up as well, and the inner one never goes below 20 %. In failsafe the value from the mixer is used, even if the knob was at zero. In an emergency landing (failsafe LAND, or RTH without a GPS position) INAV runs both motors the same, so differential thrust does not help with yaw there. You find it in the Servo Wizard: "Adjust in flight" below the slider "Differential thrust". Put the knob on an RC channel of its own.

**Try it on the bench without propellers first.**

#### Head tracking with DJI Goggles 3 and N3

Your head moves the camera gimbal or a pan servo. This is the work of KyokushinPL, who has offered it to INAV ([firmware](https://github.com/iNavFlight/inav/pull/12291), [Configurator](https://github.com/iNavFlight/inav-configurator/pull/2877)). INAV has not accepted it yet.

- It works with any radio when the O4 air unit is connected to a free UART of the flight controller by its SBUS wire. F4 and AT32 boards need an inverter for that. With the DJI FPV Remote Controller 3 it works without the extra wire.
- **I have not tried it on real goggles.** All 295 boards have it.
- Before you flash a firmware without it, set `headtracker_type` to `NONE`. Otherwise the flight controller can refuse to arm.

#### Radio Wizard

- **Loiter (NAV POSHOLD) is now also in "Maiden & Tuning"**, on all seven radios with presets. Return to home and MANUAL win over it. **Do not switch it on before you fly: on the ground it starts the motor, even with the throttle closed.** In the simulator it went up to about 70 %. INAV does the same with every loiter switch. While loiter is on, the flight controller refuses to arm. Write the model and the flight controller again, both: with an older model on the radio, the switch position for ANGLE would turn on loiter.
- **FrSky X20 series (X20, X20R, X20 Pro, X20 Pro AW):** the presets "Maiden & Tuning" and "Flight & Navigation" are now there as well, with voice announcements in English or Spanish. You need Ethos 26.2 or newer. Arm lock, flight timer, stick trims and the switch warning do not exist there yet, the wizard tells you when you save. **I have checked this only in the Ethos simulator, not on a real radio.** Try every switch without propellers first.
- The wizard now warns you when a switch shares its channel with the VTOL switch.
- **Radios of your own:** a switch, pot or slider you move in the drawing now follows the mouse, also from the front to the top view. Radios with a name have fixed places. FlySky PL18EV: the controls SI and SJ are gone because the radio does not have them, and EXT1 to EXT4 are in the drawing.
- If the flight controller refuses a mode, the Configurator now tells you. Before, it said saved.

#### VTOL

- **You do not need to run the Servo Wizard again for a VTOL.** What changed only matters when you save the VTOL switch: it no longer takes a logic condition that something else still refers to, and the Modes tab refuses a new channel for it that another mode already uses.
- Differential thrust set by a logic condition works in the airplane profile only. When a transition to hover starts, it fades out within half a second; in hover and on the way back to airplane it does nothing.

#### Explanations

Nearly every choice in the wizards now has a help text that says what it does. English and German.

#### JavaScript Programming

- The tab names every logic condition it cannot show, before you save. Before, saving could delete them without a word. A logic condition for differential thrust that you made yourself is one of them. The one from the Servo Wizard stays.
- Your own overrides and conditions stay on the same side of the wizard's as before. Before, saving could move them, and in rare cases your throttle override could then win over the motor lock of the Servo Wizard. If the order cannot be kept, the tab does not save and tells you why.

#### Settings that are not in INAV

This build has settings and numbers the official INAV does not know, for example the logic operation for differential thrust (65). **Do not load a `diff all` or backup from this build into an official INAV.** INAV may use the same number for something else later. The way back is in README-TESTERS.

### Beta 1.4.1, 30 December 2026

Nothing changes in how the Configurator or the firmware works, if you have 1.4 you can keep it. New are the license texts in every download, GPL v3 for the program and the firmware and GPL v2 for the voices, and `README-TESTERS.txt` says where the source code is.

### Beta 1.4, 29 December 2026

**Only the Configurator is new. If you have flashed Beta 1.1, 1.2 or 1.3, you do not need to flash again:** the firmware is the same, `version` in the CLI still says "Beta 1.1". Coming from Beta 1.0, please flash.

#### EdgeTX radios set up with the Radio Wizard: please write the model again

**The arm lock of the models written by Beta 1.3 and the versions before it has two errors.** The arm lock is the part on the radio that only lets you arm with the throttle down.

- **If the radio restarts itself in flight, the lock was lost and the model disarmed, so the motor stops.** In 1.4 it stays armed, on radios that keep their memory during such a restart. RadioMaster Pocket, Zorro and TX12 MK2 and FrSky X7 do not, there nothing changes. On every radio it needs the throttle to have been above 10 % once in this flight, so a pure glider flight is not covered.
- **After a very short flick of the ARM switch or the throttle, the model could arm with the throttle up, or refuse to arm.** Both are gone in 1.4.

Updating the Configurator does not change the model on your radio: write it again with the Radio Wizard. **I have checked this only in a simulation of the EdgeTX logic, not on a real radio.** After you disarm, you can arm again for 5 seconds even with the throttle up, also right after landing. Take the propellers off and try arming, disarming and throttle first. "Reset session" on the radio clears the lock and disarms, so do not use it in flight.

#### VTOL with tilt rotors and rear motors: please set it up again

**Beta 1.3 and the versions before it have an error in the transition from airplane back to hover.** It is in the presets "VTOL tilt rotor, 3 motors (1 rear)" and "VTOL tilt rotor, 4 motors (2 rear)". The rear motors went to full lift about 5 seconds before the front motors had tilted up. That can push the nose down.

In 1.4 the rear motors speed up in step with the front motors tilting up. **Updating the Configurator does not change what is saved on your flight controller:** run the Servo Wizard again and apply it.

- **Check the new transition on the bench without propellers**, then try it high up and with room to land as an airplane.
- If you lose the radio link in the middle of the transition, the front motors can still be tilted for up to 1.6 seconds while the rear motors are off (simulator).
- If you had set your own transition time, it stays as it is.
- **Give the VTOL switch a channel of its own.** The Radio Wizard does not warn you yet if another switch, for example the one for RTH, uses the same channel. That switch would then also change to hover in flight. This is the same in Beta 1.3.
- Flight controllers with 512 KB flash do not have the settings for this. The wizard tells you and asks before it writes anything.

#### Servo Wizard and Throws Wizard

- The mixer presets now say "single engine" or "two engines or more". Before, it was easy to miss that a twin needs a different preset.
- With two or more motors there is a slider for differential thrust, 0 to 100 %.
- "Saving settings" stays on screen until the flight controller reboots.
- Throws Wizard: a button for each value moves the servo there and frees its slider.
- Check page: "correct" can only be switched on once the servos really stand where the check moves them.
- If the connection is lost while the wizard puts your old setup back, it offers to finish that when you connect again.

#### Modes & Radio Wizard

- ARM can be on a pot, a slider or a 6-position switch. The wizard warns you: these do not let you disarm quickly.
- The switch table of a Custom model showed "-" everywhere although the modes were set. Fixed.
- A switch can have its own channel without a mode, for example for a servo rule.
- RadioMaster TX15 with the kit for 3-position switches is in the list.
- On a VTOL, the window of a 3-position switch tells you how to use it for the VTOL switch of the Modes tab.
- The voice output is now a list: none, English or Spanish. With a preset on an EdgeTX radio, the announcements the model plays are copied to the radio together with it. The voices come from the EdgeTX sound pack.
- The wizard tells you after writing that "Reset session" on the radio disarms.

#### Other

- Programming tab: it stopped at "Waiting for data ..." when "Activate RTH" or "Activate Landing" was set. Now it shows both.

Thank you to everybody who wrote to me about 1.3. Several points in this list come from you.

### Beta 1.3, 29 December 2026

Three fixes for the Servo Wizard. **Only the Configurator is new. If you have flashed Beta 1.1 or 1.2, you do not need to flash again:** the firmware is the same, `version` in the CLI still says "Beta 1.1". Coming from Beta 1.0, please flash.

**Please check your model if one of these fits:**

- **Two wing motors, and you corrected the motors in the same run:** if you named the motors, went back with "Identify again" and named them the other way round, the first answer was saved. Differential thrust then yaws the wrong way. Run the wizard again with 1.3. To check it on the bench, **without propellers**: arm, give some throttle and move the rudder stick to the right. The left motor has to speed up.
- **"Identify again" on the motor page while the flight controller was armed:** the wizard refused, but forgot which servo is which. If you then went on after disarming, it saved a mixer without any servo rules, and no surface moved in the check. Now it keeps what you identified, and it never saves a mixer with missing surfaces.
- **VTOL, second run of the wizard:** camber and butterfly positions from the Throws Wizard went back to the defaults. Now they stay. Set them once more if you ran the wizard again after the Throws Wizard.

Also new: on a VTOL with tilting motors, the tilt servos are held in place again if you armed and disarmed during the motor step. Some missing German texts are in.

### Beta 1.2, 28 December 2026

Two fixes for the Servo Wizard and the Throws Wizard, both for rare cases on the bench while a wizard is open. **Only the Configurator is new. If you have flashed Beta 1.1, you do not need to flash again:** the firmware is the same, `version` in the CLI still says "Beta 1.1". Coming from Beta 1.0, please flash.

- **Armed while a wizard is open:** the wizards switch the model to MANUAL while they are open. If you armed meanwhile, it stayed in MANUAL. Now MANUAL goes off at once and comes back after disarming. Still: close the wizard and power cycle the flight controller, including the battery, before you fly.
- **Connection trouble while the servos are being identified:** if the wizard could not put the servo settings back, it forgot about it, and the servos stayed off center until the next power cycle. Now it remembers and puts them back when you leave the wizard.
- **Windows:** ending the built-in simulator (SITL) uses a more reliable command.

### Beta 1.1, 28 December 2026

I set up a real model with Beta 1.0 on the bench. This is what I found and changed. **Please flash the firmware again as well**, the servo autotrim is new.

**Servo Wizard**
- PWM output can be switched on in the wizard. Before, it stopped and sent you to the Outputs tab. For a VTOL you still use the Outputs tab.
- The check at the end moves every surface by the full travel you chose on the safety page (100, 175 or 250 µs), whatever its mixer weight. On a flying wing it was only half of that and hard to see. Each check starts from neutral. Spoilers, gear and free channels move by their share, because of their end stops.
- A warning appears when MANUAL is not active although the wizard needs it.

**Throws Wizard**
- A new neutral point stays where you set it after you lock it. Before, the surface went back to the old one until you saved.
- The page tells you when something is not saved yet. If you leave without saving, the old values come back.

**Radio Wizard**
- The model name is filled in for you: craft name, with MT in front for "Maiden & Tuning" and FN for "Flight & Navigation". You can change it.
- With permanent launch mode or continuous servo trim, the presets no longer use a switch position for NAV LAUNCH or SERVO AUTOTRIM. The flight controller does not offer these modes then.

**Firmware: servo autotrim**
- The endpoints move together with the neutral point. Before, trimming made the throws uneven, and they changed again after a reboot.
- The AUTOTRIM mode ignores flaps, camber and other inputs that are not stabilized. It does not trim at all if a neutral point would leave 1300 to 1700 µs.
- **Did you fly with autotrim before?** Set the endpoints once more, uneven throws from older versions stay as they are.

**Other**
- Linux: the port list no longer shows 26 ports that do not exist.
- Version 1.1 is shown in the Configurator and in the CLI (`version`).
- New hints for flashing: GPS or receiver blocking the boot loader, serial port rights on Linux.

INAV itself is the same state as in Beta 1.0.

### Beta 1.0, 28 December 2026

First public version.

## Source code and license

GPL v3, like INAV itself. Every release contains the complete changes against the INAV sources as patch files, with build instructions.

To read the code of Beta 1.6 in your browser:

- [Configurator](https://github.com/GrumpyOldNerd/inav-configurator/tree/grumpys-unofficial-beta-1.6) ([changes since 1.5.4](https://github.com/GrumpyOldNerd/inav-configurator/compare/grumpys-unofficial-beta-1.5.4...grumpys-unofficial-beta-1.6), [changes of 1.5 against INAV](https://github.com/GrumpyOldNerd/inav-configurator/commit/fce4f0271))
- [Firmware](https://github.com/GrumpyOldNerd/inav/tree/grumpys-unofficial-beta-1.5.4) ([changes since 1.5](https://github.com/GrumpyOldNerd/inav/compare/grumpys-unofficial-beta-1.5...grumpys-unofficial-beta-1.5.4), [changes of 1.5 against INAV](https://github.com/GrumpyOldNerd/inav/commit/88b243017))

INAV is made by the [INAV project](https://github.com/iNavFlight) and its contributors. This beta would not exist without their work.
