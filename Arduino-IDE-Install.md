1. STM32 보드에 아직 부트 로더가없고 USB를 통해 프로그램 할 수 있기를 원하면 STM32duino 부트 로더를 플래시 메모리에 업로드해야 한다. [부트 로더 굽기](https://wiki.stm32duino.com/index.php?title=Burning_the_bootloader) 참조.  [[bootloader_file]](https://github.com/rogerclarkmelbourne/STM32duino-bootloader)
2. Arduino IDE를 실행하고 도구 -> 보드 -> 보드 관리자 메뉴를 엽니다. 사용 가능한 보드 목록에서 "Arduino SAM 보드"패키지 (Arduino Due 포함)를 설치하십시오. ARM Cortex-M3 용 컴파일러 지원이 설치된다.
3. Arduino STM32 파일이 포함 된 [zip 파일](https://github.com/rogerclarkmelbourne/Arduino_STM32/archive/master.zip)을 다운로드
4. zip 파일의 압축을 풀고 Arduino_STM32 폴더를 [Arduino 스케치 폴더] / [hardware] / [Arduino_STM32]에 놓습니다. '하드웨어'폴더가 아직 없으면 만듭니다. 예제 경로는 다음과 같습니다. C : \ Users \ <사용자> \ Documents \ Arduino \ hardware \ Arduino_STM32
5. [Windows에서 설치](https://wiki.stm32duino.com/index.php?title=Installation_on_Windows)

* STM32F1xx/GD32F1xx boards by stm32duino must not installed