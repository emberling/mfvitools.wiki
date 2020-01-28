# mfvitools MML reference

## overview of the music systems of FF6
FF6, like most Square SFC games, uses a custom SPC700 music driver programmed in house at Square by Minoru Akao. All of these drivers share certain basic characteristics, but most aren't directly cross-compatible without major issues. Akao wrote four distinct drivers for SPC700, with various revisions; FF6 uses the third revision of the fourth Akao driver. We'll sometimes refer to this as AKAO4, AkaoSnes4, or similar.

### data structures
Each song has three distinct types of data: an instrument table, a sequence header, and sequence data. The instrument table is stored separately in ROM, while the sequence is all one unit. Custom songs may be distributed as two binary files, "inst" and "data", or as a single MML file.

The instrument table tells the game which sample ids to load into SPC memory in which program slots. Custom samples go in program $20 through $2F (maximum of 16). This table is not stored in SPC memory, so it can't be directly extracted from an SPC dump.

### sequence concepts
SPC700 has eight channels on which music and sound can play, one sound at a time per channel. In AkaoSnes, these channels are handled very simply: the header has eight pointers, one per channel. When a song starts, each channel looks up in the header where to start reading from. Whatever byte is found at that location is treated as a command, and whatever action that corresponds to gets performed. Then it just continues reading from there and performing commands. If the command is to play a note (including rests and ties), then it'll wait for however long that note lasts before continuing.

With a very few exceptions, then, each channel is just its own independent entity, unaware of anything going on in any other channels. Because of this, one of the most basic and important challenges of building a music sequence is keeping the channels synchronized - making sure one channel doesn't get ahead or behind the rest.

In most cases, sequence data will contain eight distinct regions (tracks), each corresponding to a channel, but other arrangements are possible and occasionally helpful.

Note that, also, the order in which tracks appear in a file has no bearing on which channels play those tracks. This is determined only by the track pointers in the header.

### timing
timing is based on tick intervals of 192 ticks per measure. tempo is expressed in (a very close approximation of) beats per minute. (note: most other AKAO revisions use different tempo scales.)

Tempo must be set before any notes are played, or else the SPC700 will freeze.

## core MML commands
mfvitools MML is based on rs3extool2 MML. MML files originally written for rs3extool2 should largely work in mfvitools as well, though some differences between RS3 and FF6 music formats may require adjustments.

The basic idea of using MML for FF6 is to provide a human-readable and human-editable representation of music data; in many practical terms, writing music in MML can be thought of as similar to writing SNES code in ASM. Each basic MML symbol/command corresponds directly to a command in AKAO bytecode. (The structure of AKAO bytecode maps so plainly onto a standard MML format that it's clear that the original Square music team used MML, though they would have had different symbol mappings.)

Most MML commands follow this basic structure: one character to represent the type of command it is, then a number representing the first parameter, a comma, a number representing the second parameter, and so forth. The same symbol will represent different commands based on the number of parameters after it. For example:  
`m48,18,239` (enable vibrato, delay 48, period 18, depth 239)  
`m24,1` (pitch bend next note over 24 ticks by 1 semitone)  
`m12` (raise current transpose value by one octave)  
`m` (disable vibrato)  

### 0-byte declarations
* `#WAVE 0x20 0x1F` - the WAVE declaration sets up the instrument table. The example puts the sample with id $1F into program slot $20. By convention, hex numbers are used, and must be marked with 0x. Any text that is not interpretable as a number, and any text after the first two numbers, is ignored / treated as a comment, so it is valid to write:  
`#WAVE 0x20 0x1F -- ocarina`

* `{1}` - initial track pointers are set by placing numbers within braces. 1 through 8 will set the primary track pointers, and 9 through 16 will set an alternate start position if desired (if not present, the alternate position will be the same as the primary position). Any text other than numbers within the braces is not considered (allowing headings such as `{--------------- Track 1 ---------------}` to be used). More than one number within the same set of braces will still be counted (`{1 3}` will set a pointer for both channel 1 and channel 3). If more than one of the same track pointer are found, the last one is used.
Braces can also be used as inline comments. To avoid numbers being counted as track pointers, also use single quotes: `{'1st string section'}`

* `$101` - jump pointers. Various commands allow jumping directly to a certain point in the sequence; rather than work directly with the byte locations, in MML we abstract this to these named (well, numbered) locations. Any number can be used, though it may help to be systematic about it, to avoid collisions. 101 could be used for the first measure of the first track, for instance, and 421 for the 21st measure of the fourth track. Like track pointers, in case of duplicates, the last declared in the file is used.

* `$` - infinite loop point. This is a special case of jump pointer: the next time the end track command is used (`;`), instead of stopping execution, it will jump to the infinite loop point and continue from there.

* `l16` - default length. When a note is written in MML without a specified length, the most recently set default length is used instead. When not specified, the default is 8. This is reset whenever the end track command is encountered. (This command's behavior when given a number that isn't a valid note length is undefined. Single dotted notes are valid.)

* `#` - line comment. ignores everything after it in the line on parsing. *preprocessor* statements like `#WAVE` and `#def` also use this form, so it's good practice to disambiguate true comments from any possible preprocessor directives with one or more of these techniques: start the comment after the first character of the line; put a space directly after the initial `#`; pair the comment signs (`##`).

### notes
A note on notes: Notes are single-byte commands that contain both a key and a length. Unlike some SPC formats, no octave data is stored -- there's one command for a C of a given length, one for a D, and so forth. Length *is* fully defined, with these options available:
* `1` (192 ticks)
* `2` (96 ticks)
* `4.` (72 ticks)
* `3` (64 ticks)
* `4` (48 ticks)
* `8.` (36 ticks)
* `6` (32 ticks)
* `8` (24 ticks)
* `12` (16 ticks)
* `16` (12 ticks)
* `24` (8 ticks)
* `32` (6 ticks)
* `48` (4 ticks)
* `64` (3 ticks)
Any of those can be represented in one byte. Other dotted combinations can be used, but these will use additional bytes and won't be able to increment in any durations smaller than a 64th note.

Notes are represented simply by the corresponding key (`a b c d e f g`).  
Use + for sharp and - for flat. (`a+`, `b-`)
Odd sharps and flats are allowed, but remember that octaves are NOT stored in note commands, only keys. `c-` writes a B to the file, and B is 11 semitones above C.
For a duration other than the current default, add an appropriate number after the note: `c4 d8.e16 g2 f1`
Numbers that don't correspond to an allowed note (e.g. `g17`) cause the note to be ignored entirely.

In addition to the 12 standard keys, rests and ties are also available. Rests (`r`, `r4`, etc) stop all sound in the channel and leave the channel empty for the specified period. Ties (`^`, `^4`) just advance time without stopping or starting any notes. This is useful for holding a note for a duration that's not on the standard list (`g24^16` - 20 ticks), or for processing commands in the middle of a note, such as a volume fade or pitch bend.

### bytecode-equivalent commands

## macro definitions
### macro scaling

## "percussion" macros

## other miscellaneous directives