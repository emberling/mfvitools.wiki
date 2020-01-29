# Alphabetical MML command reference
This page lists all mfvitools MML symbols in alphabetical order. First non-alphanumeric symbols, then regular alphabetical symbols, then alphabetical symbols with preceding `%`.

Capital X, Y, and Z stand in for parameter values. Actual commands are given in lowercase (they are, however, not case sensitive).

| MML Representation | Bytecode | # of bytes | Description |
| --- | --- | --- | --- |
| `@X` | `DC` | 2 | Program change. Sets the current channel to use sample X. May be written in decimal (`@32`) or hex (`@0x20`). |
| `\|X` | `DC` | 2 | Program change (alternate). X is one hex digit only, and will choose the corresponding custom sample program: e.g. `\|0` = `@0x20` = `@32` => `DC 20` |
| `<` | `D7` | 1 | Increment octave / octave up. (No, this isn't a typo or backwards. It's not an arrow.) |
| `>` | `D8` | 1 | Decrement octave / octave down. (Remember how greater than / less than symbols work? Yeah, that.) |
| `[` | `E2` | 2 | Loop start. Alias for `[2`. |
| `[X` | `E2` | 2 | Loop start. Return to this point X times from the corresponding loop end command. Up to four loops can be nested. |
| `]` | `E3` | 1 | Loop end. Return to the current loop's start point unless you've already done so the appropriate number of times. If there's no active loop, then the track ends entirely. |
| `;` | `F6` or `EB` | 3 or 1 | End track. If an infinite loop point has been set, perform a hard jump to that point. If not, stop playback for this channel. |
| `;X` | `F6` | 3 | Hard jump. Resets all segment-specific data (percussion state, infinite loop point, default note length) and continues playback from jump target X. |
| `:X` | `FC` | 3 | Conditional jump. If an event trigger to advance the song to the next section has been sent since the last time this was encountered, jump to target X. If not, continue. |
| `&X` | `E8` | 2 | Set note duration. The next played note will last X ticks instead of whatever duration is specified by the note command. This only triggers once; `&48[c1]` would play a quarter note and then a whole note. |
| `jX` | `F5` | 4 | Loop break / conditional jump / jump to volta. If the current, top-level loop is on its Xth iteration or higher, the loop is cancelled and further execution jumps to after the next "end loop" (`]`) command found in the MML. This is calculated naively -- if the next end loop command isn't the end of this loop, you'll need to use the full version of this command instead (`jX,Y`) |
| `jX,Y` | `F5` | 4 | Loop break / conditional jump / jump to volta. If the current, top-level loop is on its Xth iteration or higher, the loop is cancelled and further execution jumps to the jump pointer `$Y`. Exception: if X is 1, the loop will *not* be cancelled, and the command instead functions as a conditional branch: if a loop currently exists, jump, otherwise don't. This behavior enables some odd tricks. |
| `kX` | `DB` | 2 | Set detune. X is signed and uses units of 1/16 semitone. |
| `m` | `CA` | 1 | Disable vibrato / pitch LFO. |
| `mX` | `DA` | 2 | Add to transpose. X is a signed number of semitones. |
| `mX,Y` | `C8` | 3 | Pitch slide / pitch envelope / portamento. The next played note (including continuing the current note with a tie) will start at its existing pitch and then slide upward or downward by Y semitones over X ticks. Cancelled if the note ends early. |
| `mX,Y,Z` | `C9` | 4 | Vibrato / pitch LFO. Vibrato starts only after a note is held for X ticks. Y is the rate (units unclear, not directly scaled to tempo). Z is a bitfield containing the mode and depth: `mmdd dddd`. Modes: unipolar down (0/2), unipolar up (1), bipolar (3). Max depth is half a semitone (?).|
| `oX` | `D6` | 2 | Set octave. Middle C is usually C5 here, though it depends on the sample. A5 is the origin point for tuning (a sample with tuning value of 0 will play back at its native 32kHz at A5). |
| `p` | `CE` | 1 | Disable pansweep / pan LFO. |
| `pX` | `C6` | 2 | Set pan. 7-bit value; 64 is center, 0 is left, 127 is right. |
| `pX,Y` | `C7` | 3 | Pan fade / pan slide. Move pan from the current position to Y over X ticks. |
| `pX,Y,Z` | `C8` | 3 | Pansweep / pan LFO. Pan shifts left and right repeatedly by Z units over Y ticks. X is ignored. |
| `sX,Y` | `E9` or `EA` | 2 | Play sound effect. X is either 0 or 1 and selects which bank of sound effects to choose from. Y is the id of the sound effect to play. Once the sound effect is played, the channel stops entirely. |
| `tX` | `F0` | 2 | Set tempo (in BPM, more or less). Affects all channels. |
| `tX,Y` | `F1` | 3 | Tempo fade / tempo slide. Gradually change tempo from current position to Y over X ticks. Affects all channels. |
| `u0` | `FA` | 1 | Clear output code. Effect and use unknown. |
| `u1` | `F9` | 1 | Increment output code. Effect and use unknown. |
| `v` | `CC` | 1 | Disable tremolo / volume LFO. |
| `vX` | `C4` | 2 | Set volume. 7 bit value; 0-127. |
| `vX,Y` | `C5` | 3 | Volume fade / volume slide. Gradually change volume from current position to Y over X ticks. |
| `vX,Y,Z` | `CB` | 4 | Tremolo / volume LFO.  Tremolo starts only after a note is held for X ticks. Y is the rate (units unclear, not directly scaled to tempo). Z is a bitfield containing the mode and depth: `mmdd dddd`. Modes: unipolar down (0/2), unipolar up (1), bipolar (3). Max depth ???. |
| `%a` | `E1` | 1 | Reset ADSR envelope to sample default. |
| `%aX` | `DD` | 2 | Set ADSR attack rate. range 0-15, slow to fast, 15 is instant. |
| `%bX` | `F7` | 2 | DO NOT USE. This is a legacy command for rs3extool mml support that writes an incomplete command to the bytecode sequence. |
| `%bX,Y` | `F7` | 3 | Set echo feedback (with fade / slide). Gradually change echo feedback from current value to Y over X ticks. Use X = 0 for a plain "set echo feedback". Current value persists from previous songs. This affects all channels.|
| `%cX` | `CF` | 2 | Set noise clock (0-31). |
| `%d0` | `FC` | 1 | DO NOT USE. This is a legacy command for rs3extool mml support that writes an incomplete command to the bytecode sequence. |
| `%d1` | `FB` | 1 | Legacy command for rs3extool mml support. Functions as an alias for `%i` |
| `%e0`, `%e1` | `D5`, `D4` | 1 | Disable (`%e0`) or enable (`%e1`) echo for this channel. |
| `%fX` | `F8` | 2 | DO NOT USE. This is a legacy command for rs3extool mml support that writes an incomplete command to the bytecode sequence. |
| `%fX,Y` | `F8` | 3 | Set echo FIR filter mode (with fade / slide). Gradually change echo filter parameters from current values to the target preset Y (0-3) over X ticks. Use X = 0 for a plain "set echo filter mode". Values persist from previous songs. This affects all channels. Filter modes other than 0 in FF6 tend to create audio pops and glitches.|
| `%g0`, `%g1` | `E7`, `E6` | 1 | Disable (`%g0`) or enable (`%g1`) gapless mode for this channel (legato without slur). Normally the last tick or so of any note is muted to prevent the clicks or pops caused when a sample stops playback suddenly at an arbitrary point. This mode disables these gaps, allowing smoother execution of very rapid notes at the cost of possible audio pops. |
| `%i` | `FB` | 1 | Ignore master volume for this channel. |
| `%jX` | `F6` | 3 | Hard jump. Continues playback from jump target X. Unlike `;X`, segment-specific data (percussion state, infinite loop point, default note length) is preserved -- continuing down the file from this command as read by the MML parser, not continuing from the jump target. |
| `%kX` | `D9` | 2 | Set transpose. X is a signed number of semitones. |
| `%l0`, `%l1` | `E5`, `E4` | 1 | Disable (`%l0`) or enable (`%l1`) legato mode for this channel (with slur). When new notes are encountered, instead of muting the existing note and then starting a new note, the current note continues and changes pitch to the note specified in the new note command. Sometimes functions similarly to a tie and sometimes not -- for instance, ADSR envelopes will continue the same as with ties, but vibrato timing will restart. |
| `%n0`, `%n1` | `D1`, `D0` | 1 | Disable (`%n0`) or enable (`%n1`) noise mode for this channel. |
| `%p0`, `%p1` | `D3`, `D2` | 1 | Disable (`%p0`) or enable (`%p1`) pitch modulation mode for this channel. This uses the prior channel's output (unaffected by volume, but affected by ADSR) as an FM operator to distort the current channel.|
| `%r` | `E1` | 1 | Reset ADSR envelope to sample default. |
| `%rX` | `E0` | 2 | Set ADSR "release" (sustain rate). Range 0-31, slow to fast, 0 is infinite. |
| `%s` | `E1` | 1 | Reset ADSR envelope to sample default. |
| `%sX` | `DF` | 2 | Set ADSR sustain level. Range 0-7, low to high. 0 stops decay at 12.5% original volume. 7 stops decay at 100% volume (effectively eliminating the decay step). |
| `%vX` | `F2` | 2 | Set echo volume to X. Affects all channels. |
| `%vX,Y` | `F3` | 3 | Fade / slide echo volume from current value to Y over X ticks. Affects all channels. |
| `%xX` | `F4` | 2 | Set master volume (0-255). |
| `%y` | `E1` | 1 | Reset ADSR envelope to sample default. |
| `%yX` | `DE` | 2 | Set ADSR decay rate. Range 0-7, slow to fast. |

