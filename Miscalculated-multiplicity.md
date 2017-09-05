This hybrid assembly resulted in a nice looking chromosome and three little plasmids, but then there's a linear contig and odd loop. This one is a doozy - you've been warned! 😬
[[images/miscalculated_multiplicity_01.png]]


### Illumina graph

There's two parts of the final assembly I want to understand: the linear contig and the loop made of eight contigs. I wanted to see what these sequences were doing in the Illumina graph (`001_best_spades_graph.gfa`), so I BLASTed them in Bandage:
[[images/miscalculated_multiplicity_02.png]]

The Illumina graph looks pretty good (no dead ends) but it's quite tangled around that region. To get my head around it, I had Bandage visualise just the contigs which had good BLAST hits. I did this by drawing the graph and then progressively hiding contigs (with delete) until I could only see what I wanted. Increasing the 'Node length per Megabase' setting makes this part of the graph a bit more palatable:
[[images/miscalculated_multiplicity_03.png]]

