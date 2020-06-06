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
          G  A
          F  G
          E  F
          D  E
          C  D
          B  C
          A  B
          .
          .
       1: A  B  C  D  E  F  G  ] - A - G are stripes. each A-G group is itself a stripe group
offset 0: 0  0  0  0  0  0  0  ] - SUPERBLOCKS
```