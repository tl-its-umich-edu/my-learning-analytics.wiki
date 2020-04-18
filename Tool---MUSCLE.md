**MUSCLE**
[MUtiple Sequence Comparison by Log-Expectation](http://www.drive5.com/muscle/)

**Download and install on Ubuntu**
wget http://www.drive5.com/muscle/downloads3.8.31/muscle3.8.31_i86linux64.tar.gz
tar -zxvf muscle3.8.31_i86linux64.tar.gz
mv muscle3.8.31_i86linux64 muscle
mv muscle scripts/   # move to scripts/ directory

http://www.drive5.com/muscle/downloads.htm

**Run muscle**
muscle -in sequences.fasta -out aligned_sequences.aln


**Muscle online web-tool**
http://www.ebi.ac.uk/Tools/msa/muscle/