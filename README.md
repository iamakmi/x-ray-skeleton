# X-ray Skeleton

카메라 앞에 서면 파란 X-ray 해골이 내 움직임을 실시간으로 따라 하는 웹 체험.

Stand in front of your camera and a blue X-ray skeleton mirrors your movements in real time.

Play: https://iamakmi.github.io/x-ray-skeleton/

## 사용법

1. 위 링크를 폰이나 노트북 브라우저로 연다.
2. 카메라 사용을 허용한다.
3. 전신이 보이게 서서 팔을 움직여 본다.

## 기능

- MediaPipe 포즈 추적으로 실시간 해골 렌더링 (한 사람)
- 해골만 / 카메라+해골 / X-ray 필터 모드
- 해골 색상 4종, 거울 모드, 사진 저장, 전체화면
- 카메라가 없을 때 춤추는 데모 해골
- 해부학적 해골: 갈비뼈 12쌍, 마디별 척추, 쇄골, 골반, 쌍뼈, 손가락·발가락

## 개인정보

카메라 영상은 기기 안에서만 처리되며 전송·저장되지 않는다.

## 기술

- 순수 HTML/CSS/JavaScript 단일 파일 (`index.html`)
- MediaPipe Pose (CDN) — 인터넷 연결 필요
