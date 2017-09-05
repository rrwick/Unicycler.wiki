In this example we look at an assembly where we don't have many long reads. The sample is a _Klebsiella_ genome of about 5.5 Mbp, and we only have 19.8 Mbp of long reads. That's about 3.6x depth of coverage - not very good. There could be a number of reasons this happens - in this case it was due to very uneven barcode distribution (i.e. other samples on the same run had plenty of reads).


### Unicycler output

After running Unicycler with defaults, here is the resulting graph, visualised in Bandage:
[[images/insufficient_long_read_depth_01.png]]

It's not too bad - there is a 3.9 Mbp contig, but it's not complete. In particular, there seems to be a large plasmid which is still in a pretty messy state.

### Bold mode

We can try the assembly again using Unicycler's bold mode:
```
unicycler-runner.py -1 short_1.fastq.gz -2 short_2.fastq.gz -l long.fastq.gz -o assembly --mode bold
```

This may help to complete the assembly but at an increased risk of misassembly (read more [here](https://github.com/rrwick/Unicycler#conservative-normal-and-bold)).

Here is the resulting graph:
[[images/insufficient_long_read_depth_02.png]]

It's better, but only a little. The main difference with the first assembly is that contigs were more aggressively merged together.


### RNA operon

The remaining incomplete part of the chromosome is the RNA operon - not surprising since it is often the longest repeat in the genome. I then grabbed long reads which aligned to this region (see [[Read extraction]]) and BLASTed in Bandage.

Unfortunately, there's nothing to be gained. Some long reads look like this, entering the repeat but not spanning it:
[[images/insufficient_long_read_depth_03.png]]

Others look like this, completely contained in the repeat:
[[images/insufficient_long_read_depth_04.png]]

### Plasmid loop

Will we have more luck in the plasmid? Increasing Bandage's 'Node length per Megabase' setting shows that there are two unresolved spots:
[[images/insufficient_long_read_depth_05.png]]

We'll focus on the left one first a big loop where a 4.5 kbp sequence seems to be repeated many times:
[[images/insufficient_long_read_depth_06.png]]

The Illumina read depth suggests about 6 or 7 copies of the repeat. So to span it completely would take a long read of more than 30 kbp - not impossible, but maybe too much to hope for considering our low long-read depth. And indeed, when we align relevant long read we fail to find any which span the entire thing:
[[images/insufficient_long_read_depth_07.png]]


### Plasmid tangle

The story is much the same for the other incomplete part of the plasmid. This tangle is more than 10 kbp long, and no reads span the entire thing:
[[images/insufficient_long_read_depth_08.png]]


### Conclusions

In a way this all makes sense - if there _were_ long reads which spanned the unresolved repeats, Unicycler should have used them to complete the assembly. I'm afraid that with only 3.6x long-read depth, a confidence complete assembly may not be possible :cry:

However, if all you need is a _plausible_ genome assembly, then you could manually complete assembly with a bit of guesswork. You could guess the RNA operon resolution, perhaps by comparing to reference genomes. You could guess the loop count in the plasmid based on the Illumina read depth ( e.g. six consecutive copies of the repeat). And you could guess a path through the plasmid tangle - again perhaps based on a reference genome with the same sequence. Depending on what you're planning to do with it, a mostly-complete-but-with-some-guesswork assembly could be good enough.
