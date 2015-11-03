@2015 by Chong Chu and Yufeng Wu. This software is provided ``as is” without warranty of any
kind. In no event shall the author be held responsible for any damage resulting from the
use of this software. The program package, including source codes, executables, and this
documentation, is distributed free of charge.
A manuscript for this software is submitted to PLoS One.
If you use this program in a publication, please cite the following reference:  
Chong Chu, Rasmus Nielsen and Yufeng Wu,
REPdenovo: Inferring de novo repeat motifs from short sequence reads, PLoS One, 2015, submitted.
Please check back this site for more up-to-date information on citing this software.

## **Functionalities and Usage of REPdenovo**
Based on the simple idea of frequent k-mer assembly, REPdenovo provides much more
functionalities than REPARK. REPdenovo supports the following main functionalities. 

1. Assembly. This step performs k-mer counting. Then we find frequent k-mers whose frequencies are over certain threshold. We then assemble these frequent k-mers into consensus repeats (in the form of contigs). Then we merge the constructed contigs to more completeness ones.

2. Scaffolding. We use paired-end reads to connect repeat contigs into scaffolds, also provide the average coverage (indicates the copy number) for each constructed repeats.

## **Dependencies**
1. A k-mer counting tool. REPdenovo uses Jellyfish program for performing k-mer counting. Jellyfish can be downloaded from https://github.com/gmarcais/Jellyfish.

2. A reads assembler. REPdenovo uses Velvet at this point. In the future, we may support different assembler. Velvet can be downloaded from: https://www.ebi.ac.uk/~zerbino/velvet/. Caution: if you want to assemble k-mers that are longer than 30 bp, you need to recompile Velvet to let it work with longer sequence length. For example: make ’MAXKMERLENGTH=60’. This makes Velvet work for k-mer length up to 60. 

3. Reads mapping. REPdenovo uses BWA. BWA can be downloaded from https://github.com/lh3/bwa.

4. Sequence processing utilities. These include the commonly used samtools. Our code also uses bamtools (https://github.com/pezmaster31/bamtools), but bamtools is not required to be installed.

## **Download and Install**
First, download the whole folder from https://github.com/Reedwarbler/REPdenovo, including the subfolder TERefiner and ContigsMerger-v0.1.9.

By default, users can directly run the tool and there is no need to install if you have all the dependencies installed. However, on some machines users may fail to run the pre-compiled tools TERefiner_1 and ContigsMerger, then users need to compile by themselves and run the follow commands:

cd TERefiner  &&  make  &&  cd .. 

cd ContigsMerger-v0.1.9  &&  make  &&  cd .. 

cp ./TERefiner/TERefiner_1 ./  &&  cp ./ContigsMerger-v0.1.9/ContigsMerger ./ 

chmod +x ./TERefiner_1  &&  chmod +x ./ContigsMerger 
