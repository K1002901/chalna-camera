# 찰나 필터 카메라

설치 없이 브라우저에서 쓰는 셀카 필터 카메라입니다.

- 필터 11종과 강도 조절, 피부결·피부톤 보정, 밝기·대비·채도·온도·비네팅·입자
- 스티커 8종. 귀·왕관·선글라스·볼터치는 얼굴을 따라갑니다
- 비율 변경, 3초 타이머, 전면/후면 전환, 원본 비교, JPG 저장

사진은 기기 안에서만 처리되고 서버로 전송되지 않습니다. 글꼴과 얼굴 인식 라이브러리([MediaPipe Face Mesh](https://www.npmjs.com/package/@mediapipe/face_mesh))는 외부 CDN에서 내려받습니다.

## 실행

카메라는 `https` 또는 `localhost`에서만 켜집니다.

    python3 -m http.server 8000

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / root
