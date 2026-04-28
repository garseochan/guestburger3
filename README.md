# 좌뇌 나이 테스트 - GitHub 보고용 패키지

## 구성
- `index.html`: guest 버전 HTML
- `assets/share/leftbrain-14.png` ~ `leftbrain-77.png`: 카카오 공유용 결과 카드 이미지 10종

## GitHub Pages 배포
1. 이 폴더 전체를 GitHub repo에 업로드
2. Settings > Pages > Deploy from branch
3. Branch: main / root 선택
4. 배포 URL 확인 후 HTML 내 공유 URL/도메인만 실제 도메인으로 교체

## 카카오 공유 주의사항
- 카카오 `imageUrl`은 반드시 공개 HTTPS URL이어야 합니다.
- GitHub Pages 배포 후에는 `https://계정명.github.io/레포명/assets/share/leftbrain-28.png` 형태로 접근 가능해야 합니다.
- 카카오 개발자 콘솔에서 JavaScript 키와 도메인 등록이 필요합니다.
