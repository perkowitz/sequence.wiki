
For these instructions, I'll assume basic familiarity with Unix and the ability to find and install standard tools.

# Hardware

- Raspberry Pi, with 2 free USB ports (3 if you want to add USB wifi for remote login).
- Novation Launchpad (may work with Launchpad S or Mini, but untested).
- USB MIDI interface (e.g. MidiPlus Tbox 2x2)

# Build the Code

Clone the git repo into your src directory (or wherever you like), and then build the project. You can build the code directly on the Pi, or build it elsewhere and copy it over.

`> mkdir ~/src`

`> cd ~/src`

`> git clone git@github.com:perkowitz/sequence.git`

`> cd sequence`

`> mvn package`

The code will be built into a JAR file with all dependencies, in `target/sequence-1.0-shaded.jar`. You can run it using the `seq` command in the root directory of the repo. If you wish to install it somewhere else, copy the script and the JAR, but be sure to edit the script to point to the copied JAR. If you build the code elsewhere, copy the script and JAR to your Pi.

For example, copy the script and jar to your `~/bin` directory, and edit the script like this:

`#!/bin/sh`

`java -cp ~/bin/sequence-1.0-shaded.jar net.perkowitz.sequence.RunSequencer`

# Set up the Pi

To make a fully portable sequencer, you'll want to run the Pi with no monitor or keyboard, set up so that when you turn it on it will log in and run the sequencer automatically. To set up automatic login, see [these instructions](http://elinux.org/RPi_Debian_Auto_Login). To run the sequencer on login, add the script to the end of your .bashrc (or whatever you use). If you copied the script and JAR to your `~/bin` directory, for example, add `bin/seq` to your .bashrc.

# Set up your hardware

- Plug the Launchpad into a USB port on the Pi
- Plug the MIDI interface into a USB port on the Pi
- Plug the output of the MIDI interface into your drum module, sampler, etc
- Plug the output of your main clock source into the input of the MIDI interface
- Plug in the Pi and wait

# Define your properties

Sequence looks for a properties file to define the names and ports of the MIDI devices it will use. 

_Need instructions on how to set up properties file if defaults don't work._

