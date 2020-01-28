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

## core MML commands
### 0-byte declarations
### bytecode-equivalent commands

## macro definitions
### macro scaling

## "percussion" macros

## other miscellaneous directives