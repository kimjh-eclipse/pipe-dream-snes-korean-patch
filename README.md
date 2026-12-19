# 파이프 드림 슈퍼 패미컴판 한글패치

슈퍼 패미컴(SNES)용 **Pipe Dream 일본판**의 한글패치입니다. 시작 안내, 모드 및 코스 선택, 암호 입력, 퍼즐 화면, 일시 정지, 물 흐름 안내, 성공·보너스·재도전·게임 종료 화면을 한글화했습니다.

## 적용 방법

1. [릴리스](https://github.com/kimjh-eclipse/pipe-dream-snes-korean-patch/releases/latest)에서 패치 ZIP을 내려받아 압축을 풉니다.
2. CRC32가 `AF2A3DFE`인 524,288바이트 일본판 `.sfc` 파일을 준비합니다. 복사기 헤더가 없는 파일을 사용하세요.
3. BPS 패처에서 `Pipe Dream (Japan) SNES Korean.bps`를 적용하고 새 파일로 저장합니다. 한글판은 1,048,576바이트이며 CRC32는 `C41C3A79`입니다.

패치 ZIP에는 BPS 패치, 한국어 안내문과 갈무리7 글꼴의 SIL Open Font License 1.1 안내가 들어 있습니다.

Snes9x와 Mesen에서 실행 및 조작을 확인했습니다. 첫 스테이지 성공·보너스 화면과 2단계 진입을 검증했습니다. 타이틀 로고와 제작사 표기, 일부 말풍선과 배경 그래픽은 원판 표기를 사용합니다.

[이클립스의 개발 일지 배포 글](https://blog.naver.com/free21k/224523048052)
