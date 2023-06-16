Thanks to our discord users we have a table with the fuel and time requirements when traveling, seperated by flightmode.

| (index)| flightMode | fuel |
| ---- | ---- | ---- |
|    0    |  CRUISE  | $d$  | 
|    1    |  DRIFT   | $1$  | 
|    2    |   BURN   | $2d$ | 
|    3    | STEALTH  | $d$  | 

d is the distance

And the updated time formula

|  mode   | multi |
| ------- | --- |
| CRUISE  | 15 | 
| DRIFT   | 150 |
| BURN    | 7.5 |
| STEALTH | Unknown |

$round(round(d)*{multi \over speed} + 15)$  