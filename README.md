# StarCraft Battle Outcome Simulator

#### Python 클래스로 유닛의 이동, 공격, 특수 능력을 모델링한 콘솔 전투 시뮬레이터

`Python` · `OOP` · `Console simulation`

[동작 흐름](#pipeline) · [실행 참고](#running) · [저장소 구성](#repository-layout)

## Overview

기본 유닛 클래스에서 공격 유닛을 파생하고, 지상 유닛과 공중 유닛의 이동을 별도로 구현했습니다. 유닛의 행동과 피해 처리 결과는 콘솔 로그로 확인할 수 있습니다.

## Pipeline

| 단계 | 처리 |
| --- | --- |
| 유닛 생성 | Marine, Tank, Wraith 객체 생성 |
| 이동 및 스킬 | 지상·공중 이동과 스팀팩, 시즈 모드, 클로킹 처리 |
| 전투 | 공격과 무작위 피해량을 처리하고 결과를 콘솔에 출력 |

## Running

[메인 스크립트](src/starcraft_simulation_main.py)는 `Attack` 모듈을 가져오도록 되어 있습니다. 현재 저장소에서는 해당 클래스가 [`src/attack_unit.py`](src/attack_unit.py)에 있어, 메인 실행 전에 모듈 경로 조정이 필요합니다.

## Repository Layout

| 경로 | 내용 |
| --- | --- |
| [`src/`](src/) | 전투 시뮬레이션 및 유닛 클래스 |
| [`examples/`](examples/) | 클래스, 상속, 오버라이딩 예제 |
| [`practice/`](practice/) | Python 객체지향 연습 |
