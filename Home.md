The broad goal is something like this

```
Files:              _ Raid6A.0
                   /  _ Raid6A.1
                  /  /  _ Raid6A.2
                 /  /  /  _ Raid6A.3
                /  /  /  /  _ Raid6A.4
  Block ID     /  /  /  /  /  _ Raid6A.5
 /            /  /  /  /  /  /  _Raid6A.6
NB          _/ _/ _/ _/ _/ _/ _/  - -  FS = File Size, BS = Block Size (eg 4000000): FS/BS=NB Num Blocks
NB - 1      G  A  B  C  D  E  F  \
            F  G  A  B  C  D  E   |
            E  F  G  A  B  C  D   |
            D  E  F  G  A  B  C    } Stripe Group  (NG Num Groups)
            C  D  E  F  G  A  B   |   composed of Stripe IDs (A-G)
            B  C  D  E  F  G  A   |
NB - N      A  B  C  D  E  F  G  /
.           .  .  .  .  .  .  .
.           .  .  .  .  .  .  .
1     4000: A  B  C  D  E  F  G  ] - A - G are stripes. each A-G group is itself a stripe group
0        0: 0  0  0  0  0  0  0  ] - SUPERBLOCKS
   \______/
      \_ Offset in Bytes

NG (Num Groups) = NB (Num Blocks) / NS (Num Stripes = 7) ?

```



Theoretical concept? TODO: Is this data safe?
# Stripe Group ID
* A - DATA
* B - DATA
* C - DATA
* D - A ^ B ^ C
* E - RS(A)
* F - RS(B)
* G - E ^ F ?

Blocksize is chosen at 4KB due to hardware and filesystem common findings.
\# blocks on the each file is file size / blocksize. anything leftover is not counted/used. Each drive will store its actual capacity. Should be able to use at least the smallest common disk and error if not possible. Experimentally hope to add more RS/XOR blocks/algorithms and fill out the extra space with some extra data somehow.

base offset is 4KB in (row 0 is superblock)
from there on everything is just % N (= 7 for G)
Take desired byte offset, convert into integer block number
which stripe it's on will be block number % N


Links:
* http://raid-recovery-guide.com/raid5-parity.aspx
* https://www.dataclinic.co.uk/raid-parity-xor/
* https://www.drdobbs.com/cpp/reed-solomon-error-correction/184410107
* https://github.com/ypk4/RAID-FlexDPDP
* https://github.com/ourlifeinkodaks/RAID-Device-driver/blob/master/raid4-test.c
* https://www.cs.cmu.edu/~guyb/realworld/reedsolomon/reed_solomon_codes.html
* https://web.eecs.umich.edu/~sugih/courses/eecs489/lectures/27-ErrorControl.pdf
* Due to the block nature of our device, I have a future hope to implement OFFSystem as a supported algorithm https://en.wikipedia.org/wiki/Owner-Free_File_System

At the end of the project, I hope to have a roughly fstream compatible, seekable, multi-parity support wrapper.