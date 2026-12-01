Dillon Office — 피클 비서실 대시보드

대표님 전용 개인 비서실 웹 페이지. 오피스·회의실·작업실·현황·메모 5개 탭.
빌드 도구 없이 index.html 하나로 동작하며, GitHub Pages로 배포됩니다.
index.html은 잠금 화면 하나와 암호화된 본문(Web Crypto: PBKDF2-SHA256 + AES-256-GCM)으로
이루어져 있어서, 페이지 소스만 봐서는 대시보드 내용이 보이지 않습니다. 한 번 열면 그 기기에서는
비밀번호를 다시 묻지 않고, 상단의 🔒 잠금 버튼으로 수동으로 다시 잠글 수 있습니다.

- assets/office.jpg : 아이소메트릭 오피스 일러스트
- 메모 탭: 브라우저 localStorage에만 저장 (서버 없음)
- 공개 페이지이므로 개인 식별 정보(연락처·계정·주문번호·주소·건강 수치)는 담지 않습니다.

배포: https://kki13th-acc.github.io/Dillon-office/
