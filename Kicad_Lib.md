# Kicad Libraries

Kicad is installed on the linux systems in SICE. However, the
extensive libraries that are available for kicad are not
installed. This is left to the user to install in their personal
space. This approach gives the user increased control over the update of
these libraries as they are being modified continuously. 

The kicad part libraries are available from github.com. To acquire
these libraries, you will want to do the following.

* Create a directory where all of the data will be stored. It can be
  named anything that you like. One suggestion would be to name it
  kicad. Also the location of this directory is not critical. If you
  believe that you are going to be making local changes to the
  library, put it in your home directory. If you are not going to be
  making changes to the directory, you can create a nobackup space and
  add you directory there - [Creating Nobackup
  Space](https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=123962107). Nobackup
  space has a much larger quota than your home directory but is not
  back up - as the name implies:)

```bash
mkdir kicad
```

## Clones

Run the following commands:

```bash
git clone https://github.com/KiCad/kicad-symbols.git
git clone https://github.com/KiCad/kicad-footprints.git
git clone https://github.com/KiCad/kicad-packages3D.git
git clone https://github.com/KiCad/kicad-templates.git
```

## Python Script

In the symbol and footprint libraries there are two files that index
all of the symbols and footprints (Kicad reads these files from
~/.config/kicad (in personal home directory) at program startup. When
the libraries are updated, new symbols and footprints will be added to
this file. For Kicad to be aware of these items, they must also appear
in the **sym-lib-table** and **fp-lib-table** files in the
~/.config/kicad directory. So to get the new items, the new files need
to be copied from the git repositories to the .config/kicad directory.

However, kicad can locally add symbols and footprints to the global
tables in .config/kicad. To avoid overwriting these files, a script
has been created to write all of the lines of both the old
xxx-lib-table file and the new xxx-lib-table while avoiding
duplicating any lines.

The python script is available at [update_file](https://github.iu.edu/SICE-E314/Spring-2020/blob/master/kicad/update_file).

## Makefile 

A Makefile has been created that will pull the latest information from
the kicad github.com repos. It will also update the xxx-lib-table
files by calling update file. This Makefile is available at
[Makefile](https://github.iu.edu/SICE-E314/Spring-2020/blob/master/kicad/Makefile)

## Library Directory

Everything up to the kicad in the path
/nfs/nfs6/home/bhimebau/forge/kicad would be custom to your setup. I
put all of my github repositories into a directory called forge. This
is my personal convention not something that is required here.

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau/forge/kicad] $ ls
kicad-footprints  kicad-packages3D  kicad-symbols  kicad-templates  Makefile  update_file  user-templates
[bhimebau@batman:/nfs/nfs6/home/bhimebau/forge/kicad] $ 
```
## Update

Once you have cloned the repositories, copied the python script and
Makefile, and ensured that your directory is structured properly. Run
the command **make** to cause the libraries to be updated and the
xxx-lib-table files to be copied for the first time.

You will find that the library repositories are updated daily.

## Environment Variables

Prior to running kicad, you will need to set some shell environment
variables that let Kicad know exactly where the libraries are
located. The easiest way to accomplish this is to add these variables
to your **.bashrc** file.

Here is the relevant portion in my **.bashrc** file (this file is in
your home directory). **Note that the directories listed refer to base
directories such as forge which will likely not be correct for your
home directory. You should adjust these directories to the proper
place where you put the libraries.**

```bash
module load kicad/5.1.5
export KICAD_SYMBOL_DIR=~/forge/kicad/kicad-symbols
export KICAD_TEMPLATE_DIR=~/forge/kicad/kicad-templates
export KICAD_USER_TEMPLATE_DIR=~/forge/kicad/user-templates
export KIGITHUB=https://github.com/KiCad
export KISYS3DMOD=~/forge/kicad/kicad-packages3D
export KISYSMOD=~/forge/kicad/kicad-footprints
 
```


