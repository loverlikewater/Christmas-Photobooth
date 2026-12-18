# Christmas Booth

맥 Photo Booth 스타일의 크리스마스 웹 포토부스. 얼굴·몸 인식(MediaPipe Holistic)으로 9가지 소품 효과를 씌워 찍는다.

- `index.html` — 화면, 효과 그리기, 촬영 전부 (빌드 없음)
- `mp/` — MediaPipe Holistic 모델 파일 (없으면 jsDelivr CDN에서 받음)

## 배포
Vercel에서 이 저장소를 Import → Framework: Other → Deploy. 빌드 설정 없음.
카메라는 https에서만 켜지므로 Vercel 주소에서 확인.

## 로컬 확인
`npx serve .` 후 http://localhost:3000
