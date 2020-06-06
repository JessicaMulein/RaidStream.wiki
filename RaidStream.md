The broad goal is something like this

```
                  _ Raid6A.0
                 /  _ Raid6A.1
                /  /  _ Raid6A.2
               /  /  /  _ Raid6A.3
              /  /  /  /  _ Raid6A.4
             /  /  /  /  /  _ Raid6A.5
Files:      /  /  /  /  /  /  _Raid6A.6
          _/ _/ _/ _/ _/ _/ _/
          G  A  G  A  B  C  F  \
          F  G  A  B  C  D  E   |
          E  F  G  A  B  C  D   |
          D  E  F  G  A  B  C    } Stripe Group
          C  D  E  F  G  A  B   |
          B  C  D  E  F  G  A   |
          A  B  C  D  E  F  G  /
          .  .  .  .  .  .  .
          .  .  .  .  .  .  .
       1: A  B  C  D  E  F  G  ] - A - G are stripes. each A-G group is itself a stripe group
offset 0: 0  0  0  0  0  0  0  ] - SUPERBLOCKS

A should be a data stripe
A-F are likely XOR stripes of A ^ B ^ C.. ^ G ?
G should be an RS stripe

```