You can also customize a lot of details for objects on the watch faces. The variables below can be used in text, for opacity if statements, rotation, location, colors, etc. The best idea is to install my 2 most recent watchfaces (Loop Graph 1 and Loop Gradient Rings) and click through the various objects to see how these are being used.

### Variables sent from Tasker to Watchmaker

- `[tloopbg]` The current reading
- `{tloopbgdate}` Timestamp for the current reading
- `{tdeltanosym}` Delta value without +/- so it can be used for math
- `{tloopdelta}` Delta with +/-
- `{tloopdirection}` Arrow character for the direction
- `{tloopdirectiontext}` Nightscout text for the direction. eg. Flat, SingleUp, etc
- `{tloop30min}` 30 minute BG prediction
- `{tloopbattery}` Loop phone's battery %
- `{tloopcob}` Carbs on Board
- `{tloopiob}` Insulin on Board
- `{tloopolerride}` Currently running override name
- `{tlooptempbasal}` Current Temp Basal
- `{tbg1} through {tbg20}` The last 20 readings. 1 is the newest, 20 the oldest