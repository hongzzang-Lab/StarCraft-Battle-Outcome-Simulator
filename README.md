# StarCraft Battle Outcome Simulator

![Language: Python](https://img.shields.io/badge/Language-Python-238636.svg) ![Model: OOP](https://img.shields.io/badge/Model-OOP-0969da.svg) ![Output: Console](https://img.shields.io/badge/Output-Console-8250df.svg)


#### A Python console simulator for ground and air unit movement, abilities, and combat.

> *Give the same move command to a Marine and a Wraith, and one walks while the other flies.* The console shows how each unit moves, uses its ability, and takes damage.

## Demo Links

<p align="center">
  <a href="results/console-demo.md"><b>Sample console output</b></a> &nbsp;·&nbsp;
  <a href="#pipeline"><b>Class design</b></a> &nbsp;·&nbsp;
  <a href="#installation"><b>Run the demo</b></a>
</p>

## Abstract

Marine, Tank, and Wraith share a common attack-unit class. Flying units combine combat behavior with a separate flight class. A scripted encounter logs unit creation, movement, abilities, attacks, and damage.

## Pipeline

| Component | Role |
| --- | --- |
| [`Unit` → `AttackUnit`](src/attack_unit.py) | Shared health, movement, attack, and damage handling |
| [`Flyable`](src/flyable_unit.py) | Air movement |
| [Marine, Tank, and Wraith](src/starcraft_simulation_main.py) | Stimpack, siege mode, and cloaking behavior |

**Simulation:** Spawn units → move toward one o'clock → use abilities → attack → apply random damage → end the encounter

## Demo Results

See [sample console output](results/console-demo.md) for the movement, ability, and damage logs. The simulator prints its messages in Korean.

## Installation

Run the demo from the repository root with Python 3. The script below maps the original import names to the current module filenames.

```shell
cd src
python - <<'PY'
import runpy
import sys

import attack_unit
import flyable_unit

sys.modules['Attack'] = attack_unit
sys.modules['flyableunit'] = flyable_unit
runpy.run_path('starcraft_simulation_main.py', run_name='__main__')
PY
```

[Class and inheritance examples](examples/) · [Python practice scripts](practice/)
