# Autonomous Polar Rover — Drivetrain

Drivetrain work for Stanford Student Space Initiative's Polar Rover, an autonomous rover built to drive on snow and ice in extreme cold. The team is funded to deploy and test it in Alaska. I co-lead the drivetrain subteam.

Full write-up, with the CAD in the browser and the rock-strike study:
**https://shrihanmalkaram.netlify.app/projects/mars-rover-drivetrain**

## What is in this repository

STL geometry for the **version 2** motor mount assembly, the revision this repo was created for. Version 2 was partially fabricated; the full assembly did not go on the rover.

- `Component-Designs/` — bearing mount, motor-to-rail mount, hoist bracket, shaft collar, wheel hub, TPU tyre, and the 24 V brushed gearmotor it was built around
- `Full Assembly.png` — the assembled drive unit

## Where the design is now

Version 2 has no coupling between the wheel and the motor, so a rock the wheel hits is reacted by the gearbox and the motor's own bearings. Version 3 is built around fixing that.

- **Wheel — designed.** One piece of 6061 aluminium, 152 × 50 mm, roughly 350 g against the 2.6 kg wheel it replaces. The spoked disc and the grousers are waterjet-cut from plate; the band carrying the tread is a rolled aluminium sheet welded into the frame. Chevron grousers answer the traction loss measured in snow testing at Lake Tahoe.
- **Rock strike — simulated.** An explicit dynamic event in Fusion 360 with the rover's mass carried through the axle. Away from the contact the wheel sits under 50 MPa against 6061's roughly 250 MPa yield; the concentration where the rim and grouser meet the obstacle is what the next revision has to address.
- **Motor — specified and bought.** A 24 V brushless planetary gearmotor, 10 N·m at 60 rpm in a 42 mm frame, replacing the brushed one. Brushes are a wear item, and the old gearbox's grease stiffens as it gets cold, so a cold start against thickened grease can damage the motor before the rover moves.
- **Mount — in design.** It puts a bearing-supported line shaft and a flexible coupling between the wheel and the motor, so an impact is carried into the chassis and the motor sees torque.

Version 3 geometry will be added here as it is finished.
