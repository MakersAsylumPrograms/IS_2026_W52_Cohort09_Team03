# Makers’ Asylum, Goa – Daily Experience Log

> Documentation of the activities, skills, and project development completed from 21–27 December.

## Table of Contents

- [21 December – Arrival and Introduction](#21st-december--arrival-and-introduction)
- [22 December – Introduction to the Lab and Hands-on Workshops](#22nd-december--introduction-to-the-lab-and-hands-on-workshops)
- [23 December – Digital Fabrication and Physical AI](#23rd-december--digital-fabrication-and-physical-ai)
- [24 December – Circuit Design, Prototyping and Debugging](#24th-december--circuit-design-prototyping-and-debugging)
- [25 December – Device Soldering and LoRa Testing](#25th-december--device-soldering-and-lora-testing)
- [26 December – Receiver Assembly and Code Optimisation](#26th-december--receiver-assembly-and-code-optimisation)
- [27 December – Final Testing, Laser Cutting and Prototype Preparation](#27th-december--final-testing-laser-cutting-and-prototype-preparation)
- [Overall Reflection](#overall-reflection-21st27th-december)

---

## 21st December – Arrival and Introduction

Our first day at Makers’ Asylum was relatively relaxed. We spent the day settling in and getting acquainted with our villa mates. It was a good opportunity to meet new people and get comfortable in our surroundings.

Dinner was red sauce pasta, after which we spent time together at the villa. I was staying in the top room, which eventually became our common game room. We spent the evening playing games and interacting with everyone until around 10:30 PM, after which we called it a night.

### Highlights

- Settling into the villa.
- Getting to know our fellow participants.
- Spending the evening playing games and socialising.

---

## 22nd December – Introduction to the Lab and Hands-on Workshops

We woke up at around 7:30 AM and were ready by 8:30 AM to leave for the lab.

### 10:00 AM – 11:30 AM | Introduction and Lab Tour

The day began with an introduction to Makers’ Asylum, followed by a tour of the lab. We got an overview of the different facilities, equipment and opportunities available to us. This was followed by a debriefing session.

### 12:00 PM – 1:30 PM | Group Activities

We were divided into three groups for the activities. I got the opportunity to explore woodworking, where I worked on making a stamp. This involved understanding the material and beginning to shape the different components.

For lunch, we had vada pav.

### Afternoon | Soldering and GitHub

After lunch, we moved on to soldering, where we were introduced to the process of joining electronic components. We also had a presentation on GitHub, which helped us understand how to document, organise and share our projects digitally.

The sessions continued until approximately 6:30 PM.

### 6:30 PM – 7:30 PM | Dinner and Evening

After dinner, we returned to the villa and spent time interacting with the other participants. It was a nice opportunity to get to know people outside the workshop environment.

### Key Takeaways

- Introduction to the Makers’ Asylum workspace.
- First experience with woodworking and stamp-making.
- Introduction to soldering.
- Understanding the purpose and basic use of GitHub.

---

## 23rd December – Digital Fabrication and Physical AI

The third day focused on exploring digital fabrication techniques and experimenting with physical AI.

### 3D Printing and Laser Cutting

We began with presentations introducing us to 3D printing and laser cutting. We learnt about how these technologies can be used to convert digital designs into physical objects and the different possibilities they offer for prototyping and fabrication.

### Woodworking and Power Tools

We continued working on our stamps, using power tools to finish the stamp bases and handles. This helped us further develop the physical components of our designs and gain experience working with workshop equipment.

### Physical AI – Wio Terminal and Grove Beginner Kit

We were introduced to Physical AI through interactive games and activities using the Wio Terminal and Grove Beginner Kit. This gave us an opportunity to explore how hardware, sensors and programming can interact to create responsive systems.

### 3D Modelling

We also worked on creating 3D models for our stamps. This introduced us to the digital design process and helped us understand how our physical creations could be represented and developed using 3D modelling software.

### Key Takeaways

- Understanding the applications of 3D printing and laser cutting.
- Using power tools to complete our wooden stamp designs.
- Exploring Physical AI using the Wio Terminal and Grove Beginner Kit.
- Creating digital 3D models of our stamps.

---

## 24th December – Circuit Design, Prototyping and Debugging

The fourth day was particularly hands-on and involved putting together the electronic components required for our project. A significant part of the day was spent troubleshooting and understanding how the different components worked together.

### 1. Unboxing and Knolling

We began by unboxing the packages containing the components we had selected through our Bill of Materials (BOM).

Once everything was unpacked, we performed knolling, which involved systematically organising all the components and arranging them so that everything was clearly visible and accessible.

This helped us understand the different parts we had available before beginning the assembly process.

### 2. Circuit Diagram and Breadboarding

Next, we created a circuit diagram to understand how the different electronic components needed to be connected.

We then replicated the circuit on a breadboard, allowing us to test the connections before moving towards a more permanent prototype.

### 3. Programming and Setting Up the Environment

We proceeded to upload the code we had written, with some assistance.

This involved setting up the Arduino IDE and downloading the necessary libraries. We installed the ESP32 board package by Espressif Systems and selected the XIAO ESP32-S3 as our development board.

We also spent time downloading and configuring the different libraries required for the components to communicate correctly.

### 4. Debugging and Troubleshooting

A considerable amount of time was spent identifying and resolving errors in our code.

One of the main issues was that we had accidentally downloaded RadioLib version 8. This created compatibility issues with our existing code, requiring us to make changes before we could proceed.

We had to investigate the errors, understand what was causing them and modify the code accordingly. This was an important part of the process, as it showed us that getting a prototype to work often involves repeated testing and debugging rather than simply uploading code once.

### 5. Perfboard Prototype

After resolving the major issues, we managed to get our prototype working on the perfboard.

For this initial working prototype, we used a buzzer in place of the actual LoRa receiver. The buzzer served as a temporary output component while the intended LoRa-based receiver system was still to be integrated.

Getting the prototype to work was an important milestone because it meant that we had successfully moved beyond the circuit diagram and breadboard stage towards a functioning hardware setup.

### Key Takeaways

- Understanding the importance of a Bill of Materials.
- Organising electronic components through knolling.
- Designing and interpreting circuit diagrams.
- Building and testing circuits on a breadboard.
- Setting up the XIAO ESP32-S3 and installing the required libraries.
- Understanding software compatibility issues through debugging.
- Transferring a working circuit onto a perfboard.
- Developing a prototype using a temporary buzzer in place of the LoRa receiver.

## 25th December – Device Soldering and LoRa Testing

The fifth day focused on soldering our device and testing its communication system. We began working towards making the prototype more permanent by soldering the electronic components together.

### Soldering the Device

We soldered the components of our device, moving further away from the temporary breadboard setup. This was an important step in assembling the hardware and making the prototype more stable.

### LoRa Communication and Troubleshooting

During testing, we encountered some issues with the LoRa communication, particularly with the signal passing through walls. We investigated the problem and made adjustments to rectify the issues.

This helped us understand the challenges involved in wireless communication and how the surrounding environment can affect signal transmission.

### Key Takeaways

- Soldering electronic components to assemble the device.
- Testing LoRa communication.
- Understanding how physical obstacles such as walls can affect wireless signals.
- Troubleshooting communication issues and making necessary adjustments.

---

## 26th December – Receiver Assembly and Code Optimisation

The sixth day focused on completing the receiver hardware and improving the process of uploading code to our devices.

Soldering the Receiver

We soldered the receiver components, continuing the hardware assembly of our SOS system. This brought us closer to having both the transmitter and receiver ready for testing.

### Updating the Code Using .bin Files

We also updated the code using .bin files instead of repeatedly uploading the entire programme through the usual process.

Using the compiled binary files significantly reduced the time required to update the devices. This made the development process more efficient, particularly as we were approaching the final stages of prototyping.

### Key Takeaways

- Completing the soldering of the receiver.
- Understanding the use of compiled .bin files.
- Improving the efficiency of code deployment.
- Bringing the transmitter and receiver hardware closer to completion.

---

## 27th December – Final Testing, Laser Cutting and Prototype Preparation

The seventh day was largely dedicated to testing the device, refining its functionality and preparing its physical casing for the final presentation.

### 1. Testing and SOS Button Functionality

We carried out further tests on the device and worked on refining the functionality of the SOS button on the armband.

We implemented two different button actions:

- Single press: Activates the alarm.
- Long press: Cancels the alarm.

This distinction was important because it allowed the same button to perform two separate functions, making the device more practical to operate.

### 2. Laser Cutting the Prototype Casing

We worked on creating the physical casing for our prototype using laser cutting.

We first laser-cut a cardboard version to test the design and dimensions. After checking the initial version, we moved on to cutting the acrylic casing.

Before laser cutting the acrylic, we peeled off its protective covering as part of the preparation process.

### 3. Further Testing and Filming

After assembling the different parts, we conducted additional tests to check the functioning of the device. We also filmed the prototype and its working process in preparation for the presentation.

### 4. Last-Minute Challenge

Towards the end of the day, we encountered an issue when the SOS button fell into the casing. This was an unexpected setback just before our presentation, which is scheduled for the following day.

Despite this, we had completed the main stages of assembling, programming and testing the prototype.

### Key Takeaways

- Implementing single-press and long-press functionality for the SOS button.
- Understanding how to assign multiple functions to one input.
- Creating cardboard prototypes before moving to acrylic fabrication.
- Using laser cutting to manufacture a customised casing.
- Conducting final tests and documenting the prototype through filming.
- Learning to deal with unexpected hardware issues close to a deadline.

---

## Overall Reflection (21st–27th December)

The first seven days at Makers’ Asylum in Goa have been an enriching experience, introducing us to a wide range of skills across woodworking, digital fabrication, electronics and programming. What began with getting familiar with the workspace and meeting new people gradually developed into a hands-on process of designing, building and testing a functional SOS device.

We started by exploring woodworking and creating our own stamps, while also learning about soldering, GitHub, 3D printing and laser cutting. These initial activities helped us understand the different tools and technologies available at the lab. We were also introduced to Physical AI through the Wio Terminal and Grove Beginner Kit, which gave us an opportunity to experiment with the interaction between hardware and software.

As we progressed towards our main project, we learnt how to work with a Bill of Materials, organise electronic components through knolling, create circuit diagrams and assemble circuits on breadboards. We then moved on to programming the XIAO ESP32-S3, installing the necessary libraries and transferring our working circuit onto a perfboard.

One of the most challenging yet valuable aspects was troubleshooting. We encountered issues with library compatibility, particularly with RadioLib version 8, as well as problems with LoRa communication through walls. Resolving these required patience, repeated testing and modifications to both our code and hardware. We also learnt to improve our workflow by using compiled .bin files for faster code updates.

During the final stages, we focused on making the device functional and presentable. We implemented single-press and long-press functions for the SOS button, allowing it to activate and cancel an alarm respectively. We also used laser cutting to create cardboard and acrylic versions of our casing before conducting further tests and filming the prototype.

Beyond the technical skills, the experience also involved collaborating with people from different backgrounds, sharing ideas and learning through trial and error. Working in a group showed us the importance of communication, dividing tasks and helping each other overcome problems.

Overall, Makers’ Asylum helped us understand that developing a working product involves much more than simply having an idea. It requires research, planning, designing, fabrication, programming, testing and continuous improvement. Most importantly, we learnt that mistakes and unexpected problems are an essential part of the prototyping process, and that persistence and adaptability are necessary to turn an idea into a functional product.
