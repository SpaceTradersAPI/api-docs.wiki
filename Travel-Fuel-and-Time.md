Thanks to discord user whyando - Justin#3309 we have a table with the fuel and time requirements when traveling, seperated by flightmode.

`┌─────────┬────────────┬──────┬───────────────┐`
`│ (index) │ flightMode │ fuel │     time      │`
`├─────────┼────────────┼──────┼───────────────┤`
`│    0    │  'CRUISE'  │ 'd'  │ '15 + 0.333d' │`
`│    1    │  'DRIFT'   │ '1'  │ '15 + 3.333d' │`
`│    2    │   'BURN'   │ '2d' │ '15 + 0.167d' │`
`│    3    │ 'STEALTH'  │ 'd'  │ '15 + 0.667d' │`
`└─────────┴────────────┴──────┴───────────────┘`
("at [ship] speed 30",  whyando - Justin#3309)

Translated from his time formula to include ship speeds:
`+---------+-----------------+`
`|  mode   |      time       |`
`+---------+-----------------+`
`| CRUISE  | 15 + 10d/speed  |`
`| DRIFT   | 15 + 100d/speed |`
`| BURN    | 15 + 5d/speed   |`
`| STEALTH | 15 + 20d/speed  |`
`+---------+-----------------+`