# Overview

Sequence is organized as follows. For the numbers of sessions, patterns, etc. I provide the default formatted numbers in Sequence. These numbers can be changed, though the UI wouldn't support other values without code modifications.

- The entire memory can be saved to and loaded from files. Directly from the UI, 8 files can be saved and loaded, but files can be copied and renamed from the Unix command line. 

- Memory contains 16 sessions.

- A session contains 16 patterns and 8 special patterns called fills. 

- A pattern consists of 16 tracks. A track specifies a MIDI channel and note number to control. Each track can be muted or unmuted.

- A track consists of 16 steps. Each step can be on or off, and has an associated velocity value.

- Memory includes data like the currently selected session, pattern, and track and the mute/unmute state of the tracks.

# Interface basics and Views

The Launchpad consists of an 8x8 grid of pads along with rows of 8 buttons along the top and right side. The pads and buttons can be colored red, green, orange, and yellow in varying intensities. Generally speaking, the top buttons are for main settings and functions, the right buttons are for setting values (e.g. tempo and velocity) and the grid is broken up into sections for selecting and editing sessions, patterns, tracks, and steps.

Sequence has two main views: the drum view and the settings view. The view defines exactly what the buttons and pads do and what is displayed there. The drum view is for selecting and editing patterns, tracks, and steps. The settings view is for loading and saving files, selecting sessions, and changing global settings like tempo.

(something about color)

# Timing, measures, and reset

(Explain how we detect the beginning of a measure and how reset works)

# Value buttons?

# Drum view

## Buttons and mode pads

## Patterns

Patterns occupy the first three rows of the grid in drum view. The top two rows are base patterns, and the third row are fills. As fills are not yet implemented, we'll say no more about them for now.

To select a pattern, simply tap it. If Sequence is playing, the pattern will begin when the current measure finishes. To select a chain of patterns, hold down the first and last pattern at the same time. In both cases, the new pattern won't be selected until you release the pads (unlike with most other functions). When multiple patterns are chained, they will cycle in order. Whatever pattern is currently playing will be selected for editing with the track and step pads. To fix editing to a single pattern, tap the pattern pad while holding down the `pattern edit` button. Whenever a new pattern or pattern chain is selected for playing, editing will default back to the playing pattern.

### Colors

The pattern currently selected for editing will be orange; if it is also currently playing, it will be bright orange. Chained patterns that aren't currently playing or selected will be red. The currently playing pattern, if it's not selected, will be bright green. All other patterns will be dim green.

## Tracks

Tracks occupy the 5th and 6th rows of the grid. Track editing has two modes, selected by the `track mute` and `track select` mode pads. In mute mode, tapping a track pad toggles its mute/unmute mode without selecting it for editing. In select mode, tapping a track pad selects it for editing and displays the track's steps on the step pads. 

### Colors

Muted tracks are black; unmuted tracks are dim red. When a note is played on a track, it will blink briefly, green if the track is unmuted, dim orange if it is muted. The selected track will be bright orange if it is unmuted, yellow if it is muted.

## Steps

Steps occupy the 7th and 8th rows of the grid. Step editing has four modes, selected by the step mode pads: mute, velocity, jump, and play. In mute mode, tapping a step button toggles that step in the track and selects it for velocity editing. In velocity mode, tapping a step selects it for velocity editing without toggling the step's mute state. When a step is selected, the value buttons will display the velocity, and pressing a button will set a new value. Eight velocity values are available, ranging from 15 to 127 in increments of 16.

In jump mode, the sequencer will play that step on its next clock tick, advancing normally from there. The sequence will reset to the first step at the next reset. In play mode, the corresponding sound will be played immediately (not quantized). 

