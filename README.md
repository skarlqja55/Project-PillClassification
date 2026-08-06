# 💊 Pill Classification & Counting System

딥러닝 기반 실시간 객체 탐지(YOLO)를 활용하여 알약의 종류를 분류하고 개수를 카운팅하는 프로젝트입니다.

---

## 📌 프로젝트 소개

본 프로젝트는 웹캠을 통해 알약을 실시간으로 인식하고,

- 알약 종류 분류
- 알약 개수 카운팅
- 복용 가능 일수 계산

기능을 제공합니다.

---

## 🛠 사용 기술

- Python
- OpenCV
- YOLOv8
- YOLOv11
- PyTorch
- Ultralytics

---

## 📂 프로젝트 파일

```
pill.py          # 메인 실행
camera.py        # 카메라 입력
ui.py            # 사용자 인터페이스
yolo.py          # 객체 탐지
pill.ipynb       # 학습 노트북
pill_retrain.pt  # 학습 모델
```


## 실행 화면

![실행화면](main_screen.png)
---

## 👨‍💻 Team

- 남기범
  - 라벨링
  - 모델 학습
  - UI 설계
  - 통합 테스트 및 디버깅

- 나재우
  - 라벨링
  - 이미지 전처리
  - 시스템 설계
  - 영상 처리

---

서울기술교육센터 AI 시스템반도체 SW 개발 과정 프로젝트
