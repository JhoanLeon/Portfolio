# BITE SENSOR

## Summary
- System for high precision strain gauge measurement
- IoT device based on ESP32 bluetooth feature
- Ultra low power consumption for battery autonomy
- Medical device designed to reduce equipment costs
- Small 2.8 x 7.1 cm PCB designed for a custom portable device mechanical enclosure

## Description

This design clearly illustrates the difference between professional PCB design and the work done by many hobbyists or even professionals who do not specialize in hardware design. The client came to us with a major problem: the device wasn’t working, they had been working on the project for several months, and the prototypes still weren’t functioning properly. Upon reviewing what the client had, we realized that the problem lay not only in a lack of clear requirements but also in the quality of the engineering work performed by the other team. Just to provide a point of reference, this was the schematic that team developed for this client:

![alt text](old_schematic.png)

Just to point out that this design never worked properly, the schematic says a lot about why. The idea behind this product was to be able to manufacture it at scale, and although it was the first iteration of the prototype, it’s clear that the design was never geared toward manufacturing. It used expensive prefabricated modules, analog circuitry that was supposed to be precision-designed but used general-purpose op-amps like the LM358s, a lack of test points, and poor judgment in component selection (do you see fuse F1 connected in to the air?).

After conducting a detailed analysis of the project’s current status, we proposed a new alternative to the client and suggested approaching the system differently. First, we selected the strain gauge model to be used, and based on that, designed the precision analog circuitry using an INA333A instrumentation op-amp. Next, we integrated Bluetooth and MCU functionality into a single SOM, such as the ESP32-S3, and finally, we correctly implemented power management with a battery charger, load switch, and voltage regulator. Here is the root page of the new 4-pages schematic:

![alt text](new_schematic.png)

Finally, this schematic is not only attractive and well-specified, but the prototypes of this new design and the testing were successful. We had already learned from the mistakes and problems the client encountered with the first design, so this new iteration drew on all that know-how and worked right away. The strain gauge’s precise measurements made it possible to implement a simple calibration algorithm and communicate with the device entirely wirelessly via a Bluetooth app. Additionally, low-power and standby modes were enabled using the same ESP32 MCU, allowing for a full charge battery life of at least 7 days of regular use. Here is the PCB, designed and field-tested:

![alt text](front_pcb.png)

![alt text](lateral_pcb.png)
