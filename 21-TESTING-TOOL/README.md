# TESTING TOOL

## Summary
- Equipment for automatic cables, harnesses and peripherals testing
- Tool for on-field maintenance and manufacturing technicians
- Versatile device capable of being powered by a DC source or a portable battery
- 4-layer 17 x 17cm PCB with more than 500 components
- 30 batch produced for end use on final customer operations

## Description
This tool, developed for the team’s internal use, presented some interesting challenges in terms of functionality. The idea was to have a single device, as portable as possible, that would allow for the quick and automatic testing of as many cables and peripherals as possible used by the company’s products. The goal was for this tool to reduce the time spent by field technicians and manufacturing staff when they needed to test, replace, repair, or validate a part. Ultimately, the device did reduce the time technicians spent on these routine tasks by up to 30%, but it took two iterations to get there. This was the first prototype, which I assembled by hand myself:

![alt text](prototype.jpeg)

This device was also designed to be easy to use and intuitive enough for people without a technical background to operate it. This initial design used components that were easy to assemble and an ESP-32, chosen for its ease of programming and integration via Wi-Fi or Bluetooth with dashboards for monitoring and reporting the tool’s usage. The first prototype was 80% functional; however, there were issues with PCB manufacturing, the placement of some components was suboptimal, and several important cables and peripherals could not be tested. This led to the next revision, which by that point was already PCB Revision 5 (following four design reviews). This version, with its final finishes and the availability of ports that allowed for testing more than 50 cable references and over 10 peripherals, including motors, actuators, lights, fans, etc. made this prototype the final version that was batch-produced.

![alt text](manufactured.jpeg)

Finally, after manual assembly and validation of the first prototype, followed by redesign, intensive testing (the image here shows the laboratory test setup for this board), and feedback from the internal team, which allowed us to refine and improve the firmware and user interface, the product was released for use by end users in the field. From that point on, all feedback received becomes part of the backlog for firmware hotfixes or for a subsequent, improved version whenever the team’s needs require it.

![alt text](lab_testing.jpeg)