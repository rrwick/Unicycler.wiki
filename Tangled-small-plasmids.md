If your sample has multiple small plasmids that are all very very different from each other, then Unicycler will probably assemble them separately with only the Illumina reads - easy! But if there are multiple small plasmids which share a lot of sequence in common, they may tangle together in the Illumina graph. This can be a problem because small plasmids can sometimes be very underrepresented in long read sequencing, so Unicycler may not successfully separate them.


This example looks at one such case. Here is the Unicycler output in the 'Bridged assembly graph' section towards the end of the pipeline:
```
Component   Segments   Links   Length      N50         Longest segment   Status    
    total         10      12   5,701,892   5,264,363         5,264,363             
        1          1       1   5,264,363   5,264,363         5,264,363     complete
        2          1       1     187,611     187,611           187,611     complete
        3          1       1     147,931     147,931           147,931     complete
        4          1       1      89,345      89,345            89,345     complete
        5          6       8      12,642       4,264             4,414   incomplete
```

One incomplete component! Here's what the graph looks like in Bandage, where that incomplete component is clear as day:
[[images/small_plasmids_01.png]]

It's a bit hard to see what's going on, so in Bandage I have [set the scope](https://github.com/rrwick/Bandage/wiki/Graph-scope#around-nodes) to just those nodes and increased the 'Node length per Megabase' setting to a very high value (100000). Redrawing the graph makes it a lot more clear:
[[images/small_plasmids_01.png]]

The three main parts of this 