# Assembly - _Canu_
The sequences used were produced from PacBio sequencing, a long-read sequencer. To assble the genome the software Canu was used as it is a _de novo_ whole-genome assembler used to assemble long-reads.  
  
Code:
~~~
canu \
 -p lferriphilum \
 -d $OUTPUT \
 genomeSize=2.4m \
 useGrid=false \
 maxThreads=4 \
 -pacbio $INPUT/*
~~~
With the basic parametes `-p` as an index for the output files `-d`. `genomeSize` is set as an approximate genome size of the fasta file that is input. `useGrid=false` restrict canu to run only on the current machine, simplyfying the process and making it less computationally heavy, `maxThreds` just sets the max threads allowed to use by the machine. On the last line `pacbio` is specified to tell canu that the input files are created by PacBio.  
# Assembly evaluation - _QUAST_



# Annotation - _Prokka_



# Synteny comparison - _blastn_