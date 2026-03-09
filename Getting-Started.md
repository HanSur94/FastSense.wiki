# Getting Started

## Basic Plot

```matlab
setup;

fp = FastPlot();
x = linspace(0, 100, 1e7);  % 10M points
y = sin(x) + 0.1*randn(size(x));
fp.addLine(x, y, 'DisplayName', 'Sensor 1');
fp.render();
```

Zoom and pan interactively — FastPlot re-downsamples in real time.

## Adding Thresholds

```matlab
fp = FastPlot('Theme', 'dark');
fp.addLine(x, y, 'DisplayName', 'Pressure');

% Constant threshold with violation markers
fp.addThreshold(0.8, 'Direction', 'upper', 'ShowViolations', true, 'Color', 'r', 'Label', 'High Limit');
fp.addThreshold(-0.8, 'Direction', 'lower', 'ShowViolations', true, 'Color', 'b', 'Label', 'Low Limit');

fp.render();
```

## Multiple Lines

```matlab
fp = FastPlot('Theme', 'scientific');
fp.addLine(x, sin(x), 'DisplayName', 'Channel A');
fp.addLine(x, cos(x), 'DisplayName', 'Channel B');
fp.addLine(x, sin(2*x), 'DisplayName', 'Channel C');
fp.render();
```

Colors are auto-cycled from the theme's palette.

## Visual Annotations

```matlab
fp = FastPlot('Theme', 'industrial');
fp.addLine(x, y, 'DisplayName', 'Temperature');

% Horizontal alarm bands
fp.addBand(85, 95, 'FaceColor', [1 0.3 0.3], 'FaceAlpha', 0.15, 'Label', 'High Alarm');
fp.addBand(-95, -85, 'FaceColor', [0.3 0.3 1], 'FaceAlpha', 0.15, 'Label', 'Low Alarm');

% Shaded region between curves
fp.addShaded(x, y + 0.5, y - 0.5, 'FaceColor', [0.3 0.7 1], 'FaceAlpha', 0.2, 'DisplayName', 'Envelope');

% Event markers
fp.addMarker([10 30 70], [0.9 0.9 0.9], 'Marker', 'v', 'MarkerSize', 10, 'Color', [1 0 0], 'Label', 'Events');

fp.render();
```

## Dashboard Layout

```matlab
fig = FastPlotFigure(2, 2, 'Theme', 'dark', 'Name', 'Monitoring Dashboard');
fig.setTileSpan(1, [1 2]);  % top tile spans both columns

fp1 = fig.tile(1);
fp1.addLine(x, y, 'DisplayName', 'Pressure');
fig.tileTitle(1, 'Pressure');

fp2 = fig.tile(2);
fp2.addLine(x, cos(x), 'DisplayName', 'Temperature');
fig.tileTitle(2, 'Temperature');

fp3 = fig.tile(3);
fp3.addLine(x, randn(size(x)), 'DisplayName', 'Vibration');
fig.tileTitle(3, 'Vibration');

fig.renderAll();
```

## Toolbar

```matlab
fp = FastPlot('Theme', 'dark');
fp.addLine(x, y);
fp.render();

tb = FastPlotToolbar(fp);
```

Toolbar provides: Data Cursor, Crosshair, Toggle Grid, Toggle Legend, Autoscale Y, Export PNG, Refresh, and Live Mode buttons.

## Linked Axes

```matlab
fig = figure;
ax1 = subplot(2, 1, 1);
fp1 = FastPlot('Parent', ax1, 'LinkGroup', 'sensors');
fp1.addLine(x, sin(x), 'DisplayName', 'Pressure');
fp1.render();

ax2 = subplot(2, 1, 2);
fp2 = FastPlot('Parent', ax2, 'LinkGroup', 'sensors');
fp2.addLine(x, cos(x), 'DisplayName', 'Temperature');
fp2.render();
```

Zoom/pan in one subplot and the other follows.

## Datetime Axes

```matlab
x = datenum(2024,1,1) + (0:99999)/86400;
y = sin(2*pi*(1:100000)/86400);

fp = FastPlot();
fp.addLine(x, y, 'XType', 'datenum', 'DisplayName', 'Daily Cycle');
fp.render();
```

Or with MATLAB datetime objects (auto-detected):
```matlab
dt = datetime(2024,1,1) + hours(0:999);
fp.addLine(dt, randn(1,1000));
```

## Next Steps

- [[API Reference: FastPlot]] — full constructor options, properties, and methods
- [[API Reference: Dashboard]] — FastPlotFigure, FastPlotDock layouts
- [[API Reference: Sensors]] — state-dependent thresholds
- [[Examples]] — 30+ runnable examples
