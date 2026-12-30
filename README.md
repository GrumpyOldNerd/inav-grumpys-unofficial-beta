# INAV Configurator: Grumpy's Unofficial Beta

> [!CAUTION]
> ## Safety, all betas up to 1.5
> **Remove all propellers before you change the mixer or start the Servo Wizard, not only when it asks for it.**
>
> - **Fewer motors than before:** Disconnect the ESCs from outputs you no longer use as motors. After the reboot these outputs can drive servos, and an ESC there can get about half throttle.
> - **Two motors with differential thrust:** Do not skip the motor step ("Keep order and rotation"). With right rudder, the left motor must speed up.
> - **Flight controller used on a multicopter before:** In the Mixer tab use "Load and apply", not only "Save and Reboot". The roll and pitch sticks must not change the motor speed.
> - **Flight controller with a VTOL mixer:** Do not run the Servo Wizard for a normal airplane on it. In airplane mode the throttle can then drive a lift motor.
>
> The Servo Wizard will be fixed in the next beta.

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

**Which INAV is inside:** the firmware contains INAV 10.0 RC2 plus the INAV development state of 26 December 2026, the Configurator the state of 27 December 2026. **The final INAV 10.0 can be different** and can have bug fixes that are missing here.

**[Download the latest version](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/releases)**: Beta 1.5, see the [changelog](#changelog)

**Source code** (GPL v3): [Configurator](https://github.com/GrumpyOldNerd/inav-configurator/tree/grumpys-unofficial-beta-1.5) and [Firmware](https://github.com/GrumpyOldNerd/inav/tree/grumpys-unofficial-beta-1.5), see [license and all changes](#source-code-and-license)

> [!WARNING]
> **Coming from an earlier beta?** Please flash the firmware of 1.5. If you use butterfly, camber or spoilers, run the Servo Wizard again and apply it.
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
- **Glider modes** (Modes tab): camber (speed, neutral, thermal) and butterfly, once the Servo Wizard has set up the flaps. In failsafe they switch off and spoilers retract, if you set the model up with the Servo Wizard of 1.5.

### Servo tester

- **Servo Tester** (button next to Connect): any flight controller becomes a servo tester, to center servos and set up linkages, inside or outside of the airframe. One slider per output from S3 on, PWM and S.Bus. **Propellers off and ESCs unplugged.** It never drives S1 and S2. With a saved mixer, motor outputs stay motor outputs and may still carry their normal idle signal. Without a mixer it cannot know whether an ESC is connected to one of the outputs from S3 on.

### Firmware

- **Differential thrust you can change in flight** (new in 1.5): a knob or slider on the radio sets how much two or more motors help with yaw. In failsafe the value from the mixer is used. Set it up in the Servo Wizard. Checked only in the simulator so far.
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
   - **Coming from Beta 1.1 to 1.4.1?** Switch "Full chip erase" **off**, then your settings stay as they are.
   - **No DFU device on an F4 board?** A GPS or receiver on UART1 or UART3 can block the boot loader while it has power. Unplug it for flashing.
   - **Linux:** if the board does not show up in the port list, your user is missing in the group `dialout`: `sudo usermod -aG dialout $USER`, then log out and in again.
4. **Set up** as usual and compare the Mixer tab with your notes. **Switch on blackbox logging**, on the SD card or the flash of the board.
5. **Before the first flight, propellers off:** every surface in MANUAL and in a stabilised mode, motor order and direction, arming, failsafe. Then a range check.
6. **First flight** high enough, in the mode you know best, one new thing at a time.
7. **After the flight: [send me the log](https://github.com/GrumpyOldNerd/inav-grumpys-unofficial-beta/issues/new/choose).** Please.

The complete instructions are in `README-TESTERS.txt` in every download.

**Keep the beta Configurator and the beta firmware together.** The firmware reports version 10.0.0, but it is not that release. You recognise it by "Grumpy's Unofficial Beta 1.5" in the CLI (`version`) and "GRUMPYS UNOFFICIAL BETA" in the OSD. To go back, flash an official firmware with full chip erase and restore your backup.

## Changelog

### Beta 1.5, 30 December 2026

**This time the firmware is new too. Please flash it**, and keep the beta Configurator and the beta firmware together. Make a backup first. Coming from Beta 1.1 to 1.4.1, switch "Full chip erase" off, then all your settings stay as they are. I have checked that in the simulator. **I have not tried this version on a real flight controller yet**, so please check everything on the bench without propellers first.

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

**I have checked this only in the simulator and by measuring the outputs, with failsafe, loss of GPS and quick mode changes. A low battery I could not check there. Try it on the bench without propellers first.**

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
- Differential thrust set by a logic condition works in the airplane profile only. When a transition to hover starts, it fades out within half a second; in hover and on the way back to airplane it does nothing. **I have checked this only in the simulator.**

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

- **I have checked the new transition only in the simulator, by measuring the outputs.** Check it on the bench without propellers, then try it high up and with room to land as an airplane.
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

To read the code of Beta 1.5 in your browser:

- [Configurator](https://github.com/GrumpyOldNerd/inav-configurator/tree/grumpys-unofficial-beta-1.5) ([all changes against INAV](https://github.com/GrumpyOldNerd/inav-configurator/commit/fce4f0271))
- [Firmware](https://github.com/GrumpyOldNerd/inav/tree/grumpys-unofficial-beta-1.5) ([all changes against INAV](https://github.com/GrumpyOldNerd/inav/commit/88b243017))

INAV is made by the [INAV project](https://github.com/iNavFlight) and its contributors. This beta would not exist without their work.
