# Welcome to nahcrofDB
<img src="https://raw.githubusercontent.com/scuzzles/funapp/refs/heads/main/diagram%20ndb.png" width=600px\>
<br> Above is a diagram showing how writes are handled in nahcrofDB. There will be tests shown below using tests.py to display the speed.
<br><br>
Server Specs:<br>
```
CPU: Intel(R) Core(TM) i3-10110U
RAM: 8GB DDR4
HDD: WDC WD10SPZX-08Z
```
TEST1: making 100 keys on an empty database folder
```
time: 5.602836608886719e-05s
speed: 1,784,810.21 keys/second
keys queued: 100
```
Searching Names starting with test (will return all keynames)
```
--searchnames (test, start) time: 0.017322301864624023
--searchnames (test, start) values returned: 100
```
