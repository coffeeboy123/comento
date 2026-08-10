# 1주차 OpenCV 색상 필터링 실습

## 프로젝트 소개
OpenCV를 활용하여 이미지에서 특정 색상(빨간색)을 추출하는 실습입니다.  
BGR 이미지를 HSV 색 공간으로 변환한 뒤, 색상 범위를 설정하여 원하는 색상 영역만 필터링합니다.

---

## 사용 기술
- Python
- OpenCV
- NumPy

---

## 파일 구성
comento/
├── image_processing.py
├── sample.jpg
└── README.md

## 실행 방법

1.가상환경 생성 및 활성화
```bash
python -m venv .venv
source .venv/Scripts/activate  # Windows (Git Bash 기준)

2. 라이브러리 설치
pip install opencv-python numpy

3. 코드 실행
python image_processing.py


## 실행 결과
![Result](image.png)
