# N Performance Dash – IGPE LPI Custom Edition

**Version 1.9.2 | Hyundai Grandeur IGPE 3.0 LPI | Gen5W | NEMESIS**

[한국어](#프로젝트-소개) · [English](#english) · [Download](https://github.com/korealake/N-Performance-Dash-LPI-/releases)

## 프로젝트 소개

본 프로젝트는 L3V3L-Z3R0님의 N Performance Dash를 기반으로 현대 더 뉴 그랜저 IG PE 3.0 LPI 차량에 맞춰 수정한 커스텀 대시보드입니다.

기존 개발자의 우수한 차량 데이터 처리 및 대시보드 기능을 기반으로, 순정 내비게이션과의 일체감, 주행모드별 디자인, 화면 전환 효과 및 조작 편의성을 개선하는 것을 목표로 합니다.

## 1. 주요 개선사항 (v1.9.2)

- 주행모드별 테마 자동 전환
- 주행모드별 사용자 지정 테마 설정
- 부드러운 테마 전환 애니메이션 적용
- RPM 게이지 그래픽 및 렌더링 개선
- RPM 전환 애니메이션 추가
- MAP 버튼 1초 길게 누르기를 통한 대시보드 호출 기능(1초 눌렀다 손가락 때야됨 , 개선 예정)
- TRACK 버튼 입력 처리 서비스 추가(USB로 음악감상 시) , 카플레이 안드로이드오토 실행시 휴대폰 내부 파일 재생 확인 안됨
- 상단 실시간 시계 추가 (AM/PM)
- 배터리 전압 표시 위치 변경
- NEMESIS USB 설치 패키지 구성

## 2. 주행모드별 기본 테마

| Drive Mode | Theme |
|---|---|
| ECO | Arctic White |
| COMFORT | N Black Ice |
| SPORT | N Carbon |

차량의 주행모드에 따라 대시보드 테마가 자동으로 변경되며, 사용자 설정을 통해 다른 테마를 선택할 수 있습니다.

### 지원 테마

- N Original
- Arctic White
- Pure Black
- N Black Ice
- N Carbon

## 3. 실시간 차량 정보

- 엔진 회전수 (RPM)
- 차량 속도 (km/h)
- 실제 변속기 기어 단수
- 주행모드
- 엔진오일 온도
- 변속기 오일 온도
- 냉각수 온도
- 외기 온도
- 배터리 전압
- 타이어 공기압 (TPMS)
- 가속 페달 개도량
- 브레이크 압력
- G-Force Meter
- 스티어링 조향각
- 실시간 시계

일부 차량 데이터는 참고용이며, 순정 계기판 및 전문 진단 장비를 대체하지 않습니다.

## 4. 기존 버전과의 차이점

| Feature | Original v1.0.36 | Custom v1.9.2 |
|---|---|---|
| 실시간 차량 정보 | 지원 | 지원 |
| 5가지 테마 | 지원 | 지원 |
| SPORT 모드 자동 실행 | 지원 | 기존 기능 기반 |
| 주행모드별 테마 전환 | 수동 선택 중심 | 자동 전환 |
| 테마 전환 애니메이션 | 기본 전환 | 개선 |
| RPM 그래픽 | 기본 디자인 | 렌더링 개선 |
| MAP 버튼 길게 누르기 | 공개 설명에 없음 | 추가 |
| TRACK 버튼 입력 처리 | 공개 설명에 없음 | 서비스 추가 |
| 실시간 시계 | 없음 | 추가 |
| 설치 패키지 | NEMESIS | NEMESIS USB |

## 5. 지원 차량

본 프로젝트는 아래 차량 사양을 기준으로 합니다.

| 항목 | 사양 |
|---|---|
| 제조사 | Hyundai |
| 차량 | The New Grandeur IG PE |
| 엔진 | 3.0 LPI |
| 변속기 | 6-Speed Automatic |
| 내비게이션 | Korean Gen5W |
| 기준 연식 | 2020 |
| 기준 헤드유닛 품번 | 96560G8JA0 |
| 기준 펌웨어 | IGPE21.KOR.S5W_M.V039.001.260902 |
네메시스 1.17.2 버전에서 사용하고 있으며, 그외 버전은 확인 못했습니다.

다른 연식, 엔진, 차량 및 펌웨어에서는 정상 작동을 보장하지 않습니다.

## 6. 다운로드 및 설치

[최신 버전 다운로드 – Releases](https://github.com/korealake/N-Performance-Dash-LPI-/releases)

설치 파일:

[N-Performance-Dash-IGPE-1.9.2-Nemesis-USB.zip](./N-Performance-Dash-IGPE-1.9.2-Nemesis-USB.zip)

### USB 설치

1. 설치용 ZIP 파일을 다운로드합니다.
2. 외부 ZIP 파일의 압축을 해제합니다.
3. NEMESIS.data 파일과 packages 폴더를 USB 최상위 경로에 복사합니다.
4. 차량을 안전한 장소에 주차합니다.
5. 호환되는 NEMESIS Manager 환경에서 설치를 진행합니다.
6. 네메시스로 진입하여 설치된 N Performance Dash IGPE를 실행 하거나 Map 물리버튼을 1초간 누른 후 해제합니다.

기존 버전과 APK 패키지명 및 서명이 다르므로 별도 앱으로 설치될 수 있습니다. 기존 앱과의 기능 중복 및 충돌 여부를 확인해 주세요.

## 7. N Active Sound Studio (N ASS)

원본 프로젝트의 N ASS 관련 UI를 유지하고 있습니다.

다만 커스텀 버전의 APK 서명이 원본과 다르므로 N ASS 연동 호환성에 대한 추가 확인이 필요합니다.

## 8. 개발 방향

- 대시보드 그래픽 완성도 향상
- 주행모드별 사용자 경험 개선
- Gen5W 환경에서의 최적화
- 물리 버튼 연동 편의성 개선
- 실시간 차량 데이터 표시 안정성 개선
- 지속적인 오류 수정 및 호환성 검증

## 9. Credits

본 프로젝트는 다음 개발자의 프로젝트를 기반으로 제작되었습니다.

**Original Developer: L3V3L-Z3R0**

Original Project:
https://github.com/L3V3L-Z3R0/N-Performance-Dash

**Custom Edition: korealake**

훌륭한 프로젝트를 개발하고 공유해 주신 원 개발자님께 감사드립니다.

원본 코드 및 리소스의 권리는 해당 권리자에게 있습니다.

## 10. Disclaimer

본 프로젝트는 현대자동차의 공식 소프트웨어가 아닌 개인 개발 프로젝트입니다.

설치 전 차량 및 내비게이션의 호환성을 반드시 확인하시기 바랍니다. 추가된 백그라운드 서비스와 차량 연동 기능은 실차 환경에 따라 작동 여부가 달라질 수 있습니다.

모든 설치 및 설정 변경은 차량을 안전하게 주차한 상태에서 진행하시기 바랍니다.

---

# English

## N Performance Dash – IGPE LPI Custom Edition

A customized performance dashboard for the Hyundai The New Grandeur (Azera) IG PE 3.0 LPI with the Korean Gen5W infotainment system.

This project is based on the original N Performance Dash developed by L3V3L-Z3R0, with additional improvements focused on visual quality, driving-mode integration, animations, and usability.

## What's New in v1.9.2

- Automatic theme switching based on driving mode
- Customizable driving-mode themes
- Smooth theme transition animations
- Improved RPM gauge rendering
- Animated RPM transitions
- MAP button long-press support (1 second)
- TRACK button input service
- Real-time AM/PM clock
- Revised battery voltage position
- NEMESIS USB installation package

## Default Driving Mode Themes

| Mode | Theme |
|---|---|
| ECO | Arctic White |
| COMFORT | N Black Ice |
| SPORT | N Carbon |

## Target Vehicle

- Hyundai The New Grandeur IG PE
- 3.0 LPI Engine
- 6-Speed Automatic Transmission
- Korean Gen5W Infotainment System

## Download

[Download – Releases](https://github.com/korealake/N-Performance-Dash-LPI-/releases)

## Credits

Original Developer: [L3V3L-Z3R0](https://github.com/L3V3L-Z3R0)

Original Project: [N Performance Dash](https://github.com/L3V3L-Z3R0/N-Performance-Dash)

Custom Edition: [korealake](https://github.com/korealake)

Special thanks to the original developer for creating and sharing this project.

## Disclaimer

This is an unofficial personal project and is not affiliated with Hyundai Motor Company.

Compatibility with other vehicles and firmware versions is not guaranteed. Additional in-vehicle testing is required to verify stability and N ASS integration.

Please install and configure the application only while safely parked.

---

**N Performance Dash – IGPE LPI Custom Edition**

**Version 1.9.2**
