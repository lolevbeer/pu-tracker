# Batch PU Tracker

A single-page tool for batch pasteurizing beer in a tank by recirculating it through a heat exchanger. You log tank temperatures during the run; it totals pasteurization units (PUs) live and tells you when to start cooling.

Built for Lolev Beer.

## Use

Open `index.html` in a browser. There is no build step and no server.

1. Log the tank temperature about once a minute, more often near the peak. The hot liquor temperature is optional.
2. Follow the heading. It gives a clock time and countdown for the switch to cooling, then says "Start cooling now."
3. Keep logging until the tank is below 140°F (60°C).
4. Copy the log as CSV into the batch record.

The run is saved in the browser's local storage on that device only.

## How PUs are counted

- PUs per minute = 1.393 ^ (°C − 60), counted only at 140°F (60°C) and above.
- Temperature is treated as a straight line between readings.
- Between readings the app carries the measured climb forward for up to 3 minutes and stops estimating after 5 minutes.
- The cooling trigger fires when PUs earned plus the expected cool-down PUs reach the target.

## Settings

| Setting | Default |
|---|---|
| Target PUs | 75 |
| Max temp | 152°F |
| Min peak | 145°F |
| Expected cooling rate | 2°F per minute |
| Units | Fahrenheit or Celsius |

## Notes

- Log the coldest beer in the tank: the thermowell or the line leaving the tank, not the exchanger outlet.
- Styling follows shadcn/ui's neutral tokens in plain CSS. It does not use the shadcn React components.
