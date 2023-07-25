# Fuel Costs

Navigating between waypoints within a system or Warping between systems incurs a Fuel Cost.  The actual cost is based on distance traveled and the flight mode.

The formula for each Flight Mode is given below.  $d$ is the distance.  There is a minimum fuel cost of 1.

| Flight Mode| Fuel Cost |
| ---- | ---- |
|  CRUISE  | $d$  | 
|  DRIFT   | $1$  | 
|   BURN   | $2d$ | 
| STEALTH  | $d$  | 

# Travel Time

Travel Time for Navigating between waypoints within a system or Warping between systems is based on distance traveled and the flight mode.

The formula for travel time is given as $round(round(max(1,d))*{multiplier \over speed} + 15)$ where $d$ is the distance, $speed$ is taken from `ship.engine.speed`, and $multiplier$ is taken from the table below.  Note: if the distance is zero, round this to 1.  The result is given as seconds.

|  Flight Mode| Navigation multiplier | Warp multiplier |
| ------- | --- | --- |
| CRUISE  | 15 | 30 | 
| DRIFT   | 150 | 300 |
| BURN    | 7.5 | 15 |
| STEALTH | 30| 60 |

Note: Rounding a zero distance to 1 has not been exhaustively tested (and is known to be wrong for Probes, for whom 0 at CRUISE = 22s, and 0 at BURN = 18s).

Note: Warping requires a warp-drive.  Warp-drives have a maximum range given, although you are generally limited by the amount of fuel rather than the warp range.

# Jump Cooldown

Jumping between systems is instantaneous, but incurs a Cooldown.  Any ship can jump between systems where there is a Jump Gate connection at both ends.  Ships with Jump Drives are able to jump between systems without Jump Gates, although this requires Antimatter as Fuel.

The Jump Cooldown is calculated as $max(60, {d \over  10})$, where $d$ is the distance between the systems, and the Cooldown is either 60 secs, or the distance/10, whichever is the greater number.  

Note: you can Navigate or Warp straight away after Jumping - but you need to wait until your Cooldown has finished before jumping again.

# Calculating Distance 

The distance between systems and waypoints can be calculated using the Euclidean distance formula.  Calculate the distance between systems when Warping or Jumping, and the distance between waypoints when Navigating

The formula is given as 
$\sqrt{(x1-x2)^2 + (y1-y2)^2}$

_Notes: The above has been compiled from information supplied by our discord users_