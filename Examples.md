# Examples

FastPlot includes 30+ runnable examples in the `examples/` directory.

## Running Examples

```matlab
setup;
cd examples

% Run a specific example
example_basic;

% Run all examples (non-interactive)
run_all_examples;

% Interactive demo of all features
demo_all;
```

## Basic Usage

| Example | Description |
|---------|-------------|
| `example_basic` | 10M noisy sine wave with thresholds |
| `example_multi` | 5 sensor lines with shared threshold |
| `example_100M` | 100M point stress test |

## Layouts

| Example | Description |
|---------|-------------|
| `example_dashboard` | Tiled dashboard with bands, shading, and markers |
| `example_dashboard_9tile` | 3x3 grid layout with tile spanning |
| `example_dock` | Two dashboards in a tabbed window |
| `example_linked` | 3 linked subplots with synchronized zoom |

## Data Handling

| Example | Description |
|---------|-------------|
| `example_nan_gaps` | Missing data with sensor dropouts |
| `example_uneven_sampling` | Variable-rate event-driven data |
| `example_vibration` | 20M accelerometer data at 50 kHz |
| `example_ecg` | 5M ECG with arrhythmia detection |

## Visual Features

| Example | Description |
|---------|-------------|
| `example_alarm_bands` | Industrial 4-level alarm zones |
| `example_lttb_vs_minmax` | Side-by-side downsampling comparison |
| `example_themes` | All 5 theme presets |
| `example_toolbar` | Interactive toolbar with cursor, crosshair, export |
| `example_datetime` | Datetime X-axis with auto-formatting |
| `example_visual_features` | Comprehensive feature showcase |

## Sensors and Thresholds

| Example | Description |
|---------|-------------|
| `example_sensor_static` | Static thresholds with Sensor objects |
| `example_sensor_threshold` | Condition-dependent thresholds |
| `example_sensor_multi_state` | Multiple state channels |
| `example_sensor_dashboard` | Sensors in tiled dashboard |
| `example_sensor_registry` | SensorRegistry API usage |
| `example_multi_sensor_linked` | 4-channel linked monitoring |

## Event Detection

| Example | Description |
|---------|-------------|
| `example_event_detection_live` | Event detection with live polling and viewer UI |

## Stress Tests

| Example | Description |
|---------|-------------|
| `example_stress_test` | 5-tab dock with 26 sensors, 60M total points |

## Benchmarks

| Example | Description |
|---------|-------------|
| `benchmark` | FastPlot vs plot() across 10K to 100M points |
| `benchmark_zoom` | Per-frame zoom latency analysis |
| `benchmark_features` | Feature-specific performance measurements |
| `benchmark_resolve` | Sensor.resolve() optimization comparison |
