# Github Setup

## 1) Overview

**In this lab, you will:** 

* Create a VMware Ubuntu 20.04 Virtual Machine
* Create a development repository in IU github called
  **ES-SPRING-2022** for shared work created by you and your partner.
* Updating your Design Documentation

## 2) Resources

**These are readings that are required as part of the lab.**

* [Pro Git Book](https://git-scm.com/book/en/v2): Chapter 1-3
* [Getting Started](docs/getting_started_in_kicad.pdf): Entire Document


## 3) Creating a Virtual Machine

You will need off campus and local access to a linux machine
(specifically one that you can direcly hook device into the USB ports
on the machine or host). This can be a physical machine or a virtual
machine. If you already have a linux machine that is in the Debian
lineage, you should be good. If you are creating a new machine, please
use Ubuntu 20.04.

If you do not already use a virtual machine manager, you can request a
free [VMware Academy
Account](https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=123961887). This
will allow you to install VMware workstation on your host machine.

Alternatively, you can use [Oracle Virtual
Box](https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=123961887). I
have found virtual box to be acceptable but can have issues with
connecting and disconnecting devices. My experience is that VMware is
rock solid in handling devices but that Virtual Box works ok. 

Once you have a virtual machine manager installed, use one of the many
online guides to creating an Ubuntu 20.04 VM for your host.

## 4) Design Team Repository

You will be working in a team of 2 people. To share design artifacts,
you should create an IU Github respository.

One partner will be creating a **private** repository called
**ES-SPRING-2022** that you will be shared the others in your team. This repository
will have the capability of pulling from the class repository to pick
up code samples and templates for each lab.

### 4.1) Creation

One partner should create a **private** repository called
**ES-SPRING-2022** on [IU Github](https://github.iu.edu). If you need
help on how to complete this task, please take a look at the following
tutorial: [article](https://help.github.com/articles/create-a-repo)).

Additionally, you should add the following users to this repository.

* **Your Partner**
* bhimebau

### 4.2) Duplication

The [course repository](https://github.iu.edu/SICE-E314/Spring-2022)
should be duplicated using the approach outlined here:
[Duplicating a Repository](https://help.github.com/articles/duplicating-a-repository).

* Change directories to a scratch area. Create a bare clone of the Spring-2022 repository using:

```bash
git clone --bare git@github.iu.edu:SICE-E314/Spring-2022.git
```

* Enter the Spring-2022 directory

```bash
cd Spring-2022.git
```

* Push this repo data to your partner shared repository relacing
  **yourreponame** with the appropriate **git@github.iu.edu**
  address. **Note: not using the correct address here is often the
  source of problems in making this work. This is the address of your
  teams repository that was created in the earlier steps.**

```bash
git push --mirror yourreponame
```

* If all went well and your shared repository has the data, you can
  remove the Spring-2022 directory because it is no longer needed.

```bash
cd ..
rm -r Spring-2022.git
```

### 4.3) Remote Setup

You will need to keep the original course repository as an upstream
  remote for your shared repository. This repository will be updated
  periodically with new lab material. Adding an upstream remote will
  allow you to keep your copy synchronized with updated lab material.

* Clone your **ES-SPRING-2022** to your home directory. (Both partners
  will need to do this)
* Add an upstream remote to your repository. (Both partners will need
  to do this)

```bash
git remote add upstream git@github.iu.edu:SICE-E314/Spring-2022.git
```

* In the future, you can pull in updates to the course repository
  using a **git pull** command directed at the **upstream** remote on
  the **master** branch.

```bash
git pull upstream master
```

### 5) Report on the Light Sensor Project 

Write a 500-750 word report based on the introduction to the light sensor project and the visit from Andrea Crain. Your report should contain the following sections. 

* Problem Statement: What is the problem that needs to be being
  addressed by the embedded system being designed?
* What are the objectives of the system ? 
* What are the constraints of the system ?
* Investigate available systems that might be used in lieu of
  designined a system. Describe the pros and cons of each system
  relative to the problem statement.
* What challenges and opportunities would be present in designing a system for this application. 
        
## 6) Turning in your work 

**REMEMBER**, you are working with your team/partner in this lab, so:

* Your team will create the design document together.
* This all should be committed and pushed to your team repository. 
* Grab a link to the commit containing your updates. To located this
  link, click on the number on the commit link at the top of you
  github project. This will take you to a list of your commits. Click
  on the hash number for the commit that contains the submission
  files. Submit the URL to canvas for the assignment. Both partners
  should submit this link for the team's submission.
  
The URL will look something like the following: 
  
```bash
https://github.iu.edu/SICE-E314/Spring-2022/commit/1247bbd3f75f1d5cdf9aafd13db52de9405310df
```

Notice that the commit's unique has 

### 7) How this assignment will be scored:

* Github Repository
  * Repo set up correctly
  * **SUB-TOTAL [40]:**

* Design Document
  * Section 4 drafted
  * Appendix B drafted
  * **SUB-TOTAL [60]:**

**TOTAL [100]:**


