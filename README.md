# 장학 길잡이

한양대 서울캠퍼스 장학금 공개 안내를 바탕으로 답하는 비공식 챗봇입니다.

- `index.html`: 화면
- `api/chat.js`: 자료와 질문을 Gemini에 보내는 서버 코드
- `data/knowledge.js`: 챗봇이 근거로 쓰는 자료 (2026-12-27 확인, 교외장학 포함)

## 배포

1. 이 폴더의 파일을 GitHub 저장소에 올립니다.
2. Vercel에서 저장소를 가져옵니다. Framework Preset은 `Other`로 둡니다.
3. 환경변수 `GEMINI_API_KEY`에 Gemini API 키를 넣고 배포합니다.

키는 코드나 GitHub에 올리지 않습니다. 환경변수를 나중에 넣거나 바꿨다면 다시 배포해야 적용됩니다.

## 자료 고치기

`data/knowledge.js`의 내용과 `CHECKED_AT`, `index.html`의 `DEADLINES`와 확인 날짜를 고칩니다.
