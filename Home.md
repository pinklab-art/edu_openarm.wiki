# edu_openarm

OpenArm v1 실습 코드. Ubuntu 24.04 · ROS 2 Jazzy 기준.

## 준비물

- OpenArm v1 본체
- CAN FD 어댑터 PEAK-System PCAN-USB Pro FD (드라이버 `peak_usb` 는 Ubuntu 커널에 포함)
- OpenArm mini 리더암 (teleop)
- USB 웹캠 2대 (LeRobot imitation learning)
- ROS 2 Jazzy

## 작업 순서

| 순서 | 문서 | 내용 |
| --- | --- | --- |
| 1 | [설치 및 빌드](설치-및-빌드) | clone · rosdep · colcon build · ROS discovery 범위 |
| 2 | [실물 준비](실물-준비) | CAN FD 설정 · 모터 검사 · 영점 세팅 |
| 3 | [시뮬레이션과 실물 실행](시뮬레이션과-실물-실행) | MuJoCo 시뮬 · 실물 bringup · 안전 필터 |
| 4 | [MoveIt 예제](MoveIt-예제) | Plan & Execute · joint goal · pose goal · Cartesian path · Servo |
| 5 | [mini teleop](mini-teleop) | mini 리더암 세팅 · teleop |
| 6 | [LeRobot imitation learning](LeRobot-imitation-learning) | 시연 기록 · ACT 학습 · policy 추론 |

패키지별 역할은 [패키지 구성](패키지-구성), 자주 만나는 메시지는 [문제 해결](문제-해결)에 있다.

시뮬레이션은 `openarm_sim`, 실물은 스크립트로 CAN FD 설정·모터 검사·영점 세팅을 마친 뒤 `openarm_bringup` 을 띄우고,
그 위에서 `openarm_moveit`·`openarm_safety`·`openarm_mini` 를 같은 명령으로 쓴다. `openarm_lerobot` 은 실물에서만 쓴다.
