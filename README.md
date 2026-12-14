# Sprint Rep Time Calculator

Estimate a target time for a sprint workout using known race or rep times and intended intensity. This is a small, dependency-free HTML and JavaScript project.

## Try it

Open `index.html` in a browser. Enter a target distance in meters, intensity from 1 to 100 percent, and at least one known time in seconds.

For example, enter 200 m at 85% intensity and a known 200 m time of 24 seconds. The calculator returns 28.24 seconds.

## How it estimates

- For a distance with a known time, divide that time by the intensity fraction.
- For a distance between two known times, interpolate their pace coefficients using a square-root distance model.
- Outside the known distances, apply the closest known result's coefficient.

The calculator uses a training heuristic. Estimates depend on the entered times and become less reliable outside the distances supplied.
