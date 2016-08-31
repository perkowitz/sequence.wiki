# Overview

Sequence is organized as follows. For the numbers of sessions, patterns, etc. I provide the default formatted numbers in Sequence. These numbers can be changed, though the UI might not support other values without code modifications.

- The entire memory can be saved to and loaded from files. Directly from the UI, 8 files can be saved and loaded, but files can be copied and renamed from the Unix command line. 

- A memory contains 16 sessions.

- A session contains 16 patterns and 8 special patterns called fills. 

- A pattern consists of 16 tracks. A track specifies a MIDI channel and note number to control. Each track can be muted or unmuted.

- A track consists of 16 steps. Each step can be on or off, and has an associated velocity value.

- Memory includes data like the currently selected session, pattern, and track and the mute/unmute state of the tracks.

- This manual describes Sequence as implemented with a Novation Launchpad interface. The code should be adaptable to other devices (Launchpad Pro, Monome, etc).

# Interface basics and Views

The Launchpad consists of an 8x8 grid of pads along with rows of 8 buttons along the top and right side. The pads and buttons can be colored red, green, orange, and yellow in varying intensities. Generally speaking, the top buttons are for main settings and functions, the right buttons are for setting values (e.g. tempo and velocity) and the grid is broken up into sections for selecting and editing sessions, patterns, tracks, and steps.

Sequence has two main views: the drum view and the settings view. The view defines exactly what the buttons and pads do and what is displayed there. The drum view is for selecting and editing patterns, tracks, and steps. The settings view is for loading and saving files, selecting sessions, and changing global settings like tempo.

Sequence uses the Launchpad's limited color palette to convey status as much as possible. Generally speaking, bright green or orange indicate that something is selected or playing, while dim red and green tend to indicate something in a normal state or disabled. Mode buttons mostly toggle between dim red (off) and bright green (on/selected). Different sections default to different colors as a reminder of functionality; specific color states will be described in the below sections.

# Triggers, reset, and clock sync

In its internal logic, Sequence runs on a series of clock triggers. Each trigger advances to the next step, and Sequence then plays whatever notes are enabled for that step. A special reset trigger tells Sequence to return to the first step. Sequence can be run in three clock modes: internal, MIDI clock, and MIDI trigger. Each of these is translated into internal triggers in a different way. The clock modes can be enabled/disabled in the settings view. All three can be enabled simultaneously, with potentially weird results.

## Internal clock

In internal clock mode, Sequence computes the clock interval based on the set tempo, and sends a trigger at every interval. Sequence counts triggers as it goes, and every 16 triggers it sends a reset. When used with jump mode (see the Steps section below), this ensures that the sequence will always snap back to its basic pattern on the next measure. Tempo can be set by tapping the tempo button and using the value buttons. The 8 value buttons correspond to tempos from 100 to 128 in 4-bpm increments; sorry, that's all we get right now.

## MIDI clock

In MIDI clock mode, Sequence will start and stop with those MIDI signals and follow received MIDI tempo. Standard MIDI clocks are sent as 24 pulses per quarter note. Sequence is hard-coded to generate an internal clock trigger on every 6th clock tick, or one 16th note. This can't currently be changed. As with internal clock mode, Sequence counts triggers and sends a reset on every 16th trigger. When stopped and started, Sequence will start over at the beginning of the first pattern in the current pattern chain; Sequence does not understand "continue".

## MIDI trigger

In MIDI trigger mode, Sequence interprets an incoming MIDI note as a trigger and advances to the next step each time it receives that note (currently fixed to note #36 on channel 16). A reset trigger is indicated with high velocity (greater than 110), while lower velocities are a regular trigger. In trigger mode, of course, a trigger need not be sent on every 16th note, resets may be sent every 4th measure, every beat, or left out entirely, and Sequence can be made to swing by swinging the triggering sequence. With jump mode, decreasing or removing the resets can allow more free-flowing rhythms. Note that, though Sequence does not allow pattern lengths other than 16, resets can be used to effectively create other lengths.

# Value buttons

The eight round buttons on the right side of the Launchpad are used for setting numeric values in various contexts. The eight buttons represent eight values in the relevant numeric range, with the lowest value at the bottom and highest value at the top. When a step is selected (by tapping it in either mute mode or velocity mode), the value buttons set the velocity of that step. In tempo mode, the buttons select a velocity value between 100 and 128 (that's it, sorry). When a fill pattern is selected, the value buttons select the pattern's probability of playing. When editing velocity, the value buttons turn red; when editing tempo, they are green; and when editing fill probability, they are orange.

# Drum view

Drum view is for editing patterns, fills, tracks, and steps.

![Drum View](images/seq-drum-view.png)

## Buttons and mode pads

In drum view, the eight buttons along the top have the following functions: pattern edit, unused, tempo, play/stop, save, drum view, settings view, and unused. Pattern edit is described in the Patterns section below. To set the tempo, hold down the tempo button and select tempo using the value buttons. Play/stop starts and stops the sequencer when internal clock is enabled. Save will save the current state of the memory to the last selected file (as described in the Settings section below); it is useful for doing a quick save while editing. The drum and settings view buttons are for toggling between those two views. 

The fourth row in drum view is for the track and step mode buttons, which are described in the Track and Step sections below. Both the top buttons and these mode buttons are bright green when active and dim red otherwise.

## Patterns

Patterns occupy the first three rows of the grid in drum view. The top two rows are base patterns, and the third row are fills. 

### Base patterns

To select a base pattern, simply tap it. If Sequence is playing, the pattern will begin when the current measure finishes. To select a chain of patterns, hold down the first and last pattern at the same time. In both cases, the new pattern won't be selected until you release the pads (unlike with most other functions). When multiple patterns are chained, they will cycle in order. Whatever pattern is currently playing will be selected for editing with the track and step pads. To fix editing to a single pattern, tap the pattern pad while holding down the `pattern edit` button. Whenever a new pattern or pattern chain is selected for playing, editing will default back to the playing pattern.

### Fills

Each fill pattern has a fill interval; when enabled, the pattern will play every time that many measures play. For example, if the pattern's interval is four, the fill pattern will play every fourth measure. Note that fills will replace chained base patterns; if a 4-pattern chain is selected and a fill with an interval of 4 is enabled, the fourth measure of the chain will always be replaced by the fill. The eight fill patterns currently have fixed intervals; from the left, their intervals are 2, 2, 4, 4, 8, 8, 16, 16. 

If two fills with the same interval are enabled, Sequence will randomly choose between them when their interval comes up. If two fills with different intervals come up at the same time, the one with the longer interval will be chosen. For example, if we select a chain of four base patterns B1, B2, B3, and B4 and enable three fill patterns F1, F2, and F3 with intervals of 4, 8, and 16 respectively, the pattern play order will be: B1, B2, B3, F1, B1, B2, B3, F2, B1, B2, B3, F1, B1, B2, B3, F3. Note that B4 never gets played. Sequence counts measures from when it was last started and uses those counts to determine when to play the fills; selecting new base patterns will not change when the fills will play.

Fills can also have a play probability. When the probability is less than 1, the original base pattern will sometimes play instead. If F1 has a probability of 0.5 in the above example, F1 and B4 would be played in that slot about equally. 

Fills can be enabled/disabled by tapping their pads. To edit a fill, hold down the pattern edit button and tap the fill pad. After selecting a fill for editing, the value keys will turn orange and can be used to set the fill probability. 

### Colors

The pattern currently selected for editing will be orange; if it is also currently playing, it will be bright orange. Chained patterns that aren't currently playing or selected will be red. The currently playing pattern, if it's not selected, will be bright green. All other patterns will be dim green. Colors for fills are similar, except that red indicates an enabled fill.

## Tracks

Tracks occupy the 5th and 6th rows of the grid. Track editing has two modes, selected by the `track mute` and `track select` mode pads. In mute mode, tapping a track pad toggles its mute/unmute mode without selecting it for editing. In select mode, tapping a track pad selects it for editing and displays the track's steps on the step pads. 

Each track corresponds to a single note value sent on a certain MIDI channel. At present, the channel for all tracks is hard-coded to 10. The note numbers are arranged as a keyboard, with the white keys in row 6 and the black keys (and a few extras) in row 5. The note numbers for row 6 are: 36, 38, 40, 41, 43, 45, 47, and 48. The note numbers for row 5 are: 49, 37, 39, 51, 42, 44, 46, and 50. 

### Colors

Muted tracks are black; unmuted tracks are dim red. When a note is played on a track, it will blink briefly, green if the track is unmuted, dim orange if it is muted. The selected track will be bright orange if it is unmuted, yellow if it is muted.

## Steps

Steps occupy the 7th and 8th rows of the grid. Step editing has four modes, selected by the step mode pads: mute, velocity, jump, and play. In mute mode, tapping a step button toggles that step in the track and selects it for velocity editing. In velocity mode, tapping a step selects it for velocity editing without toggling the step's mute state. When a step is selected, the value buttons will display the velocity, and pressing a button will set a new value. Eight velocity values are available, ranging from 15 to 127 in increments of 16.

In jump mode, the sequencer will play that step on its next clock tick, advancing normally from there. The sequence will reset to the first step at the next reset. In play mode, the corresponding sound will be played immediately (not quantized). 

# Settings view

Settings view is for loading sessions, saving and loading the memory to file, and making clock sync settings. 

![Settings View](images/seq-settings-view.png)

## Buttons

In settings view, the eight buttons along the top have the following functions: unused, unused, unused, play/stop, unused, drum view, settings view, and unused. Play/stop starts and stops the sequencer when internal clock is enabled. The drum and settings view buttons are for toggling between those two views. 

## Sessions

Sessions occupy the 1st and 2nd row in settings view. Tap a session to switch to it at the end of the current measure. The current session is bright orange; all others are dim orange.

## Load

Loading is done with the 3rd row. Tap one of the 8 pads to load the corresponding file. If the file does not exist, a new, completely empty set of sessions, patterns, tracks, and steps will be created. The current file will be shown in bright green, others in dim green. The current file is considered to be the last file either loaded or saved. On startup, Sequence will always load the first file.

## Save

Saving is done with the 4th row. Tap one of the 8 pads to save the current state of memory to that file. The current file will be shown in bright red, the rest in dim red. 

Files are named `sequencer-0.json` through `sequencer-8.json` in the file system. They may always be copied, renamed, and so on, allowing the user to create backups or share sequence data across multiple machines. On save, a backup file will be created, though a later save will replace the previous backup (i.e. Sequence does not save every single version, just the previous one).

## Clock mode

The rightmost three pads on the eighth row are used for enabling the various clock modes. The first is internal clock, the second MIDI clock, and the third MIDI trigger. Bright green indicates enabled, and dim red disabled. Multiple modes can be enabled, which may cause odd behavior. 
