# NVME Command Server and Performance Tester Overview
For this project, we will be implementing a program that can accept clients over TCP/IP that allows the user to do various operations on an SSD, including a built-in performance testing suite. The program will allow a user to do various simple operations on the NVME drive (SSD in our case) concurrently from many clients. When performance testing, other operations will be disallowed (unless otherwise specified, stretch goal?) to maintain the integrity of the performance results.

<img width="646" height="401" alt="AESD_Final_Project_Final_Diagram" src="https://github.com/user-attachments/assets/5b9b3e35-f891-4642-b80f-0a80c621c969" />

The goal is to implement at least the commands listed above. We want to give the user the ability to read and write from arbitrary LBAs and namespaces, ideally without mounting the SSD as a filesystem. In addition to the basic commands, we want to implement a second suite of commands that allow us to test the performance of the drive/system in a manner similar to the existing flexible IO ([FIO](https://fio.readthedocs.io/en/latest/fio_doc.html)) tool.

The motivation behind the project stems from Zane's experience in the storage industry and desire to learn more about the NVME standard and interfacing with SSDs on a Linux system. Likhita is interested in measuring the drive's performance and learning more about interfacing with SSDs with NVME.

The goals are to bring up the hardware system with the SSD, flash a buildroot image onto a microsd card, and implement our programs. For the socket server, Zane would like to implement a high-concurrency interface that supports many user operations in a queue, and look into implementing an elimination/shortcut path for a read-after-write at the same address for data contained in the write, without having to go to the SSD. For the performance path, we will seek to match some of the capabilities of fio, a mature tool with years of development.

NOTE 4/12/26: It has come to our attention that the consumer-grade drives in our systems only support a single namespace. Therefore, we will replicate the intended functionality of Namespaces with disk partitions. As such, the command names will change. The block diagram above will change in time as well.

## User Command Usage
* `driveList` -> Echoes number of drives detected or accessible by the system
* `driveFormat <args for format command>` -> Echoes status of operation (failure or success)
* `partitionList` -> Echoes current partitions on the drive
* `partitionCreate <drive> <new_partition_name> <address?> <length?>` -> Echoes status of operation (failure or success)
* `partitionDelete <partition_name>` -> Echoes status of operation (failure or success)
* `write <drive> <partition> <address>` -- `optional args <path/to/input_file> <input_file_offset> <length_of_write>`
* `read <drive> <partition> <address>` -- `optional args <path/to/output_file> <output_file_offset> <length_of_read>`
* `driveStatus <drive>` -> Echoes drive state, temperature, util %, and more to user

## Performance Command Usage
* `seqwrite <drive> <addr>` -- `optional args <lba_range> <duration_of_write>` 
* `randwrite <drive> <addr>` -- `optional args <lba_range> <duration_of_write>` 

* `seqread <drive> <addr>` -- `optional args <lba_range> <duration_of_read>` 
* `randread <drive> <addr>` -- `optional args <lba_range> <duration_of_read>` 


# Target Build System
We intend to use BuildRoot for this project.

# Hardware Platform
We intend to use a [RaspberryPi 5](https://www.raspberrypi.com/products/raspberry-pi-5/), [M.2 Hat](https://www.raspberrypi.com/products/m2-hat-plus/), and [Samsung NVME SSD (512GB)](https://www.amazon.com/dp/B0BDWCC47L). 

We can boot from a Micro SD card (32GB) with our Linux Image. We will also look into ways of flashing the SD card without having to take it out, flash it, and then reinstall it.

We already have all the hardware in hand and will not need to borrow anything. 

BUILD ROOT SUPPORT : The Raspberry Pi 5 is supported in Buildroot via buildroot-2025.02, raspberrypi5_defconfig (https://dev.to/pfs/custom-linux-image-for-raspberry-pi-5-a-guide-with-buildroot-bp3)
# Open Source Projects Used
[Linux NVME Driver](https://nvmexpress.org/drivers/linux-driver-information/)
Maybe FIO directly for performance as an option

[Buildroot Repository](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

[libparted](https://git.savannah.gnu.org/git/parted.git/)

# Previously Discussed Content
We will use the multithreaded aesdsocket application as a starting place for the command interpreter. This piece of software will then call into our translation layer for NVME and issue commands directly to the drive. No further development for device drivers should be needed.

# New Content
The new content will be learning how to interface with a block device (SSD) and how to use the Linux NVME driver to create a cool new application.

# Shared Material
N/A - No part of this project would use other coursework or work from previous semesters.

# Source Code Organization
Buildroot Repository will be hosted at [[Shared AESD Wiki Repo](https://github.com/cu-ecen-aeld/final-project-zanemcmorris)]

The threaded command interpreter code will be hosted in a repository at [[Zane's Private Repo](https://github.com/zanemcmorris/AESD_Final_Project)]

The performance interface and code will be hosted in a repository at [[Likhita's Private Repo](https://github.com/LJ0704/aesd-final-project)]

# Future Work
The performance test can be enhanced by adding advanced metrics such as IOPS (Input/Output Operations Per Second), latency measurement (average, minimum, maximum, and queue depth analysis. Additionally, features like histogram for latency distribution and error rate tracking would be more suitable for a production-grade SSD benchmarking tool.

There is also more work to be done on the user-interface side. Our goal of having a highly concurrent socket server was not met due to time constraints. Additionally, some known bugs in our interface need more attention. Luckily, none of the known bugs can cause any damage, and will only fail, and no changes will be committed to the drive. 

# Group Overview
## Team project members:

### Likhita Jonnakuti
Performance, hardware interfacing

### Zane McMorris
Socket server, software interfacing

# Schedule Page
Included link to shared schedule wiki page below.
[GitHub Project](https://github.com/users/zanemcmorris/projects/1/views/1)