# SharpTools

**SharpTools** is a desktop program with tools for the BASIC programs of Sharp pocket computers (PC-1245 … PC-1600, PC-E500, PC-G850 and more). One window, one tab per tool:

| Tab | What it does |
|---|---|
| **Tokenize / Detokenize** | Converts tokenized BASIC images (`.bin`) to readable text and back |
| **Renumber** | Renumbers a BASIC listing (or only a range of lines) and updates all jumps; merges two programs |
| **Line ends / EOF** | Adds the end-of-file mark SUB (1A) and switches line ends between LF and CR LF |
| **Tape files** | Takes the header and checksums off a `.tap` file (and checks them), or wraps an image into a tape file |
| **Compare** | Shows the differences between two listings, two images or a listing and an image |
| **Convert model** | Converts the display POKEs and the CALL that activates the display of a program from one pocket computer to another (PC-1401/02, PC-140x/1460, PC-1475, PC-125x, PC-126x); lists source and target statements |
| **Minify / Tidy** | Removes comments and unneeded spaces to save memory, or formats a listing so it is easier to read |
| **Program info** | Number of lines, size in bytes, variables used, which line calls which, dead jumps |
| **Basic Compiler** | Compiles a BASIC program to machine code for the PC-1260, PC-1261/62, PC-1360, PC-1403 or PC-1403H (raw binary + start-address file for Pocket Tools, optional BASIC loaders); plugin, see below |

More tools can be added as plugins (see below); the compiler *Basic Compiler* is one of them. Python 3, no extra packages.

## Changes since 0.7.2 (0.8.0)
- **`CLS` and `CURSOR` for the PC-1260.** The PC-1260 display has 2 lines of 24 characters; the compiled program keeps a 48 character
  screen image (50 bytes below the data page, only when the program uses `CLS`/`CURSOR`). `CURSOR n` (0–47; 24–47 = lower line) makes
  the following `PRINT`/`INPUT` start at that position and leave the rest of the display as it is, text that does not fit the line
  goes on in the next one; `CURSOR` alone, `CLS` (which also clears the display at once) and a program start cancel it. Without
  `CURSOR`, `PRINT` clears the display first, as before. `CURSOR` outside 0..47 stops with status 9. Checked on the real PC-1260 ROM
  display routine with the example of the PC-1260 manual (`CURSOR 4:PRINT "A"` … gives `A`, `BCDE`, `FG`, `HIJKL` where the manual
  puts them). The PC-1403 has no `CLS`/`CURSOR` (its ROM does not know them): they are refused there, as every keyword
  of the *other* model is.
- **Missing PC-1403 / 1403H functions:** `CUR` (cube root), `RCP` (reciprocal), `y ROT x` (x-th root of y, same priority as `^`),
  `POL(x,y)` (value r, angle in `Z`, r also in `Y`), `REC(r,angle)` (value x, y in `Y`), `MDF(x)` (rounds to the decimals of the
  active `USING` mask) and `MEM` (= the free bytes for BASIC below the compiled code). Values are those of the manual
  (`POL(3,8)` = 8.544003745 at 69.44395478°, `REC(12,30)` = 10.39230485, y = 6). They need real mode (chosen automatically).
- **Every model has its own keyword list** (`BASIC_KW`, taken from the ROM's keyword table / token sheet). `tests/kwcheck.py`
  checks for each model that every keyword either compiles (a sample program is compiled) or is classified as not compilable with
  a reason: PC-1403/1403H 99 keywords, 81 compile, 18 not (manual commands `CONT DELETE LIST LLIST NEW PASS RENUM RUN`, tape
  `CHAIN CLOAD CLOSE CSAVE LOAD MERGE OPEN SAVE`, calculator conversions `DECI HEX`); PC-1260 78 keywords, 68 compile, 10 not
  (`CONT LIST LLIST NEW PASS RUN`, `CHAIN CLOAD CSAVE MERGE`). On the PC-1260 the math functions, `USING` and `VAL` compile but need
  more RAM than the real machine has. A new model needs its own keyword list (`BASIC_KW`, or `"keywords"` in the JSON profile); the check then tells what is missing.
- **USING inside a PRINT list:** `PRINT "LENGTH"; USING "###.##";M;" M."` works (the mask applies from there on and stays set, like the `USING` statement); an unterminated last string (`PRINT "`) is accepted.
- **Jumps to labels:** a line may start with a label (`100 "F" PRINT "test"`); `GOTO "F"`, `GOSUB "F"`, `IF D>F THEN "F"`, `IF D>F GOTO "F"` and `ON n GOTO "A","B"` jump to it (any label text; A to Z as usual). An unknown label is a compile error with the line number.
- **`THEN` is optional** after `IF`, as in Sharp BASIC: `IF N=4 GOTO 20`, `IF N=4 PRINT "X"`, `IF N=4 GOSUB 100`, `IF A=1 B=2` compile to the same code as the version with `THEN`.
- **VAL and USING** (real and mixed mode, i.e. `--mode auto|real`; `--mode int` refuses them): `VAL(a$)` (sign, decimals, exponent; empty text gives 0), `USING "mask"`, `USING`, `PRINT USING "mask"; ...` with `#`, `.`, `^^^^` and `&` fields. Fixed in this build: USING now rounds to the mask's decimals (2.26 with `###.#` prints 2.3; it used to truncate). Both need the string library, so programs using them do not fit the 2.9 KB of the PC-1260: use the PC-1261/62 or a 1403 target (the compiler says so).
- Tests: `tests/1260/t_newstmts.py` (CLS/CURSOR on the real ROM, the new functions in real and mixed mode, refusal on the other
  model) and `tests/kwcheck.py`.
- **PC-1261/62** (one target, `--model 1261/62`; `1261` and `1262` are accepted as aliases): RAM `&4000`-`&67FF`, BASIC and machine code from `&4080`
  (memory map of the PC-1260/61/62, start address as in Pocket Tools). Code limit is the data page `&6400`, so about 8 KB of code fit. The supplied PC-1261
  and PC-1262 ROMs are both byte-identical to the PC-1260 ROM, so the display (`&800F`), key scan and printer routines and the keyword list are those of
  the PC-1260. Verified on the real ROM in the simulator with this memory map: all 37 corpus programs, the state/BRK tests and the CLS/CURSOR tests pass.
  Nothing has been tested on real hardware.
- **PC-1360** (three models: `--model 1360` = 8 KB RAM, `1360-16K`, `1360-32K`; `1360/16K` and `1360/32K` are accepted as aliases): a new profile of its own. The PC-1360 has a bitmap display (150x32 dots, 4 lines of 24 characters) and 8 ROM banks, so the compiler
  draws the text itself (5x7 font read from ROM bank 1, display RAM `&2800`), scans the keyboard with the ROM routine `&00B5` and switches the bank only while drawing. `PRINT` shows its text in line 1 and
  clears the other lines; `CLS` and `CURSOR col,line` / `CURSOR n` (0-95) / `CURSOR` work on all four lines (text is cut at the end of the screen instead of scrolling; a position outside 0-95 gives ERROR 3). RAM: the standard 8 KB card
  `&E000-&FFFF` (BASIC memory `&E030..&F9CF`); the 16 KB model uses `&C000-&FFFF` (BASIC memory from `&C030`) and the 32 KB model `&8000-&FFFF` (from `&8030`); the compiler refuses code that does not fit the chosen model and warns that more than the standard 8 KB card is needed. The size that counts is the RAM the CPU sees by PEEK/POKE/CALL (service manual, memory map for RAM cards): a smaller RAM is repeated at the lower addresses, so code loaded below the model's start overwrites itself, and with a 32 KB card plus another card (40 KB or more in total) only the card in slot 1 (the lower bank 0) is visible; the data page is `&F800`. `NAME.bin` is the bare machine code on all models (`--header` adds the 16-byte file header); it is loaded with `CLOAD M "NAME";&addr` (tested on a real PC-1360), then `CALL &addr`. The BASIC loader (`--loader`) is the alternative.
  **LCD graphics** (PC-1360 only): `PSET (x,y)[,S|R|X]`, `PRESET (x,y)`, `POINT (x,y)` (1 / 0 / -1 outside the screen), `GCURSOR (x,y)`, `GPRINT` with hexadecimal strings (literals, `A$`, `B$(n)`), numbers (patterns 0..255) and `;`, and `LINE (x1,y1)-(x2,y2)[,S|R|X][,pattern][,B|BF]` also as continuation `LINE -(x,y)`. Dots outside 0..149 / 0..31 are ignored, coordinates beyond +-32767 give the BASIC error. `CLS` clears text and graphics. The drawing is done by machine code routines of the compiler (whole display bytes for vertical lines, horizontal lines and filled boxes `BF`, Bresenham for the other lines): `PSET` takes about 1,300 and a `LINE` over the whole screen under 500,000 simulator cycles, a full `LINE (0,0)-(149,31),X,BF` fill is about 0.06 s on the real machine (the first version, written in BASIC, needed 45 s). They are not the ROM's own routines: the ROM's `PSET`/`LINE` belong to its BASIC interpreter and cannot be called from compiled code. Limit: a slanted `LINE` with a coordinate beyond -8192..8191 is not drawn (horizontal and vertical lines and boxes accept the whole range). The graphics code is added only when the program uses it (about 0.4 KB for `PSET`, about 1.9 KB with `LINE`, 2.2 KB for all graphics commands). `PAINT`, `CIRCLE`, `TEXT` and the plotter commands are refused with the reason.

  **Printer** (PC-1360, CE-126P on the 11-pin connector): `LPRINT` (same items as `PRINT`; 24 characters per line, trailing blanks dropped) and `LF [n]` (n blank lines, n a constant 0..999; the CE-126P cannot feed backwards, so negative values are refused). The program calls the ROM's own 11-pin routines of bank 4 through the bank gate (`&1283`): entries `&61` and `&64` send the select bytes `&0F` / `&20` with the printer handshake, entry `&67` sends each character (the same sequence as the ROM's printer open at `&44F9`), then CR. The runtime's internal RAM image is swapped with the ROM's while they run. Verified on the real-ROM simulator with a Python model of the CE-126P taken from PockEmul (`tests/1360/ce126_model.py`, `t_lp1360.py`: 15 cases in integer and real mode, 8 KB and 32 KB of simulated RAM; the printer receives `&0F`, the text, `&0D`). Without a printer the ROM routine raises ERROR 9 and the program stops, as BASIC does. **Not tested**: a real CE-126P, and the ROM's character conversion (letter O / digit 0 shapes) is not applied. The CE-140P (serial connector, plotter) is not supported: `GRAPH`, `LTEXT`, `COLOR`, `CSIZE`, `CROTATE`, `GLCURSOR`, `SORGN`, `LLINE`, `RLINE` stay refused.
  Verified on a simulator running the real PC-1360 ROMs: all 37 corpus programs (both RAM sizes), the CLS/CURSOR examples of the operation manual (`tests/1360/run1360.py`, `t_cursor1360.py`) and the graphics (`t_gfx1360.py`: the dots of the display RAM compared with a reference model for every statement, integer and real mode, both RAM sizes). The dot order (bit 0 = top dot of a byte) follows the ROM font and the bitmap layout; it was not compared with a real PC-1360, and `PRINT` redraws the text area, so graphics under text can be overwritten.
- **PC-1260 as a compile target** (*Target model* PC-1260, `--model 1260`). The runtime calls the PC-1260's own ROM routines
  (display `CALL &800F`, key scan `&03C1`, display on `&043B`, printer `&8021`, all from the PC-1260/61 handbooks and checked
  against the PC-1260 ROM). Everything else is native code. The PC-1260 has only about 2.9 KB of free RAM for code
  (`&5880`..`&63FF`), so only small programs fit (integer programs, short string programs); bigger programs are refused with the
  number of bytes that are too many. There is no BASIC loader for the PC-1260 (it would not fit next to the code; the tab greys the checkbox out): load the `.bin`
  through Pocket Tools (`MC2Wav --pc=1260`) with `CLOAD M`.
  The **PC-1261/62** have a BASIC loader (checkbox enabled): the loader text lives in the same RAM as the code, so its parts are cut down to what fits
  below the code (about 900 bytes of code per part for a large program, up to 1024 for small ones; `RUN` each part, `NEW`, next part, then `CALL`). The loader
  program itself has not been run on real BASIC (the same scheme as the PC-1403 loader); if the code leaves under 700 bytes free, no loader is made.
- **New models are added in a table**, not in the code: a model is one entry in `MODELS` (memory map, default data page, loader, `ldram` = loader shares the RAM with the code,
  `--pc=` name) and one in `ROM_PROFILES` (the ROM routines of the machine, key tables, stack budget). Both can also be given in a
  JSON file (`--models FILE`, or `sharp_b2ml_models.json` next to the script is read automatically); `sharp_b2ml_models.example.json`
  shows how. The *Target model* list of the tab shows every model that is defined.
- Checkbox *Create BASIC loader program(s)* in the tab, unchecked by default (`--loader` on the command line); the loader is made in parts of 1024 bytes
  (the field *Bytes per loader* was removed; `--chunk N` still exists on the command line). The *Target model* list is sorted by name.
- The data page default now belongs to the model (`&FA00` for the PC-1403/1403H, `&6400` for the PC-1260).
- The output for the PC-1403 / PC-1403H is byte for byte the same as 0.7.2 (checked on 276 compilations).

## Changes since 0.7.1 (0.7.2)
- Binary size shrunk as far as is possible in mixed mode (about 9% smaller than 0.7.0 on average, up to 16% for math-heavy
  programs): shorter jumps, real variables and constants addressed by a 1-byte offset, repeated instruction runs of the
  program and of the runtime library shared, identical routine endings kept once, compact storage of real constants
  (see *size optimisations* in the compiler section). Integer mode profits from most of these too.
- Option to choose between PC-1403 and PC-1403H (*Target model* in the *Basic Compiler* tab, `--model` on the command line):
  load address limits, loader size, printed `CLOAD M` line and Pocket Tools `--pc=` value per model

## Changes since 0.7.0 (0.7.1)
- STR$, LEFT$, RIGHT$, MID$, VAL, Strings implemented
- LPRINT does correct communication with ce-126p
- Resolved Header issue and adapted correctly to bin2wav from PocketTools
  Now it should be possible to use CLOAD M "FILE" without any address
- Binary shrinked in mixed mode
- some commands like CHAIN, MEM are not implemented

## Start

```
python3 sharptools.py
```

`sharptools.py` is the program you work with. It needs `tkinter` (included with most Python installs) and runs the other scripts for you, so keep all files in the same folder:

| File | Role |
|---|---|
| **`sharptools.py`** | **The GUI: start this one** |
| `sharp_tok.py` | Engine of the *Tokenize / Detokenize* tab |
| `sharp_renum.py` | Engine of the *Renumber* tab |
| `sharp_eol.py` | Engine of the *Line ends / EOF* tab |
| `sharp_info.py` | Engine of the *Program info* tab |
| `sharp_tap.py` | Engine of the *Tape files* tab |
| `sharp_comp.py` | Engine of the *Compare* tab |
| `sharp_rem.py` | Engine of the *Minify / Tidy* tab |
| `sharp_convert.py` | Engine of the *Convert model* tab |
| `sharptools_b2ml.py` | Plugin: the *Basic Compiler* tab |
| `sharp_b2ml.py` | Engine of the *Basic Compiler* tab (compiler and SC61860 assembler; also works on its own from the command line) |
| `b2ml_pc1403.py`, `b2ml_pc1260.py`, `b2ml_pc1360.py` | One file per model family (PC-1403/1403H, PC-1260/1261/1262, PC-1360 with 8/16/32 KB RAM): ROM profile, memory maps, BASIC keywords, key tables and the family's own assembler glue. Must stay next to `sharp_b2ml.py` |
| `icon.png` | Window icon of `sharptools.py` (optional, must be in the same folder) |

The `sharp_*.py` scripts also work on their own from the command line (see the end of this page), but you do not need that to use SharpTools.

## Using SharpTools

**Tokenize / Detokenize.** Choose *Detokenize* (binary → BASIC text) or *Tokenize* (BASIC text → binary), pick the input file and press **Run**. For detokenizing the pocket computer is detected automatically; for tokenizing choose the model (`PC-1211`, `PC-1251`, `PC-1360`, `PC-1403`, `PC-1500`, `PC-1600`, `PC-E500`, `PC-G850` …). The output name is filled in from the input name (same folder, other extension: `banana.bas` gives `banana.bin` and back). Change it if you like, or clear it to show the listing in the log instead.

**Renumber.** Choose the BASIC listing, the first line number and the step, then press **Renumber**. The output is `NAME_renum.bas` unless you change it. All jumps (`GOTO`, `GOSUB`, `THEN`, `ELSE`, `ON x GOTO/GOSUB 10,20,30`, `ON ERROR GOTO`, `RESTORE`, `RUN`, `RESUME`, `LIST`, …) follow the new numbers. Fixed names such as `GOTO "INTRO"`, the label in front of a line (`10 "A" PRINT`), strings, `REM` / `'` comments, `DATA` lines, computed jumps and hex numbers are not touched. A jump to a line that does not exist is left as it is and reported.

*Only a range of lines:* fill in **From line** and/or **To line** and only those lines get new numbers; all other lines keep theirs, and jumps to the renumbered lines follow, also from lines outside the range. The new numbers must fit between the line before and the line after the range, otherwise you get a message with the free numbers. If *First line number* is empty the range keeps its first line number.

*Merge two programs:* choose the second program under **Merge another program behind this one**. It is renumbered (from *First line number*, by default the next full hundred after the last line of the first program) and its jumps follow; the first program stays unchanged. A jump in the second program to a line of the first program stays as it is and is reported. With **Keep both numberings** nothing is renumbered, but no line number may exist in both programs. The result is `NAME_merged.bas`. A merge cannot be combined with a range.

**Line ends / EOF.** Choose a text file. **Add SUB (1A) at end of file**, **Toggle LF ⇄ CR LF**, **All → LF** and **All → CR LF** change the file in memory and show the result in the log; nothing is written until you press **Save**, which asks for confirmation and then overwrites the file. **Reload** discards the changes. A file with CR LF (also a mixed one) can be switched to LF with *Toggle* or *All → LF*.

**Tape files.** A `.tap` file is a tape recording: a 10-byte header, the program with a checksum byte after every block of 120 bytes, and an end mark. Choose *Strip*, pick the tape file and press **Run** to get the bare image (`NAME.bin`, or `NAME_img.bin` if the tape file is itself called `.bin`) that the *Tokenize / Detokenize* tab reads. The checksums are verified and wrong blocks are reported. *Check only* shows the header, the number of blocks and the result of the check without writing anything. *Wrap* does the reverse for a bare image and writes `NAME.tap`. Reading and checking works for the PC-1260 … PC-1475 and PC-1280/1360/1470/1475 tape layout (ID 70 … 73, verified on real files) and the PC-125x layout (ID 20, 21, 80); wrapping is only available for the first one, with the header `70 00 00 00 00 00 00 00 5F 14` taken from real files (on the command line `--header-from other.tap` copies the header of another tape file).

**Compare.** Choose program A and program B (a BASIC listing, a tokenized image or a tape file each; images are detected and decoded) and press **Compare**. Lines are matched by their line number: the log lists lines that are only in A, lines that are only in B and lines with the same number but different text. Tick *Ignore line numbers (renumbered program)* to compare a program with a renumbered copy of itself, or after lines were inserted or deleted: both programs are renumbered 1, 2, 3 … internally (jump targets follow) and compared line by line, and the original line numbers are shown. *Ignore spaces and case* helps when a hand-typed listing is compared with a detokenized one. Two images are also compared byte by byte (size, differing bytes with their offsets) before the listings are compared. For images the model is detected unless you choose one.

**Convert model.** Converts only what depends on the display of the pocket computer: the `POKE` statements into the display memory and the `CALL` that activates the display. The rest of the program is not touched and not checked (no keyword or screen check). Choose a listing (`.bas`) or an image (`.bin`, also a `.tap` tape file), the source model under **From** (a listing needs it, an image can leave it empty), the target under **To**, and press **Convert**. Only the pocket computers whose display addresses are known can be chosen: PC-1401/02, PC-140x/1460 (1403, 1403H, 1460), PC-1475, PC-125x and PC-126x. A two-line display (PC-126x, PC-1475) can only be converted to another two-line display, so choosing PC-126x as **From** selects PC-1475 as **To** and the other way round; the one-line models convert among each other.

- If the program has no `POKE` into the display memory and no activation `CALL`, only a message is shown and no file is written.
- A `POKE` into the display memory is moved to the address of the same line, display position and column on the target. The models have different address blocks (PC-1403 six, PC-1475 four, PC-125x and PC-126x two, PC-1401/02 two): where the bytes of one `POKE` are not continuous on the target, the `POKE` is split into several `POKE` statements.
- The `CALL` that activates the display (`&05A2` on the PC-1401/02, `&04B8` on the PC-1403, `&11E0` on the PC-125x) is changed to the call of the target. The PC-1475 and PC-126x need none: it is removed (a line that held only the call is deleted, or stays as `REM` if a jump goes to it). If the target needs a call and the program has none, a line with the call is added in front of the first display `POKE` (in the same line if no line number is free before it or it is jumped to).
- The log shows, for every changed statement, the source and the target statement, and lists what could not be changed (a `POKE` inside `IF … THEN`, bytes the target has no place for, `POKE` / `CALL` with an address in a variable). **The result has to be reviewed manually**; the log says so. Different graphics positions (PC-125x position 1, PC-1403 position 24) are reported.
- The output has the type of the input: a listing gives a listing (`NAME_pc125x.bas`), an image gives an image (`NAME_pc125x.bin`; it is read with the tokens of the source and written with the tokens of the target). On the command line: `sharp_convert.py input --to MODEL [output] [--from MODEL] [--listing FILE]`.

**Model menus.** The model menus of the other tabs show families: PC-121x, PC-125x, PC-126x, PC-1401/02, PC-140x/1460, PC-144x, PC-145x, PC-1350, PC-1360, PC-1475, PC-150x, PC-1600, PC-E5xx, PC-G8xx and PC-E2xx. A family stands for models with the same token table; PC-E5xx works like the PC-E500S. On the command line the single names (PC-1251, PC-1403, PC-E500 …) and the family names (quote names with a `/`) both work. *Convert model* lists only the five models with known display addresses.

**Minify / Tidy.** Choose *Minify* to save memory on the pocket computer. The options remove lines that hold only a comment (`REM …` or `' …`), comments at the end of a line (`:REM …`), and the spaces that are not needed (`PRINT A`, `FOR I=1 TO N` and the space between two words stay; spaces around `=`, `+`, `:` and commas go). A jump to a removed line is changed to the next line that stays; a comment line with a label (`10 "A" REM …`) is never removed, and neither is a comment right after `THEN` / `ELSE`. The log shows the size of the tokenized image before and after, for the chosen model (default `PC-1403`). *Tidy* makes a listing easier to read: a space after and before keywords (`FORI=1TO10` becomes `FOR I=1 TO 10`), spaces around `=` `<` `>`, one space after `:` `,` `;`. Strings, comments and `DATA` lines are not touched, and only spaces and comments ever change, never the program text. The output is `NAME_min.bas` or `NAME_tidy.bas`.

**Program info.** Choose a BASIC listing (`.bas`) or a tokenized image (`.bin`) and press **Analyze**. The log shows the number of lines, the size of the tokenized image in bytes (what the program needs in the pocket's memory, plus a little overhead), the variables used (numbers, strings, arrays), **dead jumps** (a `GOTO`/`GOSUB`/`THEN` to a line that does not exist, or to a label that is not defined), **lines nothing jumps to** (the first line and lines with a label such as `10 "A"` are entry points and left out; lines that follow a `GOTO`/`END`/`STOP`/`RETURN` and are never jumped to are marked as probably never run), and two lists: which line calls which, and each jump target with its callers. *Brief* leaves the long lists out. The model decides the image size; for a listing it is `PC-1403` unless you choose another, for a `.bin` image it is detected. Text in strings, `REM` / `'` comments and `DATA` lines are not analysed, computed jumps (`GOTO A*10`) are listed but not checked.

**Default folders.** The *Settings* menu sets a default input folder (where the Browse dialogs for input files start) and a default output folder (where output names are suggested and the Browse dialogs for output files start). Without a default output folder the output Browse dialogs start in the default input folder, and a suggested output name stays next to its input file. *Show default folders* and *Clear default folders* are in the same menu. The folders are remembered in `.sharptools.json` in your home folder.

**Log / Result.** Every tab has its own *Log / Result* pane below its controls. It shows what the tool of that tab did, including warnings (for example about damaged lines or missing jump targets), and it keeps its text when you change tabs. A result always appears in the tab that started the run, and *Clear log* clears only that tab.

**Files in all tabs.** Every input field has a drop-down list. A file you choose or type in one tab is offered in the input fields of all other tabs, newest first. The files that a tool writes (Detokenize, Renumber, Tape files, Minify / Tidy, Convert model, and *Save* in Line ends / EOF) are added to the same list after a successful run, so you can use them straight away as input for the next step, for example Strip a tape file, Detokenize the image, Minify the listing, then Convert it. A file written by *Tokenize* (a tokenized image) is not offered in the other tabs. The log says *Available as input file in all tabs* when this happened. The list is kept while the program runs.


## Basic Compiler (BASIC to machine code compiler, plugin)

The tab **Basic Compiler** compiles a PC-1403 / PC-1403H BASIC listing (`.bas`) to SC61860 machine code. It is a plugin.

**Target model.** The tab (and `--model 1403|1403H|1260` on the command line) has a *Target model* setting. **PC-1403** (default): 8 KB RAM, machine code may use only `&E030` up to the data page (6608 bytes with the default `&FA00`); a program that does not fit is refused with the number of bytes that are too many, and a warning appears when little room is left for the BASIC loader. **PC-1403H**: 32 KB RAM, code may go down to `&8030`. The tab makes loaders in parts of 1024 bytes (on the command line the model decides: PC-1403 1024 bytes, PC-1403H one loader, `--chunk N` overrides) and the `--pc=` value for MC2Wav / bin2wav that is printed after compiling (`1403` or `1404`, which is how bin2wav names the PC-1403H). The limits are the start addresses bin2wav uses for these models.

**PC-1260.** 4 KB RAM. The program text of BASIC starts at `&5880`, the array variables end at `&64FF`; the compiler puts the code directly below the data page `&6400` (so `&5880`..`&63FF`, 2944 bytes, are available). Enter `NEW`, then `CLOAD M "NAME"` and `CALL &xxxx` (address printed after compiling and found in `NAME.ADR`). BASIC program text typed afterwards must stay below the code (the compiler prints the limit), and `DIM` must not make arrays that reach down to `&6400`. The PC-1260 has no `CLOAD M` loader program here, because the loader would need more RAM than the machine has. The compiler uses the ROM routines `&800F` (display; the text is passed in the display buffer `&6650..&667F`), `&03C1` (key scan), `&043B` (display on) and `&8021` (printer, `LPRINT`), and the key tables of the ROM (`&83A0`, `&8478`, `&840C`). The stack budget is 14 bytes below the return address (BASIC calls with R = &56).

**More models.** To add a computer with an SC61860 CPU, add a family module `b2ml_<name>.py` next to `sharp_b2ml.py` (it defines `PROFILES` = ROM routines, `MODELS` = memory maps, `BASIC_KW` = the keywords; copy `b2ml_pc1260.py` as a template and list it in `FAMILIES` in `sharp_b2ml.py`), or write them in `sharp_b2ml_models.json` next to the script (`"copy": "1260"` starts from an existing entry). The fields are described in the comment above the tables. Test the new model with a simulator that runs the machine's own ROM (the tests of the PC-1260 were done this way).

Files: `sharp_b2ml.py` (compiler + built-in SC61860 assembler, Python 3, standard library only; `sharp_b2ml_models.json` optional) and
`sharptools_b2ml.py` (the tab "Basic Compiler"). Put both next to `sharptools.py`; `sharp_tok.py` is needed only to read tokenized `.bin` files.

    python3 sharp_b2ml.py prog.bas [-o NAME] [--model 1403|1403H|1260] [--org 0xF560] [--data 0xFA00] [--chunk 1024] [--loader] [--models FILE]

Writes `NAME.bin` (bare machine code; `--header` adds a 16-byte file header), `NAME.ADR` (start address = the CALL address) and, with `--loader`, `NAME_load1.bas …` (BASIC loaders). `--asm` also writes `NAME.asm` (generated listing incl. runtime).
On the PC-1403: RUN loader 1, `NEW`, RUN loader 2 …, `NEW`, then `CALL <address>` (printed by the last loader).
For a PC-1403H use `--chunk 0` (a single loader). Loaders show a percent value after every two DATA lines.

### Binary file and tape (Pocket Tools)
- `NAME.bin`: the bare machine code, loaded with `CLOAD M "NAME";&addr` (tested on real PC-1403 and PC-1360). With `--header` it gets a 16-byte file header (as in real PC-1403 machine code files such as MON.BIN): `FF 20 00 00 10`, length (3 bytes, little endian), start address (3 bytes, LE), entry address (3 bytes, LE), `00 0F`. Pocket Tools reads it with `bin2wav --pc=1403 --type=i16 --name=NAME NAME_hdr.bin NAME.wav`: the start address goes into the tape header, so `CLOAD M "NAME"` (or just `CLOAD M`) loads the code to the right address without typing one. Checked with the Pocket Tools sources (bin2wav/wav2bin built from them: the tape written from `_hdr.bin` is read back with the same start address and identical code). bin2wav prints "Unexpected byte 32 in I16 file header" for the second header byte (`20`, as in the real file; harmless). `NAME.ADR` holds the start address (e.g. `0xF6F0`), i.e. the address to `CALL` to start the program.
- Use the file name length of at most 7 characters.

### Number modes
`--mode auto` (default) compiles with 16-bit signed integers (2 bytes per variable, in the data page; `AND OR` bitwise, overflow wraps).
When the program needs real numbers (decimal numbers, `/`, `^`, `SQR SIN COS TAN ASN ACS ATN LOG LN EXP DEG DMS FACT HSN HCS HTN AHS AHC AHT TEN PI`,
`VAL`, `USING`, `STR$` of a real value) it switches to **mixed mode**: only the variables, arrays and expressions that need real numbers use real
numbers (10-digit BCD, 8 bytes, in the heap); everything else stays integer. `--mode int` forces integers only (`/` truncates,
real features give an error), `--mode real` makes everything real (largest), `--mode mixed` forces mixed mode.

How the compiler decides (per variable, over the whole program):
- a variable or array is **real** as soon as a real value is assigned to it anywhere. Real values are: decimal numbers (a number typed with a
  decimal point or exponent, even `1.0` or `1E3`, is real - use `F=1.0` to make `F` real on purpose), numbers above 65535 (32768..65535 stay 16-bit so that addresses such as `CALL 63504` work in integer mode), `/`, `^`,
  the math functions, real variables, `INT()` of a real value, `VAL()`, and arithmetic (`+ - *`, `ABS`, `SQU`, negation) with a real operand;
- a `FOR` variable is real if its start, limit or step is real, or the step is not a constant; `READ` targets are real if any `DATA` item is a decimal;
  `INPUT` into an integer variable accepts whole numbers only (make the variable real to accept decimals);
- comparisons, `AND OR NOT`, `PEEK`, `POKE`, `ON ... GOTO`, `WAIT`, array subscripts and `SGN` are integer operations; a real operand is converted
  (the fractional part is dropped for `AND OR NOT PEEK POKE` and subscripts; comparisons of real values compare as real numbers).
- **integer variables wrap at 16 bits** (32767 + 1 = -32768), exactly as in `--mode int`. The compiler warns when an integer variable is
  multiplied by itself (factorials, powers); write e.g. `F=1.0` to make it real. `INT(A/B)` is real (division gives a real), so its variable is real too.
- the value stack holds 11 real numbers (13 in `--mode real`); `A(1)..A(26)` without `DIM` are the variables `A..Z`: they are all integer or all real.

Example: a program with a loop in whole numbers and one `SQR`: integer part about 800 bytes + the real library for `SQR`; the same
program in `--mode real` has every variable and operation real.

### Size reduction
The generated assembler is optimised before it is assembled; every step is switched by a bit of `B2ML_OPT` (default 3071):
1 unused runtime routines are left out, 2 repeated address loads become 3-byte calls of shared stubs, 4 repeated runs of
simple instructions become subroutines (nesting limited, never print/ROM calls), 8 multi-letter variables use the free
letter slots of the data page, 16 string temporaries are allocated only when used (one character = 2 bytes),
32 constants below 256 are loaded with a 5-byte form, 64 jumps within reach become 2-byte relative jumps (`JRNZ/JP` pairs one `JRZ`),
128 real variables and constants are addressed by a 1-byte offset (shared routines per 256-byte window) instead of two 4-byte register loads,
256 repeated instruction runs of the runtime library are outlined too, 512 identical routine endings are kept once (cross jumping), 2048 real constants with 5 trailing zero bytes are stored in 3 bytes. Mixed mode shrank by about 7% on average (math-heavy programs 13%).
The compiler also computes the worst-case depth of the CPU call stack (14 bytes are guaranteed free, ROM routines
included) and falls back to less aggressive optimisation if it would be exceeded.
Example (Hanoi, 55 lines): unoptimised integer mode 8,376 bytes code + 610 bytes heap, now **4,623 + 252**
(`--mode int`; `--mode auto` uses mixed mode because of `BT/2`: 5,954 + 452; all-real 6.7 KB + 1.5 KB heap).
Mixed mode saves space only when integer code dominates: for programs that are mostly real numbers (trig, strings with `STR$`) `--mode real` can be
smaller, and the compiler prints a note when that is the case.
Use `--mode int` on the command line (the plugin always uses auto) for programs whose divisions are exact or may truncate.

#### PC-1260: how it was checked (simulator with the real PC-1260 ROM, NOT on a real PC-1260)
Each test program is compiled for the PC-1403H and for the PC-1260 and run in two simulators: the PC-1403H one with its ROM routines replaced by
stubs, and a PC-1260 one that executes the real PC-1260 ROM (display routine, key scan with a simulated key matrix, `BRK`). The text on the LCD memory (decoded with
the ROM's own character patterns), the status byte, the number of keys used, the internal RAM that BASIC owns (`&0F..&3F`, J, the return stack) and the stack depth (also with R at the
lowest allowed value) must agree. 37 programs (arithmetic, loops, IF/GOSUB/ON, INPUT with shift and small letters, INKEY$, BEEP, WAIT, strings, DATA, arrays, LPRINT, real mode, USING, trig) pass (also `BRK`, and the display with 60 random initial RAM states); the big ones were run with extra RAM
in the simulator, as they do not fit into a real PC-1260. **Not tested**: a real PC-1260, the real `CLOAD M` from tape, `LPRINT` on a CE-126P (the printer routine `&8021` is only
called, not simulated), other ROM revisions of the PC-1260/61, and R at the CALL when it is called from a BASIC program (the handbook gives &56 for direct mode).

#### How every change is verified (in a CPU simulator, NOT on a real PC-1403)
Reference compiler (frozen) and new compiler run 126 test programs, the examples and 800 random programs; display lines,
status, variables, memory, stack depth (static and measured), and writes outside the program's own memory must agree.
Deliberately broken compilers are caught by the same checks. Hardware behaviour of the ROM display/key routines and
the CLOAD M tape header (ID 76 confirmed) remain outside this verification.

### Language
* variables A–Z and two-character names (`AB`, `X1`); hex constants `&1F`; `+ - * / ^`, `= <> < > <= >=`, `AND OR`, unary minus, brackets
* functions with or without brackets: `PEEK ABS INT SGN SQU RND NOT` (`INT` truncates, as in the manual; `STR$ N` and `CHR$ N` may be written without brackets; `RND n` gives 1..n)
* real mode: `SQR EXP LN LOG TEN SIN COS TAN ASN ACS ATN DEG DMS FACT HSN HCS HTN AHS AHC AHT PI CUR RCP MDF POL REC` and the operator `ROT` (PC-1403 only); `DEGREE RADIAN GRAD` select the angle unit (default DEGREE; kept in the data page, not changed by `CLEAR`). `SIN(X)^2` means `(SIN X)^2`
* strings: `A$`…`Z$` hold 7 characters (longer values are cut, as on the PC-1403), `DIM N$(n)*m` makes an array of strings of m characters (default 16, m ≤ 80, one subscript, range checked); `+` joins (result ≤ 80 characters, else status 11), `= <> < > <= >=` compare, `LEFT$ RIGHT$ MID$(s,i[,n]) CHR$ LEN ASC`, `STR$ VAL` (`STR$` of a whole number needs no real mode: about 700 bytes instead of 3.4 KB; `STR$` of a real value and `VAL` make the program mixed mode), string constants in `DATA`/`READ`, `PRINT` of any string expression. Strings are length byte + characters in the heap; expressions use 4 temporary buffers of 80 characters (nesting deeper than 4 is an error). String functions are BASIC library routines like the math functions: about 2.6 KB for a small integer-mode string program
* arrays `DIM X(n)`, `DIM X(r,c)` (constant sizes 0–255, from 0, range checked); `A(1)`…`A(26)` are A…Z; `CLEAR` zeroes all variables
* keyboard: `INPUT ["prompt";|"prompt",] var[, …]` (as in the manual: `?` when there is no prompt, `;` keeps the prompt next to the typed text, `,` clears it at the first key, further variables are prompted with `?`, empty ENTER keeps the old value; keys ENTER, ←/DEL as backspace, SHIFT and SML work as on the machine; BRK ends the program), `INKEY$` (returns "" for ENTER, SHIFT, arrows…). Key codes come from the ROM key scan routine `0E68`, the character tables are the ROM's own (copied into the program, 258 bytes)
* `USING "mask"` / `USING` / `PRINT USING "mask"; items`: `#` digits (sign included), `.`, `^` scientific, `&` string field, mixed masks, extra digits truncated, overflow = status 7 (the program is then real mode)
* `AREAD v` is accepted and does nothing (warning): a compiled program has no start value
* `[LET] v=expr`, `IF expr THEN line | statements`, `GOTO`, `GOSUB`, `RETURN`, `ON expr GOTO/GOSUB n1,n2,…`, `END`/`STOP`
* `FOR v=a TO b [STEP s]` / `NEXT [v]` (real mode: any step expression; the body runs at least once)
* `DATA`, `READ`, `RESTORE [line | "label" | string expression]`, `POKE addr,v1[,v2…]`, `PEEK`, `CALL address` (your own machine code; keep internal RAM 28–37 and the data page free)
* `PRINT` / `PAUSE` with `"text"`, numbers, `CHR$(n)`, `;`; `WAIT n` shows PRINT output for n·1/59 s instead of waiting for a key
* Labels (`10 "A": CLEAR`, `20 "B" PRINT ...`, `470 "1": DATA ...`, or a label alone on a line) are not part of the program text: they name the line for the DEF key, a compiled program has a single entry point. They are used by `RESTORE "1"` and `RESTORE STR$ N` (the DATA of the line with that label; with a string expression the label is looked up at run time). `GOTO "A"` / `GOSUB "A"` with a label are not supported.
* `LPRINT` (same items as `PRINT`) prints the line (24 characters, longer text is cut) on a CE-126P with the ROM's own printer routine, which the program calls through the ROM's bank-switch routine (`LIJ &78`, `CALL &1D5E`: bank 9, entry `JP 4C63`). The routine does the device selection, the handshake and the character conversion (letter O is sent as the round zero, digit 0 as the slashed zero) and ends the line with CR. Without a printer (or on a printer error) nothing is printed and the program goes on. Tested on a real PC-1403H with a CE-126P (text, numbers and loops print correctly); without a printer nothing is printed. `LPRINT` of a PC-1403 BASIC program longer than one line is not wrapped.
* PC-1260 only: `CLS`, `CURSOR [n]` (see *Changes since 0.7.2*). `MEM` returns the bytes between the start of the BASIC area and the compiled code.
* `TRON TROFF RANDOM` do nothing, `BEEP n` sounds n beeps (buzzer bit of port C, switched exactly like the ROM does; `BEEP n,f,d` uses only n; `BEEP ON/OFF` unsupported), `LPRINT` prints on the CE-126P printer (see below), `REM`, `'`, several statements per line with `:`

#### Not supported yet (error with the line number)
`CHAIN`, the commas/columns of `PRINT`, and all tape/printer/program-editing commands (`CLOAD CSAVE LIST RUN NEW …`, which cannot exist in a compiled program).
All planned stages are done. Not planned: `CHAIN` and tape commands.

### Accuracy of the math functions (real mode)
**Speed:** on the PC-1360 `SQR LN LOG EXP SIN COS TAN ASN ACS ATN DEG DMS` and `A^B` call the ROM's own math routines (jump table `&1E80..&1EFC` and the power routine `&69D8` in ROM bank 0, taken from the PC-1350/PC-1360 ROM description at gymfan.de and verified in the simulator): a small wrapper converts the top of the expression stack to the ROM's FAC1/FAC2 format (internal RAM `0x10..0x1F`, exponent digits in another order), sets the ROM angle byte (`&307C`: bit 0 DEGREE, bit 2 GRAD, restored after the call), calls the routine, rounds the 12 digit result to 10 digits and pushes it. The ROM routines report no errors when called from machine code, so the wrapper checks the arguments itself and stops with the usual status (10: `SQR` of a negative number, `LN`/`LOG` of 0 or less, `ASN`/`ACS` beyond ±1, `SIN COS TAN` beyond 1E10 DEG / 1.746E8 RAD / 1.112E10 GRAD, `TAN` of an odd multiple of 90°, a negative base with a non-integer exponent; 7: `0^negative`; 8: overflow of `EXP` and `A^B`). `A^B` is also more exact than the old `EXP(B*LN(A))` (`10^99.5` was off by 5E-8). Cycles per call (own routines → ROM, measured in the simulator): SQR 16.5k → 9.2k, LN 48k → 33k, LOG 168k → 28k, EXP 39k → 26k, SIN 276k → 49k, COS 286k → 51k, TAN 523k → 32k, ATN 457k → 30k, ASN 560k → 45k, A^B 145k → 61k; the code of a program using all of them shrinks from 6.6 KB to 2.6 KB. The other models (PC-1403, PC-1403H, PC-1260, PC-1261/62) keep the compiler's own machine code (`SQR LN LOG EXP SIN COS TAN ATN`; digit-by-digit square root, shift-and-add logarithm/exponential, Horner polynomials) and BASIC library routines for `A^B`, `ASN`, `ACS`, because their ROM entry points are not known. `STR$` and `VAL` use own machine code on all models (the ROM entries `&1F08`/`&1F0C` work on the ROM's string registers and were not used). `POL REC` remain BASIC. On the PC-1360 the dots of `PSET`, `PRESET` and of slanted `LINE`s (modes set, reset, reverse) are drawn by the ROM's own dot routine (bank 2, &5703, called with the bank switched once per line, x and y kept in the routine's own input registers; same display as the former own code, tested at the screen edges and display halves and with random line sequences); `POINT` still reads the dot with own code. Horizontal lines, boxes and filled boxes write whole display bytes with own code (a ROM `LINE` takes 66k cycles for a horizontal line, the own code 17k), `LINE` outside the screen or with a dot pattern uses the general own loop. Cycles in the simulator, before → now: diagonal LINE across the screen 393k → 100k, LINE (10,3)-(120,20) 74k, horizontal 40k → 17k, vertical 5.3k → 4.5k, box 90k → 42k, filled box 61x21 142k → 21k, full screen filled box 481k → 61k. `PC1360_command_table.md` lists the ROM's BASIC command table (bank 0 from &18E9: class/length byte, token, vector, keyword) with the bank and the address of each statement routine, regenerated by `tests/1360/dump_cmdtable.py`. These statement routines parse the BASIC text and most end by returning to the interpreter, so only routines below the parser (math, dot) can be called from compiled code.

Remaining routines are written in the same BASIC dialect and compiled into the program when used. Measured against Python's `math` over random arguments: relative error ≤ 5·10⁻¹⁰ for `SQR EXP LN LOG SIN COS TAN ATN ASN ACS TEN HSN HCS HTN`, ≤ 2·10⁻⁹ for `AHS AHT FACT` (`FACT 69` accumulates rounding), i.e. the last one or two of the ten digits can differ from a real PC-1403. Exact cases come out exact (`SIN 30`, `COS 60`, `TAN 45`, `ATN 1`, `ASN 1`, `LOG 1000`, `2^10`, `FACT 10`). `FACT` needs 0…69; `TEN`/`EXP` overflow above ≈230.26 / 100.

### Status byte (`DATA+0x10`, default `&FA10`)
0 ok, 9 stack too small, 2 GOSUB overflow, 3 RETURN without GOSUB, 4 expression too deep, 5 subscript out of range, 6 out of DATA, 7 division by zero, 8 overflow, 11 string too long / bad string argument, 10 argument out of range (`SQR -1`, `LN 0`, `ASN 2`, `FACT 2.5` …). The program stops and returns to BASIC on an error.

### Machine layout
Default: code directly below the heap, heap directly below the data page `0xFA00` (variables A–Z in integer mode, stacks: 12 GOSUB levels, expression stack). Internal RAM 0F–37 is swapped with a copy on entry/exit so the BASIC interpreter state survives (same method as the chess engine). Real-mode programs are large (a program with `SIN COS SQR LN ^` is about 10 KB): the compiler warns when code + heap exceed what fits into the 8 KB RAM of a plain PC-1403 — use the PC-1403H.

### Tested / not tested
* Tested in the SC61860 emulator (strings in both modes: concatenation, LEFT$/MID$/RIGHT$, comparisons, DATA/READ, arrays, STR$/VAL, error cases): ≈1500 random integer expressions, the FP core against Python `Decimal`, real programs (FOR/IF/GOSUB/ON/arrays/DATA/READ/PRINT formats, error statuses), all math functions (random arguments, error cases, DEGREE/RADIAN/GRAD), restore of internal RAM; loaders tokenize and detokenize identically with `sharp_tok.py`.
* The key scan was checked against the real ROM: the scan routine `0E68` is the one the handbook describes (key code 0…0x55 in A, C=1 when a key is down) and the character tables copied into the program are byte-identical to the ROM's tables (extrom bank 08, offsets 0x240/0x296/0x2EC). The program itself was run with the emulator's keyboard simulation.
* More tests done on real hardware.

## Adding another Sharp pocket computer to the compiler

Everything that differs between machines is data, not code. Add a model without touching the compiler (file
`sharp_b2ml_models.json` next to `sharp_b2ml.py`, or `--models FILE`; see `sharp_b2ml_models.example.json`), or by adding a family module (`b2ml_*.py`, see `FAMILIES` in
`sharp_b2ml.py`):

1. **ROM profile** (`ROM_PROFILES`, one per ROM; models with the same ROM share it): addresses of the ROM routines the runtime calls
   (`display`, `dispon`, `keyscan`, `keywait`, optional `printer`), small assembler glue where the routine needs a special call
   (`display_asm`, `keyscan_asm`, `lp_asm`), the key code table (`keytabs`, `key_stride`, codes of SHIFT/SML/ENTER/BRK/backspace),
   stack budget (`guard_r`, `rom_stack` = stack use of the ROM routines) and, only if the display has a second line, `cursor_asm`
   (without it `CLS`/`CURSOR` are refused).
2. **Keywords** (`BASIC_KW[rom]`, or `"keywords"` in the JSON profile): the BASIC keywords of that ROM, from its token table.
   Keywords of other models are refused with the model that has them; every keyword must compile or be listed in `KW_CLASS`.
3. **Model** (`MODELS`): name, RAM size, `lo`/`hi` (memory for machine code), default data page, `pc` (the `--pc=` name of Pocket
   Tools), `loader` (a BASIC loader fits), `chunk`.
4. **Check**: `python3 tests/kwcheck.py` (keywords), then run programs on a simulator that executes the machine's real ROM:
   `tests/1260/emu1260.py` + `harness.py` are the template (ROM and RAM map, key matrix, LCD).

## Adding your own tool (plugin)

`sharptools.py` loads every file named `sharptools_<name>.py` that sits next to it and shows it as a new tab. The file defines a class `Plugin` with a `title` and a `build(parent)` method; the shared services (input/output file rows with Browse buttons, default folders, running a script in the background, the log) are available as `self.ctx`. The header of `sharptools.py` has a short example.

## Supported pocket computers

| Family | Models | Status |
|---|---|---|
| PC-1403 | 1403, 1425, 1440, 1445, 1460; 1100, 1260–1262, 1350, 1401, 1402, 1421, 1430, 1431, 1450 | 1403 verified on a real file, the others from Pocket Tools tables |
| PC-1360 | 1280, 1360, 1470, 1475 | Key tokens checked with real samples |
| PC-125x | 1245–1255, 1140, 1150, 1210–1212 | Verified on 19 real PC-1251 programs |
| PC-1500 | 1500 | Verified byte for byte |
| PC-1600 | 1600 | Verified byte for byte |
| PC-E / PC-G | E500, E500S, E550, E650, U6000, 1480U/1490U, E200, E220, G801–G850V | Decoding complete, tokenizing experimental |

PC-E500S / G850VS keywords (`WHILE`, `WEND`, `SWITCH`, `CASE`, `DEFAULT`, `ENDSWITCH`, `ENDIF`, `REPEAT`, `UNTIL`, `ELSE`) are included. Special characters (katakana, card suits, Π, √ and so on) are written as Unicode and read back to the same bytes. Damaged files do not stop detokenizing: problems are reported and the rest is still decoded.

## Command line (optional)

The engines can be used without the GUI. The model name is written as `PC-1251` (the `PC-` prefix and the case are optional). The output file is optional everywhere.

```
python3 sharp_tok.py det [--model M] input.bin [output.bas]     # image -> text (model detected if omitted)
python3 sharp_tok.py tok [--model M] input.bas [output.bin]     # text -> image (default model PC-1403)
python3 sharp_renum.py input.bas [output.bas] [--start 10] [--step 10] [--from N] [--to M]
python3 sharp_renum.py input.bas [output.bas] --merge other.bas [--start N] [--step N] [--keep-numbers]
python3 sharp_eol.py sub    input [output] [--inplace]          # SUB (1A) only as the very last byte (removes other SUBs)
python3 sharp_eol.py toggle input [output] [--inplace]          # any CR -> LF, otherwise LF -> CR LF
python3 sharp_eol.py lf     input [output] [--inplace]          # all line ends LF
python3 sharp_eol.py crlf   input [output] [--inplace]          # all line ends CR LF
python3 sharp_eol.py info   input                               # show line ends and SUB
python3 sharp_tap.py info|strip|wrap input [output]                # tape files (.tap)
python3 sharp_comp.py A B [--renumbered] [--loose] [--model M]   # compare two programs
python3 sharp_convert.py input --to PC-1360 [output.bin] [--from M] [--force] [--strict] [--listing F.bas]   # convert to another model
python3 sharp_rem.py minify|tidy input.bas [output.bas] [--keep-rem-lines] [--keep-comments] [--keep-spaces] [--model M]
python3 sharp_info.py input.bas [--model PC-1403] [--brief]     # program info (also input.bin)
python3 sharp_b2ml.py prog.bas [-o NAME] [--org 0xF560] [--data 0xFA00] [--chunk 1024] [--mode auto|int|mixed|real] [--asm]   # BASIC -> machine code
```

- Without an output file `sharp_tok.py` writes next to the input with the other extension (`banana.bas` ⇄ `banana.bin`), `sharp_renum.py` writes `NAME_renum.bas` (`NAME_merged.bas` for `--merge`), and `sharp_eol.py` writes `NAME_sub.ext`, `NAME_lf.ext` or `NAME_crlf.ext` (`--inplace` changes the input itself). `_out` is added if a name would equal the input, so the input is never overwritten by accident. Use `-` as output to print the result.
- `sharp_tok.py`: `--model` is the only option. Example: `10 PRINT "HI"` and `20 GOTO 10` become `00 0A 06 DE 22 48 49 22 0D 00 14 04 C6 31 30 0D FF` for a PC-1403.
- `sharp_eol.py toggle`: a file with CR LF (or any CR, also mixed line ends) becomes LF, a file with LF only becomes CR LF. `lf` and `crlf` set the line ends explicitly. Binary files (with `00` bytes) are refused. `sub` does nothing if the file already ends with SUB.

## Credits and license

Tables and character codes follow **Pocket Tools** (`bas2img`, `wav2bin`) and the Sharp manuals. The PC-1500/1600 tables derive from **SharpDataExchange** by Martin Erzberger (Polyform Noncommercial 1.0.0), so this project is for **noncommercial use only**.


**PC-1360 notes (fixes after tests on a real PC-1360 with a 32 KB card):** (1) the ROM's `CALL` statement saves X and Y in display RAM (&2AB4) with a block move of I+1 bytes and restores them with a block move of I+1 bytes *after* the machine code returns, so the program now returns with the registers I and J exactly as at entry (before, I came back as 40, X was restored from the wrong bytes and BASIC ended with ERROR 1). (2) `CLS` with graphics no longer clears the 4 indicator bytes at +60..63 of every 512-byte display block. (3) The ROM dot routine no longer uses the CPU stack to save (0x33) (it is kept in the graphics state) and its measured stack use is 2 bytes, so programs with `LINE` keep the optimised, 40 % smaller code (the Hanoi game compiled to 19.6 KB in 30 s instead of 12.4 KB in 9 s). Test: `tests/1360/t_regress1360.py`.
