INSERTMFVI is a command line tool designed to greatly simplify management of custom music in FF6 hacks. It is designed for:
* easy insertion of one song and associated samples, with no romhacking knowledge required
* easy insertion of one or a few songs for use in hacks, automatically handling necessary expansions
* simplifying management of complex song and sample libraries in large hacks (will likely require some micromanaging of data offsets)

## Basic usage

Unlike most of the other mfvitools scripts, INSERTMFVI is a full-on command line program with Unix style options. For convenience, if you don't specify any options, instead of displaying help and exiting, it will bring you to a prompt where you can type in the command line options without actually having to open a command prompt. Input and output ROM filenames will also be prompted if not specified on the command line.

Basic syntax for inserting an MML file is as follows:  
`insertmfvi -m FILENAME ID`  
where `id` is a hexadecimal number corresponding to the song ID that you want it to be inserted as. Vanilla song IDs can be found [at ff6hacking](https://www.ff6hacking.com/wiki/doku.php?id=ff3:ff3us:doc:asm:list:music).  
Example:
`insertmfvi -m ff4_cave.mml 1` would replace The Prelude (which plays on the load screen) with the specified MML.
`insertmfvi -m ff4_cave.mml 56` would insert the song into a new slot that you could call through modified maps or events, leaving the entire original soundtrack intact. This would also relocate some tables and expand the ROM, because there's not originally any room in the song table for an extra entry.

## Arguments

### File parameters
#### ROM files
* `-i FILENAME` or `--in FILENAME`: Set source ROM filename. Any variation of SNES/SFC FF6 should work, including hacks, unless the core music engine code has been moved.
* `-o FILENAME` or `--out FILENAME`: Set destination ROM filename. This defaults to creating a new file, instead of modifying the source file in place, because I want to encourage starting "fresh" when possible rather than making changes one by one. Rather than incrementally change the music as it lies in a ROM, you can incrementally change your project's sample and playlist library files and adjust the command line you use, but apply these to a clean base each time. 
#### Data import files
* `-l FILENAME` or `--list FILENAME`: Insert data according to a list file containing multiple sequence definitions, sample definitions, or both. List file format is discussed below. This argument can be specified multiple times.
* `-m FILENAME`, `-m FILENAME?VARIANT`, `--mml FILENAME`, `--mml FILENAME?VARIANT`: Insert data from an MML file, including any samples defined within it. If the MML file defines multiple variants, you can select one with by adding it to the filename after a `?`, e.g. `-m ff4_cave.mml?nat` to load the `nat` variant. This argument can be specified multiple times.
* `-r FILENAME` or `--raw FILENAME`: Insert data from a raw binary sequence file. The filename can be exact, or omit a `.bin`, or omit `_data.bin`. The script will look for a corresponding `_inst.bin` file for the instrument table, and leave it blank if none is found. This argument can be specified multiple times.
#### Paths
* `-s PATH` or `--brrpath PATH`: This path will be used as the base path for samples loaded from list files. Does not apply to samples loaded from MML files, which use paths relative to the MML file location.
* `-p PATH` or `--seqpath PATH`: This path will be used as the base path for sequences (MML or raw) loaded from list files. 
### Input file properties
* `-B XX` or `--brrcount XX`: Specify the number of BRR samples in the source ROM (default: 0x3F). May be given in decimal (no prefix) or hex (0x prefix). If not specified correctly, any custom/expanded samples in the source ROM may be lost or corrupted.
* `-f STARTOFFSET-ENDOFFSET` or `--freespace STARTOFFSET-ENDOFFSET`: Specify a (hex) range in the source ROM to treat as free space (default: 300000-3FFFFF). Relocated and added data will be placed in one of these free ranges unless another location is specifically requested. Any existing data in these locations will be erased. You can use this to repurpose the space used by replaced songs or samples (this isn't done automatically). This argument can be specified multiple times.
### Output file properties
#### Data offsets
* `-q OFFSET` or `--sequence OFFSET`: All added sequence data will be written to OFFSET in one big chunk, instead of into general free space. May cause conflicts if this overlaps with defined free space.
* `-b OFFSET` or `--brrdata OFFSET`: All added BRR sample data will be written to OFFSET in one big chunk, instead of into general free space. May cause conflicts if this overlaps with defined free space.
* `-a OFFSET` or `--metadata OFFSET`: All BRR metadata tables (loop points, tuning, and envelopes) will be written to OFFSET in one big chunk, instead of into general free space. May cause conflicts if this overlaps with defined free space.
* `-c` or `--pack_metadata`: BRR metadata tables will be stored in a more compact form. Saves a small amount of space, but makes manual hex lookups and edits more annoying. (By default each table is allotted 0x200 bytes, no matter whether that space is immediately necessary.)
#### Table offsets
* `-Q OFFSET` or `--seqtable OFFSET`: The sequence pointer table will be written to the specified offset. Offsets outside bank 05 may not work properly. Use this if freespace isn't giving you a stable location for this table. May cause conflicts if this overlaps with defined free space.
* `-S OFFSET` or `--brrtable OFFSET`: The BRR sample pointer table will be written to the specified offset. Offsets outside bank 05 may not work properly. Use this if freespace isn't giving you a stable location for this table. May cause conflicts if this overlaps with defined free space.
* `-I OFFSET` or `--inst OFFSET`: The BGM instrument tables (32-byte tables that determine which samples are loaded into which program IDs for each song, equivalent to _inst.bin files) will be written to the specified offset. May cause conflicts if this overlaps with defined free space.
#### Sound settings
* `-e XX` or `--edl XX`: Sets echo delay length for the output ROM. This value affects all sound in the game and changes the amount of memory available for samples (each level of EDL costs an additional 0x800 bytes). Can range from 0 to 15. Default / vanilla value is 5. This is not recommended for use in hack projects, only in music development (either WIPs / tests or independent SPC700 chiptunes not intended for gameplay).

## Sample import syntax
### MML
An additional MML declaration is available only when processing MML with insertmfvi: `#BRR`.

The basic form of `#BRR` is:  
`#BRR {ProgramID} {FallbackSampleID}; {Filename}, {Loop}, {Tuning}, {Envelope}`  

An example:  
`#BRR 0x23 0x74; eb-prayersaw.brr, @0x252, ^e+25, FFE0`

The first part, before the semicolon, works just like `#WAVE`, except that extraneous characters aren't cleanly ignored. The first number picks the program ID to set, and the second number is a sample ID. This sample ID is *only* used if the BRR import fails or if the MML is processed by something other than insertmfvi. If the BRR import is successful, and the imported BRR isn't a copy of an existing sample, it will be assigned the first free number as an ID. If you need to control the IDs of your samples, import them in list files.

As for after the semicolon: Filename is self-explanatory. The base path is the MML file's location, regardless of if it's being loaded directly or through a list file. Sample files must be in BRR format. There are three common variations of BRR file: no header, file length as header, and loop point as header. Any of these may be used.
### Loop specifications
Valid formats for entering loop points: (these examples all produce identical results, except the last one)
* `5202`: Raw bytes, as found in the ROM loop tables. Basic universal SPC format, as a little-endian word giving the number of bytes after the sample's start to loop to.
* `@0x252` or `@594`: A decimal or hexadecimal number giving the number of bytes after the sample's start to loop to. Values other than multiples of 9 will cause corruption.
* `@0x42bl` or `@66bl`: A decimal or hexadecimal number giving the number of BRR blocks (9 byte chunks) after the sample's start to loop to.
* `@0x420smp` or `@1056smp`: A decimal or hexadecimal number giving the number of waveform samples after the sample's start to loop to. Values other than multiples of 16 will cause corruption.
* `brr` or `inline`: Uses the value stored in the sample's two-byte header, if present and less than the total length of the sample. If not present or valid, uses 0000.

Any invalid entry will be rendered as 0000.
### Tuning specifications
Valid formats for tuning:
* `A869`: Raw bytes, as found in the ROM tuning tables. AKAO-specific format. Signed, *big*-endian 16-bit value representing a pitch multiplier. A value of 0 multiplies by 1, and the extremes range from x0.5 at 8000 to (just under) x1.5 at 7FFF. In other words, it's a range from one octave below to 7 semitones above the root note. Depending on the recording pitch of your sample, there might be two options for tuning it, one octave apart.
* `*0.6578`: Raw pitch multiplier, 0.5 to just under 1.5.
* `-7.25`: Semitones up or down from root pitch to sound at. If outside the range of -12 to about +7, will adjust to an equivalent pitch at a different octave.
* `^e+25`: Sets root note for the sample, plus or minus some cents. Add `^` before the note key if the root is above A5, or leave it out if the root is below A5. If the root is a flat or sharp, write it like this: `f+-36` (f-sharp minus 36 cents). Cents must be a one or two digit integer, or can be left out (in that case, leave out the + or - as well: `^e`, `f+`, etc.  
Note that this works differently from the root/cents tuning of the SoundFont2 file format and some others. Here, both root and cents apply to the root note (i.e. higher number -> lower output pitch at any given key). In SF2, "cents" is applied to the output pitch, and only the root key is "inverted". An SF2 tuning of 66 (F+) + 29 cents is equivalent to a mfvitools tuning of f+-29. 
### Envelope specifications
Valid formats for default volume envelopes:
* `FFE0`: Raw bytes, as found in the ROM tables. Generic SPC700 format. Bitfields arranged thus: `Gddd aaaa  sssr rrrr`. For AKAO G is always 1. See [ADSR reference](https://wiki.superfamicom.org/spc700-reference#toc-51) for values.
* `F 7 7 0`: Separated hex values for attack, decay, sustain, and release. Same format as Beyond Chaos sample definitions.
* `a15 d7 s7 r0`, `a15 y7 s7 r0`, `a15d7s7r0`, etc: Separated decimal values for attack, decay, sustain, and release.  
If you don't know what to put, `FFE0` is the basic "do nothing" envelope. It just leaves the sound on full until it stops.
## List file syntax
List files can contain both samples and sequences. Samples are defined under one of these labels: `[Samples]`, `[BRR]`, `[BRRs]`, or `[Instruments]`. Sequences are defined with `[Seq]`, `[Sequences]`, `[Songs]`, or `[Playlist]`. These are case sensitive.
### Samples
The Beyond Chaos sample definition file (tables/samples.txt) will work without edits.

Declaration format:  
`{id}: {filename}, {loop}, {tuning}, {envelope}`. Formats for these fields are the same as above. Filename can omit the `.brr`.

Example:  

     [Samples]
     40: ts40_horn, 1107, 5200, F 7 7 0
     41: fm23_halo, 7704, FFF0, FFE0
     42: ts42_celesta, @0x546, E100, a15 d7 s7 r12

### Sequences
Sequences are a little different: instead of a set list of parameters, it's just an id, a filename, and then any options you need in any order separated by commas, defined as `foo=bar`, or just `foo` for flags.

Example:  

     [Playlist]
     01: ff3_eternal, type=bin, spc, inst=ff3_eternal_wind.inst
     02: ff4_cave.mml
     03: ff5_cave, var=nat, type=m
     4C: edited_falcon_music.mml

* `type=`: file type. `m` or `mml` for mml, `b` or `bin` for raw binary. if omitted, will load any files ending in `.mml` as mml and everything else as binary.
* `spc` (flag): when loading binary files, if this flag is set, the file is loaded with a 36 byte header instead of a 38 byte header. (Binaries ripped from SPC dumps will have a 36 byte header, while binaries ripped from the ROM, produced by mml2mfvi, or found on the FF6hacking song data page will have a 38 byte header.)
* `inst=`: Set a filename to load the song's instrument table from. Default is to remove .bin, _data, or _data.bin from the sequence file if present, and then append _inst.bin, or _inst as a fallback.
* `var=`: When loading MML files, if a variant is defined with the specified name, load that variant instead of the default one.