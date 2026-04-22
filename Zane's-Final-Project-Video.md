# Overview
This page provides an overview of <studentname's> contribution to the AESD Final Project

## Video Outline
See video [here](https://drive.google.com/file/d/1BpD8hFLLIHAbSpMeEqJ96prNKPxsRD4h/view?usp=drive_link)

## The video demonstrates:
Set up the NVMe socket server
Connecting to the server using NC
Showing user interface features, such as creating partitions and writing data to them
Brief showcase of performance testing capabilities

## Challenges
My most difficult challenge when implementing this project were:
Finding an appropriately sized scope for the project. Once we found out that we couldn't make NVME namespaces the project shifted towards a minimal viable product rapidly.
Testing the partition write features without breaking my laptop (accidentally overwrote my partition table and lost ~3 hours trying to recover my laptop)
Researching and integrating with a new library to perform lots of the low-level functionalities. 

## Lessons Learned
I learned how to create a decent C interface so many people can work on the same project and use the same functions and return types.
I learned more about block devices and how to deal with sectors on a drive
I also learned about software incompatibilities when going from native compilation and testing over to the embedded Buildroot environment, where some packages were missing, but others were available to link to.
