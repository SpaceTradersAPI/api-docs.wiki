Thanks to our discord users we have a table with the fuel and time requirements when traveling, seperated by flightmode.

| flightMode | fuel |
| ---- | ---- |
|  CRUISE  | $d$  | 
|  DRIFT   | $1$  | 
|   BURN   | $2d$ | 
| STEALTH  | $d$  | 

d is the distance

And the updated time formula

|  mode   | in system multi | warp multi |
| ------- | --- | --- |
| CRUISE  | 15 | 20 | 
| DRIFT   | 150 | 200 |
| BURN    | 7.5 | Unknown |
| STEALTH | Unknown | Unknown |

$round(round(d)*{multi \over speed} + 15)$  

Speed is part of the ship structure. See `ship.engine.speed`.