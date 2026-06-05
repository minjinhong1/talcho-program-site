# 탈초보 프로그램 사이트

AI 활용 온라인 강의 프로그램 '탈초보 프로그램'의 서비스 소개 랜딩 페이지.

## 로컬 확인 방법

`index.html` 파일을 브라우저로 직접 열거나, VS Code의 Live Server 익스텐션을 사용하세요.

## 수정·업데이트 흐름

1. Claude Code에 "여기를 수정해 줘"라고 요청
2. 수정 완료 후 GitHub에 저장:
   ```
   git add index.html styles.css  (수정한 파일만 지정)
   git commit -m "수정 내용 요약"
   git push
   ```
3. Netlify가 자동 감지 → 공개 사이트 자동 업데이트

## 공개 URL

(Netlify 배포 후 여기에 추가)

## 교체해야 할 플레이스홀더

| 위치 | 항목 |
|------|------|
| index.html | 각 강의 가격 `[가격]` |
| index.html | 수강생 후기 3개 `[후기 내용]`, `[이름]`, `[직업/업종]` |
| index.html | 강사 이름, 직함, 소개글, 태그 |
| index.html | 히어로 통계 수치 (수강생 수, 만족도) |
| index.html | FAQ 환불 정책 |
| business-info.html | 상호명, 대표자, 사업자등록번호, 통신판매업 신고번호, 주소 |
| privacy.html | 최종 업데이트 날짜, 담당자 이름, 위탁 현황 |
