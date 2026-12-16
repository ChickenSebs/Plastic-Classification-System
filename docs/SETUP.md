# 실행 준비

Raspberry Pi의 원래 카메라·시리얼 환경을 사용합니다. Python 패키지는 `requirements.txt`에 정리했습니다.
Picamera2는 Raspberry Pi OS의 `python3-picamera2` 패키지로 설치하고, 가상환경은 시스템 패키지를 공유해야 합니다.

프로젝트 루트에서 `python pi.py`로 실행합니다. 기본 모델은 `pi.py` 옆의 `best.pt`입니다.
다른 모델 경로는 환경변수 `PLASTIC_SORTER_MODEL`로 지정할 수 있습니다.
가중치는 Git에서 제외되므로 새 환경에서는 별도로 준비해야 합니다.

Arduino IDE에서는 `arduino/arduino.ino`를 엽니다. 스케치 파일명과 폴더명을 맞췄으며 핀·각도·지연 시간은 바꾸지 않았습니다.
