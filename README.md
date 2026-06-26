# 🫧 BUBBLE GAME

웹캠 + 손/얼굴 인식으로 즐기는 비눗방울 미디어 아트. three.js와 MediaPipe로 만든 단일 HTML 페이지입니다.

## 놀이 방법

- 화면에 거울처럼 내 모습이 뜹니다.
- 손가락을 핀치해서 비눗방울 **틀**을 만듭니다.
  - 손가락 2개 → 동그라미
  - 손가락 3개 → 삼각형
  - 손가락 4개 → 사각형
  - 손가락 5개 → 별
- 입으로 **"후~"** 불면 방울이 점점 커집니다. (많이 불수록 커짐)
- 손을 펴면 방울이 떨어져 **둥둥 떠다닙니다.**
- 너무 크게 불면 그 자리에서 **팡** 터집니다.
- 떠다니는 방울을 **검지로 빠르게 그으면(슬라이스)** 터집니다.

비눗방울은 투명하면서 무지개빛으로 일렁이고, 모양마다 다른 빛을 띱니다.

## 실행 방법

카메라 사용을 위해 로컬 서버에서 실행해야 합니다 (그냥 파일 더블클릭 ✕).

```bash
python3 -m http.server 8000
```

브라우저에서 <http://localhost:8000> 접속 → "카메라 켜고 시작하기" 클릭.

## 기술

- [three.js](https://threejs.org/) — 렌더링, `MeshPhysicalMaterial`의 transmission·iridescence, 커스텀 꿀렁 셰이더
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) — 손(HandLandmarker)·얼굴(FaceLandmarker) 인식
