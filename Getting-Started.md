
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

Before you can build the code, you'll need [LP4J](https://github.com/OlivierCroisier/LP4J), which is used to communicate with a Launchpad. Launchpad Pro is handled with custom classes (and Launchpad will probably be so updated eventually). Check out LP4J and run `mvn install`, and Sequence should be able to find it.

Sequence will be built into a jar file with all dependencies, in `target/sequence-1.1-shaded.jar`. You can run it using the `seq` command in the root directory of the repo. If you wish to install it somewhere else, copy the script, the jar, and the `sample.properties` file, but be sure to edit the script to point to the copied jar. If you build the code elsewhere, copy the script and jar to your Pi.

For example, copy the script, jar, and properties to your `~/bin` directory, and edit the script like this:

`#!/bin/sh`

`java -cp ~/bin/sequence-0.1-shaded.jar net.perkowitz.sequence.RunSequencer sample.properties`

# Set up the Pi

To make a fully portable sequencer, you'll want to run the Pi with no monitor or keyboard, set up so that when you turn it on it will log in and run the sequencer automatically. To set up automatic login, see [these instructions](http://elinux.org/RPi_Debian_Auto_Login). To run the sequencer on login, add the script to the end of your .bashrc (or whatever you use). If you copied the script and JAR to your `~/bin` directory, for example, add `bin/seq` to your .bashrc.

# Set up your hardware

- Plug the Launchpad into a USB port on the Pi
- Plug the MIDI interface into a USB port on the Pi
- Plug the output of the MIDI interface into your drum module, sampler, etc
- Plug the output of your main clock source into the input of the MIDI interface
- Plug in the Pi and wait

# Define your properties

Sequence looks for a properties file to define the names and ports of the MIDI devices it will use. If you wish to override the default settings, you can provide a path to a properties file as an argument. See the `seq` script in the root of the repo. 

To run Sequence, you'll probably need to edit the `sample.properties` file to provide the name of your MIDI interface. If Sequence can't find a matching device, it will print a list of the devices found. In the properties file, you can provide one or more strings (case insensitive) to match against the device name or description; all the provided strings must be found. Note that different machines may report device names and descriptions differently (and the names may be changed with midi settings), so this may take some trial and error.

If the specified device isn't found, you'll see something like this:

`Getting app settings from sample.properties..`

`Setting memory sizes..`

`Finding controller device..`

`Loading device info..`

`Found midi device: MIDISPORT 8x8/s 1`

`Found midi device: MIDISPORT 8x8/s 2`

`Unable to find controller input device matching name: Launchpad`

If the devices are found, the buttons and pads on the Launchpad will light up and you'll be ready to go!

