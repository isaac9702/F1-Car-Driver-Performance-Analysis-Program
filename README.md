# Formula 1 | Car and driver pace

How much of a driver's pace comes from the car? I built this Python project to look at that question from two angles. I compare teams across the grid, then compare drivers against the average pace of their own team.

## Explore the 2025 season

![Team pace by round in 2025](2025_car_development_trajectory.png)

[Compare the cars](2025_car_performance.png) · [Compare drivers relative to their teams](2025_same_car_driver_performance.png) · [See the full 2022–2025 era](2022_2025_overall_car_performance.png)

The charts use relative scores. Higher is faster. A score of 99 is close to the benchmark, not a prediction that a driver will win 99% of races.

## How the comparison works

- **Qualifying.** Take each driver's fastest valid lap and average the times for each team.
- **Race.** Filter laps with FastF1, take the median lap time for each stint, then average the stint medians. That gives a short stint the same weight as a long one.
- **Car pace.** Compare teams with the fastest team in each session. The season score gives qualifying and race pace equal weight.
- **Driver pace.** Compare each driver's time with their team's average. Pull estimates based on fewer rounds closer to the field average so that one exceptional weekend carries less weight.

A teammate is a useful reference, but the comparison depends on who that teammate is. Different strategies, damage and traffic can still affect the results. A change in the trajectory chart can also reflect the circuit rather than a car upgrade.

## Run the analysis

The three Python scripts cover 2018–2021, 2022–2025 and 2026. The filenames have no extension. From the repository folder, run one script at a time in a Python environment with the following packages installed.

```bash
python -m pip install fastf1 pandas matplotlib
python "F1 Ground Effects Era Car + Driver Performance Analysis"
```

For a different period, use one of these commands.

```bash
python "F1 2018-2021 Car + Driver Performance analysis"
python "F1 2026 Car + Driver Performance Analysis"
```

The first run downloads session data through [FastF1](https://docs.fastf1.dev/) and can take a while. Later runs reuse `f1_cache/`. Run from a fresh copy if you want to preserve the original charts, since the scripts can overwrite generated files. The 2026 charts reflect the rounds available when they were generated.

