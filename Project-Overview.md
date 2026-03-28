TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview -- NVME Command Server and Performance Tester
For this project, we will be implementing a program on a Raspberry Pi 5 with the M.2 hat. The program will allow a user to do various simple operations on the NVME drive (SSD in our case) concurrently from many client and start performance jobs, similar to FIO, over TCP/IP. 


TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.
![alt](Wiki_Files/diagram.jpg)
The goal is to implement at least the set of commands seen above. We want to give the user the ability to read and write from arbitrary LBAs, ideally without mounting the SSD as a filesystem. In addition to the basic commands, we want to implement a second suite of commands that allow us to test the performance of the drive/system in a similar fashion as the existing flexible IO ([FIO](https://fio.readthedocs.io/en/latest/fio_doc.html)) tool.


# Target Build System
We intend to use BuildRoot for this project.

# Hardware Platform
We intend to use a [RaspberryPi 5](https://www.raspberrypi.com/products/raspberry-pi-5/), [M.2 Hat](https://www.raspberrypi.com/products/m2-hat-plus/), and [Samsung NVME SSD (512GB)](https://www.amazon.com/dp/B0BDWCC47L). 

We can boot from a Micro SD card (32GB) with our Linux Image. We will also look into ways of flashing the SD card without having to taking it out, flashing, and then re-installing.

We already have the hardware in hand and will not need to borrow anything. 

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

[Linux NVME Driver](https://nvmexpress.org/drivers/linux-driver-information/)
Maybe FIO


# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

We will start with the multithreaded aesdsocket application as a starting place for the command interpreter. This piece of software will then call into our translation layer for NVME and issue commands directly to the drive. No development for device drivers should be needed.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

The new content will be learning how to interface with a block device (SSD) and how to use the Linux NVME driver. 

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

None.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [[Shared AESD Wiki Repo](https://github.com/cu-ecen-aeld/final-project-zanemcmorris)]

The threaded command interpreter code will be hosted in a repository at [[Zane's Private Repo](https://github.com/zanemcmorris/AESD_Final_Project)]

The performance interface and code will be hosted in a repository at [TBD] (Likhita's repo)

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

### Likhita Jonnakuti
Performance, hardware interfacing

### Zane McMorris
Socket server, software interfacing

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.