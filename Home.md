Welcome to the Civils_Progs wiki!


load the bootstrap then run the bootstrap

`wget run https://raw.githubusercontent.com/scrouds1/Civils_Progs/master/q/bootstrap`


* u for up - digs and takes a number parameter
* d for down  - digs and takes a number parameter
* f for forward  - digs and takes a number parameter
* b for back - digs and only does one, turn around if you need more
* r for right
* l for left
* q is the quarry program from civil
* p is to place a block.  takes u(p) for up d(own) for down otherwise places in front
* i is inspect.  takes u(p) for up d(own) for down otherwise says what's in front
* s for select.  enter a slot number, default is 1
* m is mine a block.  takes u(p) for up d(own) for down otherwise mines what's in front


MY MINING COMMAND

chunk loader radius 9 in axis

`q -dim 120 2 70  -invert f -oreQuarry t -blacklist skip.txt -dumpCompareItems t `

this  runs the q (quarry) program, setting dimesntions at length, width, height.  Then whether to invert.  f means go down, t means to go up.  always keep the oreQuarry, blacklist and dump compare flags