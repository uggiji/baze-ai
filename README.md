# BAZE AI 챗 (웹앱 / iOS PWA)

학교 BAZE API Gateway(`https://factchat-cloud.mindlogic.ai/v1/gateway`)를 브라우저에서 직접 호출하는 단일 파일 정적 웹앱입니다.

## 쓰는 법 (아이폰)
1. Safari로 이 사이트를 엽니다.
2. 하단 공유 버튼 → **홈 화면에 추가** → 홈 화면의 `BAZE AI` 아이콘으로 실행 (주소창 없는 풀스크린).
3. 오른쪽 위 **`🔑 설정`** 에 `baze_...` API 키를 붙여넣습니다.

## 모델 선택
- 드롭다운 맨 위의 **`✨ 자동 선택 (질문 맞춤)`** 을 고르면 질문에 따라 모델을 알아서 고릅니다. 선택값은 수동 모델과 똑같이 `localStorage`(`baze_chat_model_v1`)에 저장됩니다.
  - 최신·검색형(오늘/최근/뉴스/날씨/가격/환율/검색…) → `sonar-pro` → `sonar-reasoning-pro` → `gemini-4-carbon` → `claude-sonnet-5-5`
  - 고난도 추론·코딩·설계·전공(튜터 프리셋, 160자 이상, 코드/에러/비교/진단/계산…) → `claude-opus-5-5` → `gpt-6.1-terra` → `claude-sonnet-5-5`
  - 가벼운 번역·단답(영어·번역 프리셋, 40자 이하) → `claude-haiku-5-5` → `gpt-6-luna` → `gemini-3.8-flash`
  - 기본·요약 → `claude-sonnet-5-5` → `gpt-6.1-sol` → `gemini-4-carbon`
- 후보는 `/models/`로 실제 불러온 목록 안에서만 고릅니다(목록을 못 불러오면 기본 폴백 목록).
- 자동으로 고른 응답에는 말풍선 아래에 `✨ sonar-pro · 검색` 처럼 실제 쓴 모델과 이유가 작게 붙고, 대화 기록에도 남습니다.

## 보안
- API 키는 이 HTML에 들어 있지 않습니다. 키는 사용자의 브라우저 `localStorage`(`baze_chat_api_key_v1`)에만 저장됩니다.
- 서버로 키를 보내는 백엔드는 없습니다. 요청은 브라우저에서 학교 게이트웨이로 직접 갑니다.
- 그래서 이 페이지는 공개되어 있어도 다른 사람이 열면 각자의 키를 넣어야 하고, 이 사람의 키는 보이지 않습니다.
