TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# NVME Command Server and Performance Tester Overview
For this project, we will be implementing a program that can accept clients over TCP/IP that allows the user to do various operations on an SSD, including a built-in performance testing suite. The program will allow a user to do various simple operations on the NVME drive (SSD in our case) concurrently from many clients. When performance testing, other operations will be disallowed (unless otherwise specified, stretch goal?) to maintain the integrity of the performance results.


TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.
![alt](Wiki_Files/Project_Diagram.jpg)
The goal is to implement at least the commands listed above. We want to give the user the ability to read and write from arbitrary LBAs and namespaces, ideally without mounting the SSD as a filesystem. In addition to the basic commands, we want to implement a second suite of commands that allow us to test the performance of the drive/system in a manner similar to the existing flexible IO ([FIO](https://fio.readthedocs.io/en/latest/fio_doc.html)) tool.

The motivation behind the project stems from Zane's experience in the storage industry and desire to learn more about the NVME standard and interfacing with SSDs on a Linux system. Likhita is interested in measuring the drive's performance and learning more about interfacing with SSDs with NVME.

The goals are to bring up the hardware system with the SSD, flash a buildroot image, and implement our programs. For the socket server, Zane would like to implement a high-concurrency interface that supports many user operations in a queue, and look into implementing an elimination/shortcut path for a read-after-write at the same address for data contained in the write, without having to go to the SSD.


# Target Build System
We intend to use BuildRoot for this project.

# Hardware Platform
We intend to use a [RaspberryPi 5](https://www.raspberrypi.com/products/raspberry-pi-5/), [M.2 Hat](https://www.raspberrypi.com/products/m2-hat-plus/), and [Samsung NVME SSD (512GB)](https://www.amazon.com/dp/B0BDWCC47L). 

We can boot from a Micro SD card (32GB) with our Linux Image. We will also look into ways of flashing the SD card without having to take it out, flash it, and then reinstall it.

We already have all the hardware in hand and will not need to borrow anything. 

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

[Linux NVME Driver](https://nvmexpress.org/drivers/linux-driver-information/)
Maybe FIO directly for perf as an option


# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

We will start with the multithreaded aesdsocket application as a starting place for the command interpreter. This piece of software will then call into our translation layer for NVME and issue commands directly to the drive. No further development for device drivers should be needed.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

The new content will be learning how to interface with a block device (SSD) and how to use the Linux NVME driver to create a cool new application.

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [[Shared AESD Wiki Repo](https://github.com/cu-ecen-aeld/final-project-zanemcmorris)]

The threaded command interpreter code will be hosted in a repository at [[Zane's Private Repo](https://github.com/zanemcmorris/AESD_Final_Project)]

The performance interface and code will be hosted in a repository at [TBD] (Likhita's repo)

# Group Overview
## Team project members:

### Likhita Jonnakuti
Performance, hardware interfacing

### Zane McMorris
Socket server, software interfacing

# Schedule Page
TBD: Include link to shared schedule wiki page below.