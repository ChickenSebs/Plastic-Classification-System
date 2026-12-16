# 장치 연결과 실행

Raspberry Pi OS에서 Picamera2를 준비하고 시스템 패키지를 공유하는 Python 가상환경을 사용합니다.

```bash
sudo apt install python3-picamera2 python3-venv
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python pi.py
```

`pi.py`와 같은 폴더에 `best.pt`를 배치합니다. 다른 경로는 `PLASTIC_SORTER_MODEL` 환경변수로 지정할 수 있습니다. 기본 시리얼 연결은 `/dev/ttyACM0`, 연결 실패 시 `/dev/ttyUSB0` 순서로 시도합니다. 화면에서 `q`를 누르면 종료합니다.

Arduino IDE에서는 `arduino/arduino.ino`를 열고 사용하는 보드와 포트를 선택해 업로드합니다. 모델 파일은 공개 소스에 포함하지 않으며, 클래스명과 가중치를 별도로 준비해야 합니다. 

## 시리얼과 서보 연결

| 재질 | 명령 | 펌웨어 분류 위치 |
| --- | --- | --- |
| PE | `E` | 1 |
| PET | `T` | 2 |
| PP | `P` | 3 |
| PS | `S` | 4 |

통신 속도는 **9600 baud**이며 한 바이트 명령을 사용합니다. Unknown에는 명령을 보내지 않습니다. Python은 결과를 3초 동안 표시하고 다음 측정을 준비합니다. Arduino는 명령에 맞춰 서보를 움직인 뒤 초기 각도로 돌아갑니다.

서보 연결 핀은 `9`, `6`, `5`, `3`이며 초기 각도는 각각 `93°`, `90°`, `86°`, `102°`입니다. 실제 장치의 조립 방향과 각도에 맞는지 확인해야 합니다.
