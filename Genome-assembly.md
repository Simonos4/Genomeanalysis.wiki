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
^^ -p ^^ is a index
# Assembly evaluation - _QUAST_



# Annotation - _Prokka_



# Synteny comparison - _blastn_