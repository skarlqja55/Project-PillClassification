# 💊 Pill Classification & Counting System

딥러닝 기반 실시간 객체 탐지(YOLO)를 활용하여 알약의 종류를 분류하고 개수를 카운팅하는 프로젝트입니다.

## 📌 프로젝트 소개

- 3종의 알약을 실시간으로 탐지
- 알약 종류 분류
- 알약 개수 카운팅
- 사용자 입력을 통한 복용 가능 일수 계산

## 🛠 기술 스택

- Python
- OpenCV
- YOLOv8
- YOLOv11
- PyTorch
- Ultralytics

## 프로젝트 구성

```
camera.py          # 카메라 입력
pill.py            # 메인 실행
ui.py              # 사용자 인터페이스
yolo.py            # 객체 탐지
pill.ipynb         # 학습 및 실험
pill_retrain.pt    # 학습된 모델
```

## 팀원

- 남기범
  - 라벨링
  - 모델 학습
  - UI 설계
  - 통합 테스트 및 디버깅
  - PPT 제작

- 나재우
  - 라벨링
  - 이미지 전처리
  - 모델 학습
  - 시스템 설계
  - 영상 처리 및 판단 로직 구현
  - PPT 제작

## 발표 자료

프로젝트 발표 자료(PDF)를 함께 제공합니다.