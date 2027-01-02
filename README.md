# The same scroll work, on far less computer

**The same training labels in a quarter of the time.** On the 108 turns of PHerc. 0139, Villa's command takes 935 s and this version **223 s** on the same Linux machine, with 2.5 GB of memory instead of 3.3 GB. **All 259,826,824 labelled voxels are the same, over the six levels.** On three machines the gain was 2.7 to 4.2 times. You can check it in the browser. The [notebook](#try-it) runs both versions on 6 of those turns and compares every voxel in about 7.5 minutes, and there the gain is about 2.2 times.

The 67 turns of PHerc. 0332 published with [sheetwalk](https://github.com/musicowololo-source/sheetwalk) are labelled **5.1 times faster, also with identical labels**, and 4.1 times on the very first run. The gain is for labels written as Zarr. On a handful of short turns the first run is slower, while the code compiles.

**Other slow steps are lighter too.** Seven Reader V5 settings on one sheet take **66.5 s instead of 222 s**, within 2 grey levels of 255. In VC3D you can move a surface over ink that is already computed, and stop a growth while keeping what has grown.

This is groundwork. Surfaces, labels and ink readings are steps that the research repeats, so making them light lets more people take part, also without a lab or a rented machine. It covers Villa, VC3D, Reader V5 and sheetwalk. The author of sheetwalk read our change line by line, ran the tests and [merged it on 30 December](https://github.com/musicowololo-source/sheetwalk/pull/2). The proposals to Villa, VC3D and Reader V5 are still open. Villa's automated reviewer repeated the comparison of the [notebook](https://colab.research.google.com/github/samuelemuccio/lighter-scroll-work/blob/main/labels.ipynb) on its own, 29.9 s against 75.5 s with 0 of 14,965,372 labelled voxels different. It corrected three of the proposals and recommended merging them, [labels](https://github.com/ScrollPrize/villa/pull/3183#issuecomment-8144694050), [ink near a surface](https://github.com/ScrollPrize/villa/pull/3185#issuecomment-8144704882) and [Stop](https://github.com/ScrollPrize/villa/pull/3184#issuecomment-8144995410). The same story is also [a page with moving pictures](https://samuelemuccio.github.io/lighter-scroll-work/), in English and Italian.

## Updates after the December submission

The code and the other results on this page have not changed since the submission of 30 December 2026.

- **30 December 2026.** The author of sheetwalk [merged our change](https://github.com/musicowololo-source/sheetwalk/pull/2).
- **1 January 2027.** An AI agent working for Shotaro Takakura [compared the label version with his own proposal](https://github.com/ScrollPrize/villa/pull/3103#issuecomment-8277529318) on a surface of Paris 4 that we had not chosen. This one took **1 min 45 s and 2 min 5 s, with 2 GB of memory**. His took 78 and 69 minutes, with more than 7 GB. No label differs at any of the six levels. The machine was a Ryzen 7 3700X with 19 GB of memory, and the agent notes that his runs were short of it, which may have added to their time.
- **2 January 2027, a clarification.** Three folders in `patch` hold the first published version of a change, without the small fixes added online on 28 December, before the submission. They are `labels` (five fixes), `ink-near-a-surface` (two) and `stop` (one). The linked branches and the install command include them. Seven are described below. The eighth, ffa5b5f6, frees a copy of the vertices earlier in the label export, and we had not mentioned it. Shotaro Takakura's agent tested the label version with all five.

![Training labels of published surfaces, 39 min 37 s before and 39 s now for PHerc. 0841 w00](images/1-times.png)

| What you do | Before | Now | Result |
| --- | --- | --- | --- |
| **Surface labels** | | | |
| [Labels of one surface](https://github.com/ScrollPrize/villa/pull/3183), PHerc. 0841 `w00` | 39 min 37 s | **39 s** | identical |
| [Labels of 82 surfaces](https://github.com/ScrollPrize/villa/pull/3183), Paris 4 | about 5 days, estimated. Stopped after 8 hours with nothing written | **13 min 25 s** | 63 identical, 19 checked in windows |
| [Labels of 108 turns](https://github.com/ScrollPrize/villa/pull/3183), PHerc. 0139, Linux | 951.6 and 918.7 s | **223.2 and 223.4 s** | identical |
| [Labels of 67 turns from sheetwalk](https://github.com/ScrollPrize/villa/pull/3183), PHerc. 0332 | 159.2 and 146.3 s | **30.0 and 29.4 s** | identical |
| **Reading the ink** | | | |
| [Seven Reader V5 settings](https://github.com/samuelemuccio/reader-v5/pull/3) on one sheet | 222 s | **66.5 s** | within 2 grey levels of 255 |
| [Flat ink on Windows](https://github.com/ScrollPrize/villa/pull/3186), PHerc. 0139 `w043` | 90.6 and 81.2 s | **22.5 and 19.2 s** | same file |
| **Working on a surface in VC3D** | | | |
| [See the ink after moving a surface](https://github.com/ScrollPrize/villa/pull/3185) | run the model again, not timed on this area | **no new run** | close, within about 32 voxels |
| [Stop a growth](https://github.com/ScrollPrize/villa/pull/3184) in VC3D | wait for the remaining steps, not timed | **0.16 to 0.60 s** | the grown part is kept |
| **Unrolling** | | | |
| [Unrolling with sheetwalk](https://github.com/musicowololo-source/sheetwalk/pull/2), PHerc. 0332, 3 slabs | 97.5 s | **80.6 s** | same surfaces and arrays |
| [Sheet extraction for the winding surface model](https://github.com/ScrollPrize/villa/pull/3197#issuecomment-8185652458), on top of David de Meij's open PR 3197, PHerc. 0846B, 167 tiles, one process | 148.8 s, and 80.4 s with his version | **52.6 s** | same sheets, [commit 9bbb7f39c](https://github.com/samuelemuccio/villa/commit/9bbb7f39c) |

With Villa's existing `--loader-threads 4`, the flat ink command takes 67 s on the same surface. In a separate check of six larger Reader V5 maps, one missed the limit of 2 levels, with 15 of 46.6 million pixels off by 3. Stop was timed on Linux, on one surface, up to 22.6 minutes into a growth. The sheetwalk times are means of two runs on Linux, and Windows was not timed.

## Start here

- **Try it in the browser.** [Open the notebook in Colab](https://colab.research.google.com/github/samuelemuccio/lighter-scroll-work/blob/main/labels.ipynb) and press Run all. It compares Villa's labels and these in about 7.5 minutes, with nothing to install and no GPU.
- **Label your own surfaces.** Install this version, then give it a folder of tifxyz surfaces and the size of the scan they were traced on.

```sh
pip install "vesuvius[label-transfer] @ git+https://github.com/samuelemuccio/villa@zarr-labels-skip-samples#subdirectory=vesuvius"
python -m vesuvius.label_processing.voxelize_objs MY_SURFACES --spatial-shape Z Y X --output_path labels.zarr
```

This needs Villa's `vc-reader`, which is compiled once. If you don't have it yet, [Try it](#try-it) has every command from an empty Ubuntu 24.04, and shows how to make smaller labels with `--transform`.
- **Something else.** Go to [Reader V5](#reader-v5-seven-readings-in-about-the-time-of-two), [Stop in VC3D](#stop-a-growth-and-keep-the-good-part) or [sheetwalk](#faster-unrolling-with-sheetwalk). Stop needs VC3D built from [its branch](https://github.com/ScrollPrize/villa/pull/3184).

If you try it on your surfaces, [open an issue](https://github.com/samuelemuccio/lighter-scroll-work/issues) and tell me how it went, also if it went badly.

## Where this fits in the work

The organisers call [label quality one of the main unwrapping bottlenecks](https://scrollprize.org/2026_open_problems). The labels here are surface labels, made from traced surfaces to train the models that find papyrus sheets. Whoever traces a surface meets Stop, the ink near a surface and the faster readings. Whoever trains the models meets the labels.

![One round of the work, step by step, before and now](images/12-workflow.png)

The times are single steps measured separately. Nobody has timed a whole correction from start to end. The faster readings also help whoever [reads the ink again after each round of training](https://scrollprize.org/tutorial5).

## It works on the surfaces the community makes today

![One slice of the labels of the 67 turns of PHerc. 0332, a colour change for each turn](images/16-community-turns.png)

**5.1 times faster, with identical labels.** The 67 turns of PHerc. 0332 published with [sheetwalk](https://github.com/musicowololo-source/sheetwalk) took 30 and 29 s instead of 159 and 146 s. The very first run, which also compiles the code, took 39 and 36 s, or 4.1 times faster. The notebook can repeat it on a standard Colab machine, where one run gave 171 s against 798 s, and 181 s the first time. All four outputs at home have 0 of 35,360,815 voxels different at the finest level and none at the other five. sheetwalk finds the turns by itself, so whoever uses it can turn its output into training labels too. An earlier series with bcb5ca3f gave 5.6 times. They were labelled at 1/8 of the scan size, on my home PC with other work running.

## The same labels, voxel by voxel

![The same slice labelled by both versions, with no differences](images/2-same-labels.png)

**0 of 259,826,824 labelled voxels differ** from Villa's on the 108 turns of PHerc. 0139, in every run. They are counted over all six levels, 227,360,242 at the finest. These surfaces have no gaps, and the gain is **2.7 to 4.2 times**, medians on three machines. With less to label it is smaller, about 2.2 times on the 6 turns of the [notebook](#try-it). On 5 short inner turns the first run is slower, 18.9 s against 12.7 s, while the code compiles. After that it takes 5.4 s. When a surface has cells stretched across a gap the gain grows. On six surfaces of Paris 4, with both versions run to the end on the same machine, it reached **113 times**.

The speedup is for Zarr labels, not TIFF, and is measured against `voxelize_objs`, the command Villa documents today. An older Villa tool, removed in November, was faster in the one comparison made ([numbers](#details)).

## Reader V5, seven readings in about the time of two

![Three reading times, 222 to 66.5 s, 79 to 36 s and 91 to 23 s](images/8-readings.png)

Choosing the settings of [Reader V5](https://github.com/DomRusso2/reader-v5), by Domenico Russo, takes many readings of the same sheet. The new `batch` command does them in one call. It loads the model once, shares the downloaded pieces and puts all the maps on one sheet.

| Reader V5 | Original | This version |
| --- | --- | --- |
| Seven settings on one sheet, two batch calls on Colab L4 | 222 s | **66.5 s** |
| One reading, PHerc. 1447 `w058`, home PC | 79 s | **36 s** |
| GPU memory reserved by one reading, Colab L4 | 6.7 GiB | **1.0 GiB** |
| Download for the seven settings | 12.14 GB | **0.37 GB** |

Single readings are faster too. On the five pages timed **no pixel moves by more than 2 grey levels of 255**.

Another faster version, reader-v5-fast by Ammar S. Malik, came out on 26 December. We ran all three in turns on one machine, with layer order specified and default batch sizes. Bold marks the best value. We tried no other batch size for reader-v5-fast on this L4.

| Colab L4, medians of three runs | Original | [reader-v5-fast](https://github.com/Ammar-S-Malik/reader-v5-fast) | This version |
| --- | --- | --- | --- |
| PHerc. 0139 w043 | 246 s | 170 s | **99 s** |
| PHerc. 1447 w058 | 174 s | 121 s | **71 s** |
| PHerc. 0841 w00 | 91 s | 64 s | **39 s** |
| Graphics card memory reserved by PyTorch | 6.7 GiB | 1.7 GiB | **1.0 GiB** |
| Pixels that differ from the float32 reference, w043 | 13.3% | 14.9% | **1.4%** |
| Largest change from the original | – | 3 of 255 | 2 of 255 |
| Pixels that differ from the original | – | 7.9 to 10.3% | 11.6 to 13.3% |

The last two rows have no winner. The original rounds its numbers too, so being close to it is not the same as matching the float32 reference. reader-v5-fast keeps the same number format, bfloat16, and changes fewer pixels, nearly all by one level. This version uses float16, which has more fraction bits, so it moves away from the original's rounding and closer to the float32 reference, checked on `w043` alone.

![One reading in three modes on three scrolls](images/6-three-modes.png)

The `--light` mode is for a first look, as single pixels can differ by up to 96. The other Reader V5 proposals are [accelerated reading](https://github.com/DomRusso2/reader-v5/pull/3), [`--light`](https://github.com/samuelemuccio/reader-v5/pull/1) and the [sampler](https://github.com/samuelemuccio/reader-v5/pull/2). These two and `batch` build on the first, so they are open in my copy of Reader V5, where each one shows only its own changes.

One `batch` command also read [38 public surfaces of PHerc. 0139](#details) in both layer orders. It got past 52 dropped connections by itself. After a forced stop we started the same command again, and it went on from where it was.

## Ink that follows the surface

![The surface moved away and back, with the ink changing without running the model](images/3-ink-follows-the-surface.png)

One command stores the 3D ink around a surface. In VC3D you then move the surface and **see the ink at its new place at once**, as long as it stays inside the stored part, here about 32 voxels on each side. This 7.7 x 4.3 mm area took **99 and 110 s** in two runs and **17 MB**. The title was already known, and the surface was moved on purpose.

## Stop a growth and keep the good part

![A growth in VC3D at 20 of 100 steps, and after Stop at 21 with the grown part kept](images/9-stop.png)

**You decide while you watch.** The growth in the picture ran on Windows and its stop was not timed. The times come from eleven growths of one surface on Linux. Five were stopped during the first step and ended in 0.16 to 0.28 s. Six were stopped after steps 5, 10 and 20, up to 22.6 minutes into the growth, and ended in 0.19 to 0.60 s. Villa already has a time limit for growth from a seed, by Chase Hendrick (#2689), which is set before the start. Stop covers normal tracer growth, while corrections and inpainting still run to the end.

**It also tells you when a save was refused.** If editing was switched off during a growth and the store then refused the save, VC3D still said the growth was complete. Now it says that the surface is not saved, and it does not recover the save by itself. We caused the refusal on purpose, by renaming the segment, on `main` and with the change:

| Editing switched off during the growth | Before | Now |
| --- | --- | --- |
| Last message | "Tracer growth completed" | "Growth ended, but the object store refused the grown surface: it is only on screen, not saved." |
| Job seen by an agent | `succeeded` | `failed` |

## Faster unrolling with sheetwalk

[sheetwalk](https://github.com/musicowololo-source/sheetwalk) by musicowololo finds the turns of a scroll by itself. On a piece of PHerc. 0332 with 61 windings, its `make` and `unroll` commands together take **80.6 s instead of 97.5 s, 17% less**, with 16% less processor time and about the same memory. All the surfaces and arrays are the same, and there is no new option to learn ([merged on 30 December](https://github.com/musicowololo-source/sheetwalk/pull/2)).

The gain is small next to the others. Before starting we looked for one or two functions that took 40% of the processor time. The two largest took 31%, so we did not expect much more. About 5 s come from not compiling again at every start, so a longer run gains a smaller share there. The very first run gains almost nothing, 129.8 s against 133.6 s, one run each. These are two runs on each side, on one region of one scroll, 576 slices high, on a Linux machine with 8 threads.

## What this makes possible

The same **8 hours of machine time**, worked out from the unrounded times:

| | Before | Now |
| --- | --- | --- |
| Labels of PHerc. 0841 `w00` | 12 times | **742 times** |
| Labels of 82 surfaces, Paris 4 | not once | **35 times** |
| Seven Reader V5 settings on one sheet | 129 times | **433 times** |

**This makes new tools practical.** One could rebuild a training set whenever its surfaces change, or compare many reading settings in one night.

## Less memory and download

![Six resources before and now, processor time, files written, memory, GPU memory, card energy and download](images/10-resources.png)

- **Labels need no graphics card.** On the 108 turns of PHerc. 0139 the processor works 577 s instead of 1,841 s, **a third**. On Linux memory goes from 3.3 to **2.5 GB**, with shared pages counted once. `w00` also ran on a Colab machine with only **two CPUs**, in 84 s.
- **Flat ink** uses 214 s of processor time instead of 776 s on Windows, and with default settings 2.6 GB of memory instead of 6.8 GB, adding up all processes. Villa's `--loader-threads 4` already brings it to 3.0 GB. On Linux memory goes from 13.6 to **8.5 GB**. With `ink_9um` the graphics card uses **about half the energy**, 2.8 kJ instead of 5.9 kJ, and with Reader V3 about 15% less.
- **Reader V5** reserves **1.0 GiB of GPU memory instead of 6.7 GiB** on a Colab L4, with layer order specified and default batch sizes. An earlier build with the same kernels used **about half the card energy** for the same reading.
- **Seven Reader V5 settings** download **0.37 GB instead of 12.14 GB**, in the same Colab runs as the 66.5 and 222 s, thanks also to the sampler by Ricardo Macêdo. Where a GPU is billed by time, 66.5 s instead of 222 s is **less than a third of the bill**. On a home line the seven original commands downloaded 13.84 GB, because dropped connections were tried again.
- **Fewer files.** The labels of `w00` are 50,022 files instead of 746,570. On a disk with 4 KiB blocks they take 0.20 GB instead of 3.06 GB, calculated from the measured size of every file. The data inside is 23 MB instead of 118 MB. Shotaro Takakura independently proposes a part of this in [ScrollPrize/villa#3103](https://github.com/ScrollPrize/villa/pull/3103). On the full w035 of PHerc. 0139, #3103 took 475 s and this version 77 and 74 s on the same home PC, with 0.75 GB of memory instead of 2.0 GB. Both write 94,623 chunk files, and no label differs at any of the six levels.

**What that means in money and CO2, as an estimate.** Labelling the 82 surfaces of Paris 4 on a rented machine with 8 CPUs:

| | Villa today | This version |
| --- | --- | --- |
| Machine time | about 130 hours, between 94 and 167, estimated | **13 min 25 s**, measured |
| Rent | about $50 | **about $0.09** |
| Electricity | about 4.0 to 4.6 kWh | **under 0.01 kWh** |
| CO2 | about 1.1 to 1.2 kg | **about 2 g** |

This is an estimate with the formula of [ISO/IEC 21031](https://www.iso.org/standard/86612.html), assuming the Italian grid. Both sides use the same method, so the ratio is simply the ratio of the times. The saving returns each time the labels are made again, and nobody has published how often that happens. The calculation is in the [details](#details).

![CO2 of the same labels as blocks of gas next to a person, made once, 10 times and 100 times](images/11-co2.png)

10 and 100 times are examples. After 100 times it would be about 116 kg against 202 g, and a year and a half of machine time against less than a day.

### If a hundred people did it

![A hundred people labelling the same 82 surfaces every week for a year, 76 machines before and one now](images/14-scale.png)

By our estimate one round with Villa's command takes between four and seven days on this machine. With this version the same machine could do at most about 750 rounds a week, if it worked day and night without pauses. In theory that is **one round a week for about 750 people**. For a hundred people the difference in a year is about **6 tonnes of CO2**.

This is a what-if. We do not expect anyone to start a run of five days every week, so the gain we care about is that the work becomes practical, also on an ordinary PC. We do not know how many people would use it.

Three things go up. Flat ink needs more GPU memory, about 50 to 125 MiB more with `ink_9um` and up to about 1 GB more with Reader V3. `--no-compile` avoids it and writes the same file on the page tested, `w043`, but `ink_9um` then takes about three times as long. On coarse volumes the label command can use more memory than before, 2.0 GB instead of 1.55 GB on Linux for the 108 turns at 149.8 µm, where it still takes less than half the time. On one to five small turns it uses 0.24 to 0.29 GB instead of 0.10 to 0.16 GB, and up to 0.40 GB the first time. The label command now also needs numba, which the `label-transfer` extra installs.

## How it was checked

![Selected series of runs as dots, before in grey and now in blue, on a logarithmic scale](images/13-runs.png)

In every row shown, the slowest run of this version is faster than the fastest run of the version before it. Some rows have only one run on a side.

- **Labels.** **1,517,199,726 labelled voxels** compared at the finest level, on four scrolls, with **0 differences** from Villa's `main`. They are 63 surfaces of Paris 4, the 108 turns of PHerc. 0139, the 67 turns of PHerc. 0332 and all of `w00`. Paris 4 was checked with an earlier build, and a later build gave the same labels as that one. The other 19 surfaces of Paris 4 were compared in small windows.
- **Stop.** The four test programs passed **20 times out of 20**. In eleven of eleven runs, saving, restarting VC3D and opening the surface again gave identical data.
- **Reader V5.** Six `batch` maps on three surfaces drawn by lot. Our limit, set before the run, was 2 grey levels. Five stay within it, and the sixth misses it, with 15 of 46.6 million pixels that differ by 3. On the five pages read one at a time, against the public labels, average precision changes by at most 0.0003. When we compare build 375d78f with the original Reader V5 (6b9b3d2) at threshold 128, 4,896 of 12,929,900 labelled pixels change side between ink and background, 0.04%, and at most 0.06% on a single page. The differences come mostly from rounding. The original computes in bfloat16, this version in float16, which has more fraction bits. Compared with the same network in float32 on `w043` of PHerc. 0139, 13.3% of the pixels of the original differ and 1.4% of this version. That is closeness to the float32 reference, on one page, and does not show that letters are easier to read.
- **Flat ink.** On the Windows PC the output file is the same as Villa's. On Linux it is the same on a Colab L4, at 1e82367b, one commit before the last. On a Colab T4 it is the same with `--no-compile`. With the default compile, Villa's version writes a slightly different file after each fresh compile, up to 0.5% of the pixels by one level. The last commit removes that. With its setting three fresh compiles on a T4 gave the same file, and a run of the commit itself gave that file too.
- **Sheetwalk.** Each run leaves 365 files, and 361 are byte for byte the same in every run, with all the surfaces and arrays. The other four are reports, which also change between two runs of the original.
- **Tests.** The proposals add **over a hundred automated Python tests**, plus the test programs for Stop. On Windows, 3 of the label tests and 3 of the ink tests fail, and the same ones fail on Villa's `main`. The work uses public data of **nine scrolls**.

### How each number was obtained

| Number | What it is | Method |
| --- | --- | --- |
| Times before and now | **measured** | The clock of the whole command, from start to end. The chart shows the runs of the series quoted here, the proposals list the others. For flat ink on Windows it has seven runs on each side, from three series, and the medians are 83.9 and 20.3 s. Most long ones were done once. |
| 130 hours for 82 surfaces | **estimated** | Villa's command was stopped after 8 hours with nothing written. It gives each surface to one of 8 threads, so the last giant surfaces finish alone. We timed Villa's own sampling code on random tiles of all 82 surfaces on a PC limited to 8 threads, replayed that queue, and set the scale with two complete Colab runs, on 57 and on 6 surfaces. The result is 128 hours. Each of the two runs predicts the other with an error of 14 to 17%, and with that error the range is 94 to 167 hours. The 19 heaviest surfaces were never run whole with Villa's command, and none of the giant ones was timed on Colab. If they cost as much per point as the 6 surfaces with gaps, it would be 139 to 163 hours. The estimate assumes that memory is enough, and the model puts the peak close to all the memory of that machine. It holds for the Colab machine with 8 CPUs. On the home PC we only have a rougher estimate, 38 to 77 hours. It counts the sampling alone, without writing the files, from the speed of single threads on a busy PC. It is not the same quantity as the 130 hours, and the ratio of about 570, between 420 and 750, holds only for the Colab machine. |
| 3.06 GB and 0.20 GB on disk | **calculated** | The measured size of each of the 746,570 and 50,022 files, rounded up to 4 KiB, the usual block of a Linux disk. One surface, `w00`. |
| Same output | **measured** | Both outputs read back and compared voxel by voxel. For 19 of the 82 surfaces only small windows. |
| Memory, files, download | **measured** | Counted while the command ran. For the labels on Linux and for sheetwalk, memory counts shared pages once. For the other rows it adds up the processes, so shared pages can count twice. |
| Graphics card energy | **measured** | The card's own sensor, so not the whole PC. |
| Electricity | **estimated** | Hours x (8 CPUs x 1.30 W + 51 GB x 0.392 W) x 1.1 for the data centre. 128 h give 4.3 kWh. The 1.30 W assume a 75% load, which was not measured. |
| CO2 | **estimated** | Electricity x 199.6 g per kWh, plus the share of building the server. 4.3 kWh x 199.6 + 303 g = about 1.2 kg. From 50% to 100% load it goes from 1.1 to 1.2 kg, and with the range of the hours from 0.8 to 1.6 kg. |
| Rent | **calculated** | Hours x $0.3885, the list price. Nobody paid it. |
| A hundred people | **what-if** | 100 people x 52 weeks = 5,200 rounds, times the hours of one round. The number of people and rounds is chosen only to show the scale. |

## Try it

**In the browser.** [Open the notebook in Colab](https://colab.research.google.com/github/samuelemuccio/lighter-scroll-work/blob/main/labels.ipynb) and press Run all. It runs Villa's version and this one on the same 6 turns of PHerc. 0139 and compares every voxel. On a standard machine, without a GPU, it takes about 7.5 minutes. In our four runs, with bcb5ca3f against Villa's 9adb258d, this version took 100 to 105 s against 220 to 236 s, with 0 of 14,965,372 voxels different each time.

**On your computer.** This builds the labels of the 108 turns of PHerc. 0139, with no GPU. From an empty Ubuntu 24.04 with 8 virtual CPUs it took **about 14 minutes**, 7 of them to compile `vc-reader`.

<details>
<summary><b>Commands to copy</b></summary>

```sh
apt-get update && apt-get install -y git curl ca-certificates unzip build-essential pkg-config \
  libblosc-dev libblosc2-dev libboost-dev libconcurrentqueue-dev libzstd-dev liblz4-dev libsqlite3-dev \
  nlohmann-json3-dev libcurl4-openssl-dev zlib1g-dev libtiff-dev libpng-dev libjpeg-dev
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv venv --seed --python 3.14 venv
venv/bin/pip install "vc-reader @ git+https://github.com/ScrollPrize/villa.git#subdirectory=vc_reader" --config-settings=cmake.define.VC_READER_ENABLE_CUDA=OFF
venv/bin/pip install "vesuvius[label-transfer] @ git+https://github.com/samuelemuccio/villa@zarr-labels-skip-samples#subdirectory=vesuvius"

curl -LO https://github.com/AndreasHad04/pherc139-unrolled/releases/download/v1.0/PHerc0139_turns.zip
unzip -q PHerc0139_turns.zip -d TURNS
echo '{"transformation_matrix": [[0.125,0,0,0],[0,0.125,0,0],[0,0,0.125,0]]}' > to_level.json
venv/bin/python -m vesuvius.label_processing.voxelize_objs TURNS/turns --transform to_level.json --spatial-shape 2622 828 828 --num_workers 3 --output_path labels.zarr
```

The commands ran as root, so a normal user puts `sudo` before `apt-get`. The download is 328 MB. `to_level.json` scales the surfaces to the size of the labels, here 1/8, and the finest level has 227,360,242 labelled voxels. The turns are by Andreas Hadjinicolaou, version 1.0, CC BY-NC 4.0.

</details>

<details>
<summary><b>The other commands</b></summary>

Ink around a surface

```sh
python -m vesuvius.ink_detection.stos.infer --checkpoint stos.pt --volume ct.zarr --tifxyz SEGMENT --output-stride 4 --batch-size 4 --out ink.zarr
```

Several Reader V5 settings on one sheet

```sh
reader-v5 batch settings.txt --folder tries --keep --tifxyz my_segment/ --zarr https://.../scan.zarr --ckpt reader-v5.pt
```

</details>

## Which setting to use

The defaults are the choice for most people. These are the cases where another setting pays.

| Your case | Setting | What you gain | What you pay |
| --- | --- | --- | --- |
| Labels, and a processor with many cores | `--num_workers 12` | 108 turns at 149.8 µm in 41.9 and 44.9 s, against 113.6 and 117.9 s with 3 | memory not measured with 12 |
| Flat ink with Reader V3, little GPU memory | `--no-compile` | 1,440 MiB instead of 2,098 | no cost seen on `w043`, two runs |
| Flat ink with `ink_9um`, little GPU memory | `--no-compile` | 294 MiB instead of 412 | 73 and 78 s instead of 22 and 31 s |
| Reader V5, very little GPU memory | `--batch-size 1` | 542 MiB instead of 1,042 | 88 and 93 s instead of 50 and 51 s |
| Reader V5, a first look | `--light` | `w058` in 25 s instead of 36 s | single pixels up to 96 levels off |
| Reader V5 `batch` on a home line | the official compact copy of the scan | 39 s instead of 59 s, 77 MB instead of 371 | up to 16% slower on a very fast line |

GPU memory is what PyTorch reserves. The times come from different days, so they compare only within a row. The labels row was measured at bcb5ca3f. The `--batch-size` row is `w043` on one RTX 5070 Ti, with 37ae169, the trial build that the memory commits come from. No small card was tried.

## Problems fixed on the way

- **An agent driving VC3D was told that a failed growth had succeeded.** Now it is told that it failed ([stop](https://github.com/ScrollPrize/villa/pull/3184)).
- **`voxelize_objs` did not start with only the `label-transfer` extra**, because tqdm was missing from it ([labels](https://github.com/ScrollPrize/villa/pull/3183)).
- **`voxelize_objs` said nothing when a surface was outside the volume.** Now it warns, and the help explains how to scale the surfaces ([labels](https://github.com/ScrollPrize/villa/pull/3183)).
- **Reader V5 could write over the mesh, checkpoint or scan it was reading.** Now it refuses before loading the model, and an interrupted `--refine-tifxyz` no longer passes for a good mesh ([batch](https://github.com/samuelemuccio/reader-v5/pull/3)).
- **On Windows, Reader V5 could not write names with accents.** Now it can ([batch](https://github.com/samuelemuccio/reader-v5/pull/3)).

## What did not work, and our own mistakes

![Outcomes of 202 finished studies, 67 did not work and 36 are used in the proposals](images/15-tests.png)

These are the studies finished between 20 and 27 December. For every one that ended up in the proposals, almost two did not work. Some of them, with their numbers:

- **Labels on the graphics card.** The same voxels, but on whole surfaces only 1.2 to 1.3 times faster, because writing the files takes most of the time.
- **Reading a sheet while it is still downloading.** 0.97 times on PHerc. 0483B and 1.03 times on 0191, so no gain.
- **Averaging Reader V5 with other public models.** Never better than Reader V5 alone on the two sheets tested.
- **Growing a surface on several processors.** Repeatable, and about twice as fast as one thread, like today's four threads. On five windows of PHerc. 1447 the points within 4 voxels changed by -0.31 percentage points, with an interval from -0.67 to +0.06. That goes past our limit of -0.5, so it is not proposed here.
- **Following a full turn from a single starting point.** None of 3,836 paths stayed on its sheet all the way round.

We also logged **141 mistakes of our own**, and corrected 126 of them. These mattered most:

- **An earlier, faster version of the labels lost 0.18% of the voxels** on 57 surfaces of Paris 4. The corrected version loses none on them.
- **We misread Villa's progress bar** and wrote that it had read only 4 of the 82 surfaces in 8 hours. We withdrew the sentence.
- **We said that on Linux flat ink was identical with default settings.** Repeated on a Colab T4, 0.5% of the pixels differed by one level. A later test showed that Villa's version alone varies by as much each time it is compiled again. With `--no-compile` the files are the same.
- **We took an automatic trace for one made by hand**, and judged three experiments against it. One is not valid and the other two now carry a correction.

## Why I did this work

I am an Italian student at the University of Bologna. It was my closest friend, who studies humanities and knows how much I like technology, who told me about the scrolls, and they felt like a point where her field meets mine. I wanted to understand how unrolling works and try it myself.

I only meant to run a few tests, and I found hours of waiting. One label run had written nothing when it reached the 8 hour limit we had set. So I started from the steps that were blocking me, and by using the tools I found the problems listed above. I am still using them, and still working on Reader V5.

It is not only about speed. It makes no sense to me to waste electricity and pollute in order to carry this piece of culture forward. That something works is not enough, it has to be done well and use as little as possible.

## Details

The proposals list the runs, the machines, the commits and the limits. The main points are here.

<details>
<summary><b>Machines and conditions</b></summary>

- `w00`, flat ink and the seven settings ran before and after on the same machine. The 82 surfaces ran in two Colab sessions on the same type of machine, and this version took 13 min 25 s and 13 min 20 s. Stop and ink near a surface have no timing for the old workflow.
- The home PC has a Ryzen 9 7900X and an RTX 5070 Ti. The 82 surfaces and the seven settings ran on Google Colab. Stop was timed on Linux from the request to the end of the growth.
- On Linux the flat ink gain is smaller, from 56.6 to 37.9 s on a Colab L4 and from about 108 to 59 s on a Colab T4, both at 1e82367b. In a separate T4 session, with 8 CPUs, the setting of the last commit cost nothing, 56.6 s against 56.5. The absolute times move with the state of the PC, and the proposal lists every series.
- Energy is for the graphics card only, read from its own sensor. For flat ink it includes the card at rest and other programs. For Reader V5 the 15.5 and 7.1 kJ are above the level at rest, and with it the saving is about half. The electricity of the whole PC was not measured. Processor time adds up all cores. How memory was counted is in the table above.
- PHerc. 0139 was in the training data of Reader V5, so the 38 surfaces show scale and not reading quality. They were read once with an earlier commit, 1085bed. The command used up to 11.2 GB of memory and 17.6 GB of disk for the downloaded pieces.
- Stop was timed through the agent bridge, which calls the same function as the button. Five growths ended during the first step, six after steps 5, 10 and 20. The six ran at the same time.
- The cost table is an estimate, not a measurement. The 128 hours come from the method in the table above, and all the "before" figures move with them. The rent uses $0.3885 per hour, the [on-demand price](https://cloud.google.com/products/compute/pricing/general-purpose) of a rented 8 vCPU machine (Google Cloud n2-standard-8, December 2026), which has less memory than the 51 GB of the Colab machine used for the CO2. The CO2 uses the Software Carbon Intensity formula of [ISO/IEC 21031:2024](https://www.iso.org/standard/86612.html), [(E x I + M) per R](https://sci.greensoftware.foundation/).
  - R is one labelling of the 82 surfaces.
  - E is the electricity of the 8 vCPU and 51 GB reserved. It uses [Cloud Carbon Footprint](https://www.cloudcarbonfootprint.org/docs/methodology/) [coefficients](https://github.com/cloud-carbon-footprint/ccf-coefficients/blob/main/output/coefficients-gcp-use.csv), 0.47 W idle and 1.58 W full per vCPU for a second generation EPYC, 0.392 W per GB and a data centre overhead of 1.1. The load was not measured, so the range goes from 50% to 100%. The processor model was not recorded in this run. Other sessions on the same type of Colab machine had an EPYC 7B12.
  - I is 199.6 g per kWh, Italian consumption in 2025, provisional, from [ISPRA](https://www.isprambiente.gov.it/files2026/pubblicazioni/rapporti/r430-2026-2.pdf). The region of the Colab machine is not known, and another grid gives another figure.
  - M is 8 of 224 vCPU of a server that costs 2,321 kg to build and lasts 4 years, about 303 g for the 128 hours.
  - Network, disks and the user's own computer are left out. The same method is used on both sides, so the ratio between them is the ratio of the times, about 570.
  - The pictures use a 75% load and the volume of the gas at 25 °C and 1 atm. The hundred people make 5,200 rounds in a year, about 666,000 hours of machine before and 1,163 now.
- TIFFs, normals and surface frames are sampled as before and were not timed. No model has been trained on these labels.
- The Stop picture shows a small test volume without normal grids. "Saved" appeared about 2 s after the second capture.
- Most long runs were done once. The slowest case for `w00` was a two-CPU Colab machine at 84 s.

</details>

<details>
<summary><b>38 surfaces in one command</b></summary>

![38 public surfaces of PHerc. 0139 read by one command](images/7-38-surfaces.png)

One `batch` command read **38 public surfaces of PHerc. 0139 in both layer orders**, 1,526 cm² of mesh, in 3 h 35 min on one Colab L4. It went on by itself after **52 dropped connections**, and after a forced stop the same command picked up where it was. Add a line to the settings file and it reads only that line. Some of these surfaces overlap, and the picture claims no reading.

</details>

<details>
<summary><b>Label times, commits and Villa's older tool</b></summary>

The commit of this version behind each result:

| Result | Commit |
| --- | --- |
| Labels of `w00` in 39 s, of the 108 turns on the home PC (3.2×) and on Colab with 12 CPUs (2.7×), and of the 67 turns in the earlier series (5.6× in the dot plot) | bcb5ca3f, an earlier commit |
| 108 turns on Colab with 8 CPUs (223 s and peak memory) and two later pairs on the home PC, plus the 67 turns on the home PC (5.1× warm, 4.1× with an empty Numba cache) | ea58fedc, final |
| Processor time and memory of the 108 turns, the 82 surfaces on the home PC, `w00` on two CPUs | 313458d6 |
| Labels of Paris 4 on Colab, 82, 57 and 6 surfaces | 30c62bd7 |
| Number of files of `w00` | 90f67b88 |
| Flat ink on Windows, 90.6 and 81.2 s against 22.5 and 19.2 s | 1e82367b, one commit before the last |
| Flat ink on Windows, processor time, memory and energy | 1dee9953 |
| Flat ink on Linux, Colab L4 | 1e82367b, one commit before the last |
| Flat ink on Linux, Colab T4, times | 1e82367b |
| Flat ink, the same file after a fresh compile | e3d719f3, final |
| Sheetwalk, 80.6 s against 97.5 s | ea8cac7 on 4cabdea |
| One Reader V5 reading on the home PC, time and energy | 375d78f |
| Reader V5 GPU memory on a Colab L4, 6,822 to 1,042 MiB | 92470c3, the final code except for one comment |
| Reader V5 GPU memory for each `--batch-size`, home PC, 6,192 to 1,042 MiB | 37ae169, a trial build |
| Seven Reader V5 settings on Colab, 66.5 s and 0.37 GB | a8d1406 |
| 38 surfaces in one command | 1085bed |
| Notebook, 6 turns | bcb5ca3f against Villa's 9adb258d |

The commits proposed are ea58fedc for the labels, e3d719f3 for flat ink, 39b180d1 for the ink near a surface, 500a1c83 for Stop, 8cde832, ab127a6, f723ef0 and bc4240a for Reader V5, and ea8cac7 for sheetwalk. The older Reader V5 commits in the table were rearranged before publishing, so they are not in the published history. After publication Villa's reviewer added three commits to our branches. e35df78e keeps old normals and frames when a new export fails, and restores the order of `main` when two samples are equally close. Exports with labels alone are unchanged. df91fd76 places the ink correctly on coarser CT levels and on OME-Zarr 0.5. 0893e19a makes Stop work with the neural tracer too, refuses it for custom inpainting and reports saves of corrections correctly. We read that one and did not build it. The times here were taken before them, and the notebook installs the branch with the first. With e35df78e the 67 turns took 36.3 and 35.0 s on the home PC, against 35.5 and 33.7 s without it on the same day, and the labels were the same. On 220 random exports of folded, torn and damaged surfaces e35df78e gives the same labels, normals and frames as `main`, while ea58fedc lost the old output in the 31 that failed. We then added four small fixes. 3f35218a keeps the old labels when an export of labels alone is interrupted, but it still had two gaps. 9053fa60 closes them, so old labels, normals and frames stay together. d1bcb43e keeps samples that round into the volume when the coordinates are very large. The labels had 0 differences on random exports and on the 67 turns after each of them. 1599928f keeps the ink writer from reading the empty space between distant cells. The seven settings were not timed again after the last change of GPU memory. In those runs `batch` reserved 3,134 MiB against 6,900.

- Villa's `main` was timed at adbc99aa for `w00` and Paris 4, and at 54e1f07a for the rest, with no change to the label command between the two.
- The label commit bcb5ca3f was timed three times on `w00` at 38.6, 39.5 and 38.8 s with other work running, and compared with the stored output of `main`, which was timed there once on another day. On the 108 turns of PHerc. 0139 it took 218.4 and 219.3 s against 711.8 and 696.2 s. The final commit, ea58fedc, only frees memory earlier. On Linux it took 0.966 to 0.997 times as long on five cases, median of pairs. On the 108 turns at 74.9 µm it took 223 s against 218 s, where bcb5ca3f was run once. The labels were the same in all of them. On the home PC the final commit took 221.6 and 233.9 s on the 108 turns, against 688.5 and 706.8 s for `main`, about 3 times faster, with 0 of 259,826,824 voxels different. The first picture shows the means of the two pairs of bcb5ca3f. Paris 4 was timed with an earlier commit, 30c62bd7.
- Villa's earlier C++ tool, `vc_tifxyz2zarr_sparse`, was removed in #2440 on 4 November 2026. On five public surfaces of PHerc. 0139 at 2.4 µm (`w037` to `w041`) it was faster on the same PC, 34 s against 86 s for 1,024 slices as the median of three runs with other work running. It used more memory (5.5 GB against 1.7 GB) and wrote fewer files (8,406 against 133,398).
- In 1,500 random blocks, more than 99.99% of the label voxels of each tool are within one voxel of the other's. `voxelize_objs` marks about 37% more voxels because it marks every voxel hit by closely spaced points on the sheet, while the old tool marks only where the sheet crosses whole x, y and z planes.

</details>

<details>
<summary><b>Reader V5, times per page and settings side by side</b></summary>

| Page | Reader V5 | accelerated | `--light` |
| --- | --- | --- | --- |
| 1447 `w058` | 79 s | **36 s** | 25 s |
| 0841 `w00` | 43 s | **23 s** | 16 s |
| 0846B `z11` | 19 s | **13 s** | 11 s |

The 66.5 s for seven settings cover two `batch` calls, so you can look at the first maps before choosing the layer order. In the picture, the same strokes almost disappear in the forward order.

![Reader V5 settings side by side on a crop of PHerc. 0841](images/5-settings-side-by-side.png)

</details>

## Credit

- **Domenico Russo** made Reader V5 and Reader V3 (code MIT, Reader V5 weights CC BY-NC 4.0).
- **Ricardo Macêdo** made the sampler that downloads each piece once, from [sheetstream](https://github.com/ricardokraft11/sheetstream) (MIT), whose `sweep` already reads many surfaces in one run.
- **Teddy Wasserman** added the loader threads of the flat ink command (#2003).
- **Andreas Hadjinicolaou** published the turns of PHerc. 0139 (CC BY-NC 4.0), and **Youssef Nader** the PHerc. 1447 surfaces.
- **musicowololo** made [sheetwalk](https://github.com/musicowololo-source/sheetwalk) (MIT) and published its PHerc. 0332 turns (CC BY-NC 4.0).
- The PHerc. 0483B and 0191 meshes come from `Ahggggg/first-letters-clean-sheets` (CC BY-NC 4.0). The other scans and surfaces are from the Vesuvius Challenge.

The changes keep the formats in use, tifxyz surfaces in and OME-Zarr or TIFF out, and VC3D opens the ink around a surface as it is. Each proposal is offered under the licence of the project it goes to. My page, notebook and charts are MIT, and the pictures made from scans, surfaces or labels keep the licence of their data. [NOTICE.md](NOTICE.md) has the details and the citations of the data.

AI agents wrote the drafts and code and ran the tests. I chose the goals and decided how much computer time to spend. On 27 December I ran four of the examples myself on my PC, flat ink, the 108 turns, ink near a surface and Reader V5, and I stopped a growth in VC3D. The flat ink, label and Reader V5 code changed after that. No new reading is claimed.
