# StarCraft Battle Outcome Simulator

![Language: Python](https://img.shields.io/badge/Language-Python-238636.svg) ![Model: OOP](https://img.shields.io/badge/Model-OOP-0969da.svg) ![Output: Console](https://img.shields.io/badge/Output-Console-8250df.svg)

#### Python 객체지향으로 지상·공중 유닛의 이동과 전투를 구현한 콘솔 시뮬레이터입니다.

> *같은 이동 명령에도 마린은 걷고 레이스는 날아갑니다.* 이동, 특수 능력, 피해 처리에서 유닛별 동작이 어떻게 달라지는지 콘솔 로그로 확인할 수 있습니다.

## Demo Links

<p align="center">
  <a href="results/console-demo.md"><b>콘솔 실행 결과</b></a> &nbsp;·&nbsp;
  <a href="#pipeline"><b>객체 설계</b></a> &nbsp;·&nbsp;
  <a href="#installation"><b>실행 방법</b></a>
</p>

## Abstract

마린·탱크·레이스를 공통 공격 유닛에서 파생시키고, 공중 유닛에는 비행 동작을 조합했습니다. 한 번의 시뮬레이션에서 유닛 생성, 이동, 능력 사용, 공격과 피해 처리까지 순서대로 실행합니다.

## Pipeline

| 구성 | 역할 |
| --- | --- |
| [`Unit` → `AttackUnit`](src/attack_unit.py) | 체력·이동·공격·피해 처리의 공통 로직 |
| [`Flyable`](src/flyable_unit.py) | 공중 유닛의 이동 동작 |
| [Marine · Tank · Wraith](src/starcraft_simulation_main.py) | 스팀팩, 시즈 모드, 클로킹 처리 |

**Simulation:** 유닛 생성 → 1시 방향 이동 → 능력 사용 → 공격 → 무작위 피해 처리 → 종료 로그

## Demo Results

[콘솔 실행 결과](results/console-demo.md)에서 지상·공중 이동, 능력 사용과 피해 처리 로그를 확인할 수 있습니다.

## Installation

Python 3 표준 라이브러리로 실행합니다. 메인 스크립트의 기존 모듈 이름을 아래 실행 코드에서 실제 파일명에 연결합니다. 저장소 루트에서 실행하세요.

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

[클래스와 상속 예제](examples/) · [Python 연습 코드](practice/)
