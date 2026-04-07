from gpiozero import DigitalInputDevice  # 디지털 입력 장치를 사용하기 위한 클래스 (센서 입력)
from gpiozero import OutputDevice        # 출력 장치를 제어하기 위한 클래스 (부저 제어)
import time                              # 시간 지연을 위한 라이브러리

bz  = OutputDevice(18)                   # GPIO 18번 핀을 부저 출력으로 설정
gas = DigitalInputDevice(17)             # GPIO 17번 핀을 MQ-2 가스 센서 입력으로 설정

try:
    while True:                          # 무한 반복으로 계속 센서 상태 확인
        if gas.value == 0:               # 센서 값이 0(LOW)이면 가스 감지 상태
            print("가스감지됨")          # 터미널에 가스 감지 메시지 출력
            bz.on()                      # 부저를 켜서 경고음 발생
        else:                            # 센서 값이 1(HIGH)이면 정상 상태
            print("정상")                # 터미널에 정상 상태 메시지 출력
            bz.off()                     # 부저를 꺼서 소리 중지

        time.sleep(0.2)                  # 0.2초마다 센서 상태를 반복 확인

except KeyboardInterrupt:                # Ctrl + C로 프로그램 종료 시
    pass                                 # 오류 없이 종료하도록 처리

bz.off()                                 # 프로그램 종료 시 부저를 반드시 꺼줌
