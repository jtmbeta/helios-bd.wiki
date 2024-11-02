# Introduction
The RetinaWISE pupillometer (Oculox Technologies, Switzerland) is a state-of-the art medical device for evaluating the pupillary light reflex. It records pupil size with infrared cameras and computer vision algorithms and it stimulates the retina with the light from six calibrated LEDs whose output can be controlled precisely. As there are only five classes of retinal photoreceptor—rods, cones (short-, medium-, and long-wavelength light sensitive) and intrinsically photosensitive retinal ganglion cells (ipRGCs)—the six LED channels can be programmed in such a way as to stimulate only one (or multiple) particular classes of photoreceptor. This technique, called silent substitution, has been used in vision science for over 30 years and is currently being evaluated for use in diagnostics and clinical ophthalmology. The purpose of this document is to outline the step-by-step process for testing participants with the RetinaWISE system and specifically with regards to running the silent substitution protocol for HELIOS-BD Part B. For more background information, consult the whitepaper and user manual. 

# Calibrating the system

# Creating the protocols

# Testing participants

The following steps outline the procedure for running the HELIOS-BD pupillometry protocol. 

1. Be sure to follow the Operational Procedure for In-Person Human Research at the School of Philosophy, Psychology and Language Sciences. You may need to email [`ppls.studies@ed.ac.uk`](mailto:ppls.studies@ed.ac.uk) to request a formal induction.
2. Before the participant arrives, turn the laptop on and log in to `pplscv01` using the password `c0lourv1510n!!!` or pin `909090`. 
3. Turn on the power to the RetinaWISE device by flicking the switch on its left-hand side and then start the software by clicking on the blue iris icon in the task bar. 
4. The RetinaWISE system has been developed as a standard ophthalmic appliance with a chin-rest to stabilize the participants head, a joystick to align the device horizontally and vertically, and a nut to adjust for interpupillary distance. Before asking the participant to take a seat, ensure the system is elevated to its halfway point by rotating the joystick accordingly.
5. Now ask the participant to enter the blackout chamber and take a seat. Do not zip up the door at this stage.
7. On the RetinaWISE software interface, click Align Patient to initiate the alignment procedure. This will cause the system to display a green light. 
8. Ask the participant to adjust the height of the chair and chin-rest until they are sitting comfortably with their chin on the rest and forehead against the support, ensuring that their eyes are level with the green light. You may need to adjust the system so they can see the light fully and clearly. Now ask the participant to adjust the focus of the light in each eye, using the sliders on the top of the device, until the image is as crisp as possible. Inform the participant to please keep their head as still as possible from now on. This is very important to ensure good quality data. 
9. Move the joystick horizontally and vertically (moving and rotating the handle) aligning the right eye of the patient in front of the device by looking at the streamed image on the User Interface Window. The aim is to place the small yellow circle at the center of the pupil first in the Right Bottom Camera and then in the Right Side Camera. 
10. Now rotate the nut placed on the right side of the Device to adjust the interpupillary distance until the left eye is detected by the software. You may need to ask participants to rotate their head position if the pupils are not level or if one eye is slightly out of focus. 
11. After completing the alignment procedure, inform participants that you will commence the dark adaptation period (their head does not need to be in position for this). Zip the participant inside the blackout chamber, draw the curtain over the door, turn off the lights and start a timer for 10 minutes.
12. After 10 minutes, it is time to run the **PIPR** protocol. Click "Load Protocol" on the user interface and choose `Protocols/HELIOS-BD/PIPR/<age>/HELIOS_PIPR_<age>.csv`, where age is the participants age. 
13. Inform the participant that you will now commence the protocol. Remind them to keep their head as still as possible, their eyes as wide as possible, and to look straight ahead throughout. Explain that they will see a series of red and blue 3s light pulses, interspersed by about 20s. 
14. Start the protocol by clicking "Start Sequence" on the user interface.
15. During the protocol, use the joystick to track the center of the participants pupil. Ideally both pupils should track well, but in practice this is rarely the case. For this protocol you should prioritize the right eye as it is this eye which is receiving the stimulation.
16. Allow the participant a break (if needed) and then load the **LMS** protocol: `Protocols/HELIOS-BD/LMS/<age>/HELIOS_LMS_SS_<age>.csv`
17. Inform the participant that you will now commence the protocol. Remind them to keep their head as still as possible, their eyes as wide as possible, and to look straight ahead throughout. Explain that the light will always be on in the right eye, that it will not change for the first 4 minutes, and that after that there will be some light pulses. Their task is to relax and look straight ahead at the black dot in the center.  
18. Allow the participant a break (if needed) and then load the **MEL** protocol: `Protocols/HELIOS-BD/MELANOPSIN/<age>/HELIOS_MEL_SS_<age>.csv`
19. Inform the participant that you will now commence the protocol. Remind them to keep their head as still as possible, their eyes as wide as possible, and to look straight ahead throughout. Explain that this protocol is similar to the previous one, only the light pulses will be slightly different. 
20. Turn on the lights and unzip the blackout chamber. Thank the participant for taking part. 
21. Access the data from `Documents/RetinaWISE/Results` and make a backup on `datastore`.
22. Turn off the system and shutdown the laptop.