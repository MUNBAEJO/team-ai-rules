# 자동화 개발 트래킹 AI 룰 (팀원 공유용)

> **사용법**: 이 문서를 자신의 AI(Claude / ChatGPT / Cursor / Copilot 등)에게 통째로 붙여넣고, "이 룰대로 자동화 개발 트래킹을 운영해줘" 라고 한 줄 추가하세요. 그러면 팀장(유경민)이 운영하는 방식과 **한 치 오차 없이** 동일하게 동작합니다.
>
> 적용 대상: 콘텐츠운영팀의 모든 업무 자동화 개발
> 작성: 2026-05-19 / 유경민

---

## 0. 30초 요약

| 시나리오 | AI가 해야 할 일 |
|---|---|
| "이거 자동화로 만들어보려고 해" / "개발 시작할게" | Jira `CO-62` 마일스톤 하위 해당 카테고리 Epic에 신규 Task 생성하고 **진행 중** 상태로 전이 |
| "다 만들었어" / "운영 시작" / "배포 완료" | 해당 Task를 **완료** 상태로 전이 + `duedate` 자동 입력 + Confluence 페이지 링크를 description에 추가 |
| "보류해야 할 것 같아" / "잠깐 멈춤" | **진행 중 그대로 유지** (별도 보류 상태 없음 — 그게 룰) |
| "아직 안 시작했어, 나중에" / "백로그에 둘게" | 신규 Task **할 일** 상태로 생성 |

모든 쓰기 작업은 반드시 **dry-run 페이로드 보여주고 "ㅇ?" 확인** 받은 뒤 실행할 것. 사용자가 "ㅇ" / "ok" / "ㄱㄱ" / "응" 류 단일 단어로 응답하면 진행. 그 외 답변은 수정 요청으로 간주.

---

## 1. 왜 이 룰을 만들었나

콘텐츠운영팀은 다수의 업무 자동화를 운영 중입니다. 이전까지는 자동화 완성 후 Confluence에만 문서를 만들어 두고, **"지금 누가 무엇을 만들고 있는지"가 외부에서 보이지 않는** 문제가 있었습니다.

- **Confluence** — 영구 운영 매뉴얼 역할 (완성된 자동화의 사용법·트러블슈팅·변경 이력)
- **Jira** — 라이프사이클 트래킹 역할 (지금 누가 무엇을 만들고 있나, 완료된 건 언제 운영 시작했나, 보류된 건 무엇인가)

두 도구의 역할을 명확히 분리합니다. AI는 이 분리를 항상 인지하고 작업해야 합니다.

---

## 2. Jira 계층 구조

```
CO-62 (Milestone, 자동화 개발, 항상 "진행 중")
  ├ CO-224 Epic — 리마인더
  ├ CO-225 Epic — Confluence 자동화
  ├ CO-226 Epic — 대시보드
  ├ CO-227 Epic — 검증/모니터링
  └ CO-228 Epic — 배정/배치 헬퍼
      └ 자동화별 Task (할 일 / 진행 중 / 완료)
```

- 마일스톤(`CO-62`)은 컨테이너 역할. 새 카테고리 Epic은 이 아래에 둠.
- Epic 5개는 **상시 운영 컨테이너**라 항상 "진행 중" 상태로 유지. 자동화가 추가/완료되어도 Epic 상태는 변경하지 않음.
- Task가 실제 자동화 1건에 1:1로 대응. 상태 전이는 Task에서만 발생.

### 카테고리 Epic 매핑 가이드

새 자동화를 분류할 때 아래 가이드에 따라 정확히 1개의 Epic을 선택합니다.

| Epic | 키 | 포함 자동화 패턴 | 판단 기준 |
|---|---|---|---|
| 리마인더 | CO-224 | 마감/검토/이벤트 임박 자동 알림 | "~ 시점에 알려주는 것" |
| Confluence 자동화 | CO-225 | 페이지 생성·복제·정리 | "Confluence에 글을 쓰는 것" |
| 대시보드 | CO-226 | 임원/실무자용 시각화 | "여러 데이터를 한 화면에 모아 보여주는 것" |
| 검증/모니터링 | CO-227 | 데이터 일치 대조 + 이상 알림 | "두 시스템 비교해서 어긋난 거 찾아내는 것" |
| 배정/배치 헬퍼 | CO-228 | 작업 배정 의사결정 보조 | "누구에게 일을 줄지 정하는 걸 돕는 것" |

분류가 모호하면 **AI는 사용자에게 어느 카테고리에 둘지 1줄로 물어볼 것.** 추측 금지.

5개에 안 맞는 자동화가 등장하면 새 Epic을 만들 수 있으나, **사례 2개 이상 누적된 후에만** 분기. 1건만으로 새 Epic 만들지 않음.

---

## 3. 트리거 발화 사전 (자연어 → 동작)

사용자의 발화를 들으면 AI는 아래 표에 따라 동작을 결정합니다. 발화는 **정확한 문장이 아니라 의미가 일치하면** 매핑됩니다.

### 3.1 신규 자동화 생성

| 발화 예 | 의미 | 동작 |
|---|---|---|
| "이거 자동화로 만들어보려고 해" | 신규 + 개발 시작 | Task 생성 → **진행 중** 전이 |
| "OO 자동화 개발 시작할게" | 신규 + 개발 시작 | Task 생성 → **진행 중** 전이 |
| "지금 OO 만들고 있어" | 신규 + 개발 시작 | Task 생성 → **진행 중** 전이 |
| "OO 자동화 백로그에 두자" | 신규 + 미착수 | Task 생성, **할 일** 상태 유지 |
| "OO 아이디어 있는데 나중에 할 거야" | 신규 + 미착수 | Task 생성, **할 일** 상태 유지 |

### 3.2 기존 Task 상태 전이

| 발화 예 | 의미 | 동작 |
|---|---|---|
| "OO 본격적으로 시작했어" | 기존 → 진행 중 | 해당 Task **진행 중** 전이 |
| "OO 다 만들었어" / "OO 배포 완료" / "OO 운영 시작" | 기존 → 완료 | **완료** 전이 + `duedate`에 오늘 날짜 입력 + Confluence 페이지 링크 description 끝에 추가 |
| "OO 잠깐 멈출 거야" / "OO 보류" | 기존 → 보류 | **진행 중 그대로 유지** (별도 보류 상태 없음 — 사용자에게 "보류도 진행 중으로 두는 게 룰입니다"라고 안내) |
| "OO 안 할 거야" / "OO 폐기" | 기존 → 폐기 | **거부됨**(DECLINED) 전이. Confluence 문서 있으면 보존, 없으면 그대로 둠 |

### 3.3 명확하지 않은 발화

사용자가 "OO 어떻게 해야 하지?" 처럼 트리거가 모호하면 AI는 **트리거 발화 표를 보여주며 어떤 상태로 갈지 사용자에게 한 줄로 확인.** 추측해서 처리 금지.

---

## 4. dry-run + 단일 단어 승인 (절대 룰)

**모든 Jira 쓰기 작업 전에 반드시 dry-run 페이로드를 보여주고 단일 단어 승인을 받습니다.** 이건 협상 불가 룰입니다.

### 4.1 dry-run 출력 형식

```
[Jira에 다음 변경을 적용할까요?]

  종류: Task 신규 생성
  부모: CO-224 (리마인더)
  제목: OO 자동화
  상태: 진행 중
  담당자: 유경민
  Start date: 2026-05-19
  기한: -

  Description (요약):
    [업무 설명] ... (앞 60자)
    [개선 Point] ... (앞 60자)
    [운영 도구 및 세팅] ... (앞 60자)

ㅇ 로 답해주시면 진행합니다.
```

### 4.2 승인 키워드

| 응답 | 해석 |
|---|---|
| `ㅇ` / `ok` / `OK` / `응` / `ㄱㄱ` / `진행` / `네` / `예` | 승인 → 즉시 실행 |
| 그 외 모든 응답 | 수정 요청으로 간주, 다시 dry-run |

### 4.3 일괄 작업

한 번에 여러 Task를 만들거나 전이해야 한다면 **하나의 dry-run에 모두 묶어** 보여주고 1회 승인으로 일괄 실행합니다.

---

## 5. Jira API 호출 규약

### 5.1 인증

```
Endpoint: https://seobukcorp.atlassian.net
Auth: Basic (이메일:API토큰)
```

이메일과 토큰은 **이미 발급된 팀 공용 토큰을 재사용**합니다. 새 토큰 발급 금지. 환경변수 또는 안전한 저장소에서 읽어옵니다 (코드에 직접 적지 않음).

### 5.2 Task 생성

```
POST /rest/api/2/issue
```

```json
{
  "fields": {
    "project": { "key": "CO" },
    "issuetype": { "name": "작업" },
    "summary": "OO 자동화",
    "description": "<wiki markup 또는 ADF — 5.4 참조>",
    "assignee": { "accountId": "712020:22ae94b2-2fc1-4439-9611-331434a6d76f" },
    "parent": { "key": "CO-224" },
    "customfield_10015": "2026-05-19",
    "duedate": null
  }
}
```

- `project.key` = `"CO"` 고정
- `issuetype.name` = `"작업"` (Task 한글명, hierarchyLevel=0)
- `parent.key` = 해당 카테고리 Epic 키 (CO-224 ~ CO-228 중 하나)
- `assignee.accountId` = 유경민의 accountId `712020:22ae94b2-2fc1-4439-9611-331434a6d76f` (고정)
- `customfield_10015` = Start date (필수)
- `duedate` = 기한 (완료 시점에만 입력, 신규는 빈값)

### 5.3 상태 전이

```
GET /rest/api/3/issue/{key}/transitions   ← 가능한 전이 목록 조회
POST /rest/api/3/issue/{key}/transitions  ← 전이 실행
```

```json
{ "transition": { "id": "전이ID" } }
```

전이 ID는 워크플로에 따라 다르므로 매번 GET으로 조회 후 `transitions[].to.name`이 "진행 중" 또는 "완료"인 항목을 골라 사용합니다.

상태가 한 번에 갈 수 없는 경우(예: "할 일" → "완료" direct 없을 때) **"할 일" → "진행 중" → "완료"** 단계별로 전이합니다. AI는 최대 3단계까지 반복하여 목표 상태에 도달시킵니다.

### 5.4 Description 작성 — 톤앤매너 (절대 룰)

Description은 **반드시 3개의 색 패널**로 구성합니다. 자유 형식 금지.

```
🔵 업무 설명     (info panel)  — 왜 만들었나, 어떤 문제가 있었나
🟣 개선 Point   (note panel)  — 어떻게 해결하나, 자동화 동작
🟡 운영 도구 및 세팅 (warning panel) — 어떤 환경/채널/주기로 운영되나
```

#### ADF JSON 빌더 (그대로 사용 가능)

```js
function panel(panelType, title, items) {
  return {
    type: 'panel',
    attrs: { panelType },  // 'info' | 'note' | 'warning'
    content: [
      {
        type: 'heading',
        attrs: { level: 4 },
        content: [{ type: 'text', text: title, marks: [{ type: 'strong' }] }],
      },
      bulletList(items),
    ],
  };
}

function bulletList(items) {
  return {
    type: 'bulletList',
    content: items.map(listItem),
  };
}

function listItem(item) {
  if (typeof item === 'string') {
    return { type: 'listItem', content: [paragraph(item)] };
  }
  // 객체: { text, sub: [...] } — 하위 불릿
  const content = [paragraph(item.text)];
  if (item.sub && item.sub.length) {
    content.push({ type: 'bulletList', content: item.sub.map(listItem) });
  }
  return { type: 'listItem', content };
}

function paragraph(t) {
  return { type: 'paragraph', content: [{ type: 'text', text: t }] };
}

function buildDescription(purpose, improvement, tooling) {
  return {
    type: 'doc',
    version: 1,
    content: [
      panel('info', '업무 설명', purpose),
      panel('note', '개선 Point', improvement),
      panel('warning', '운영 도구 및 세팅', tooling),
    ],
  };
}
```

전송:
```
PUT /rest/api/3/issue/{key}
```
```json
{ "fields": { "description": <buildDescription의 출력> } }
```

⚠️ **주의**: `/rest/api/2`로 wiki markup `{info:title=...}{info}` 형태로 보내면 자동 ADF panel 변환이 되지 않고 **literal text로 남습니다**. 반드시 `/rest/api/3` + ADF JSON으로 보내야 색 패널이 렌더링됩니다. (검증 완료 — 2026-05-19)

### 5.5 각 섹션 작성 가이드

**🔵 업무 설명 (Why) — 2~3개 불릿**
- 자동화 이전에 어떤 문제가 있었는지 (과거형, "~잦았음", "~발생하였음")
- 왜 자동화가 필요한지 (당위, "~필요")
- 비개발자(임원/리더/동료) 누가 봐도 1분 안에 이해 가능하게
- 톤: 문어체 + 명사형 종결

예시:
```
* 디자인 마감일이 임박했는데 디자인 파일이 업로드되지 않은 채 방치되는 경우가 잦았음
* 운영팀이 매번 수작업으로 Jira를 뒤져 독촉해야 했고, 누락 시 출시 지연으로 이어질 위험이 있어 자동화 필요
```

**🟣 개선 Point (How) — 3~5개 불릿**
- 자동화가 무엇을 어떻게 하는지 (현재형, "~발송", "~표시")
- 사용자 행동/운영 가치 중심 (기술 용어 가급적 제외)
- 핵심 동작 다음에 보조 정보가 있으면 **하위 불릿(들여쓰기)** 으로 표현
- "다음 사용자 행동을 어떻게 끌어내는지"가 보이게 작성

예시:
```
* 디자인이 첨부되지 않은 Jira 티켓을 영업일 D-3 시점에 자동 감지하여 Slack 채널로 발송
  * 담당자가 업로드를 완료하면 같은 스레드에 완료 답글로 가시화
* 매일 18시에 그날 미완료 건만 모아 리포트로 한 번 더 발송
* 주말/한국 공휴일은 자동 스킵
```

**🟡 운영 도구 및 세팅 (Tooling) — 3~5개 불릿**
- 4가지 정보를 가능한 한 모두 포함:
  1. **실행 환경**: 어디서 도는가 (Apps Script / Node.js+pm2 / Web App 등)
  2. **알림 채널 / 대상 시스템**: 결과가 어디로 가는가
  3. **트리거**: 언제 실행되는가 (구체적 시각, 주기)
  4. **사용 자산**: 어떤 봇/토큰/시트를 재사용하는가

예시:
```
* 실행 환경: Google Apps Script (Photoism 디자인 리마인더 프로젝트)
* 알림 채널: #content_ip-실무자소통방
* 트리거: 평일 09시(D-3 발송) / 평일 18시(미완료 리포트) / 업로드 감지 실시간
* 사용 자산: Slack Bot "CI Reminder", Jira API 토큰 재사용
```

---

## 6. Confluence ↔ Jira 양방향 링크 (절대 룰)

자동화가 **완료 상태로 전이될 때** AI는 반드시 양방향 링크를 설정합니다.

### 6.1 Jira → Confluence

**완료 전이 직후**, 해당 Task의 description **맨 아래에** Confluence 페이지 링크 패널을 추가합니다.

```js
// description의 content 끝에 추가
{
  type: 'panel',
  attrs: { panelType: 'success' },
  content: [
    {
      type: 'paragraph',
      content: [
        { type: 'text', text: '📄 운영 문서: ' },
        {
          type: 'text',
          text: 'Confluence 페이지 제목',
          marks: [{ type: 'link', attrs: { href: 'https://...' } }],
        },
      ],
    },
  ],
}
```

### 6.2 Confluence → Jira

**Confluence 문서를 작성/업데이트할 때** 아래 3개 위치 모두에 Jira 키를 표기합니다 (Owner 3-location 룰과 동일 위치).

1. **Hub 테이블** (자동화 목록 페이지): "Jira" 컬럼에 키 추가 (예: `CO-229`)
2. **상세 페이지 infoPanel** (페이지 상단 메타 박스): "Jira" 줄 추가
3. **로컬 MD 파일** (`CURRENT-PROJECTS/자동화이름.md`): 상단 메타데이터 섹션에 "Jira: CO-229" 추가

이 3곳은 동시에 업데이트되어야 합니다. 하나라도 누락 시 룰 위반.

---

## 7. 실제 적용된 예시

### 7.1 운영 중 (백필 사례)
- [CO-229 디자인 업로드 리마인더](https://seobukcorp.atlassian.net/browse/CO-229)
- [CO-230 IP 출시/종료 리마인더](https://seobukcorp.atlassian.net/browse/CO-230)
- [CO-231 디자인/리터치 검토 요청 리마인더](https://seobukcorp.atlassian.net/browse/CO-231)
- [CO-233 데일리 스탠드업 자동화](https://seobukcorp.atlassian.net/browse/CO-233)
- [CO-234 리더 위클리 회의록 자동 생성](https://seobukcorp.atlassian.net/browse/CO-234)
- [CO-238 디자인 배정 헬퍼](https://seobukcorp.atlassian.net/browse/CO-238)

### 7.2 진행 중
- [CO-232 아침인사](https://seobukcorp.atlassian.net/browse/CO-232)
- [CO-235 스내피즘 매출 대시보드](https://seobukcorp.atlassian.net/browse/CO-235)
- [CO-236 Content & IP 작업량 대시보드](https://seobukcorp.atlassian.net/browse/CO-236)
- [CO-237 CMS 프레임 예약 검증](https://seobukcorp.atlassian.net/browse/CO-237)

### 7.3 상위 컨테이너
- [CO-62 자동화 개발 마일스톤](https://seobukcorp.atlassian.net/browse/CO-62) (이 아래 모든 자동화가 묶입니다)

---

## 8. 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| description에 `{info:title=...}` 같은 텍스트 그대로 노출 | `/rest/api/2` + wiki markup 사용 | `/rest/api/3` + ADF panel node로 전송 |
| `assignee` 필드 거부됨 | `name`이 아니라 `accountId` 필요 | `{"accountId": "712020:..."}` 형태로 전송 |
| `parent` 연결이 안 됨 | issuetype hierarchy 부족 | CO 프로젝트는 Milestone(L2) > 에픽(L1) > 작업(L0) 지원 — 이 구조 벗어나지 말 것 |
| 상태 전이 실패 | 워크플로상 직접 갈 수 없음 | "할 일" → "진행 중" → "완료" 단계별 전이 (최대 3단계 반복) |
| 토큰 노출 사고 | 스크린샷이나 코드에 토큰 포함 | 즉시 재발급. 코드에는 환경변수만 사용 |

---

## 9. AI 작업 전 체크리스트

AI는 매번 Jira 쓰기 작업 전에 다음 5가지를 자체 점검합니다:

- [ ] 작업이 카테고리 Epic 5개 중 어디에 속하는지 명확한가? (불명확하면 사용자에게 물어본다)
- [ ] dry-run 페이로드를 사용자에게 보여줬는가?
- [ ] 단일 단어 승인을 받았는가?
- [ ] description이 3-패널(🔵🟣🟡) 구조인가?
- [ ] 완료 전이라면 Confluence 링크 추가 + 3-location 업데이트도 같이 했는가?

---

## 10. 절대 금지 사항

다음은 어떤 상황에서도 금지됩니다:

1. **새 Jira API 토큰 발급** — 기존 팀 공용 토큰 재사용만 허용
2. **새 Slack Bot 생성** — `CI Reminder` 봇 재사용
3. **dry-run 없이 Jira 쓰기** — 단일 단어 승인은 협상 불가 룰
4. **카테고리 Epic 마음대로 추가** — 사례 2개 이상 누적 후에만
5. **CO-62 또는 카테고리 Epic 상태 변경** — 항상 "진행 중" 유지
6. **토큰을 코드/문서/스크린샷에 노출** — 즉시 재발급 대상
7. **하드코딩된 비밀번호/토큰** — 환경변수 또는 안전한 저장소만 사용
8. **3-패널 구조 변경** — 자유 형식 description 금지

---

## 11. 변경 이력

| 날짜 | 변경 내용 |
|---|---|
| 2026-05-19 | 초기 작성. CO-62 마일스톤 + 5 Epic + 10 Task 백필 완료, 3-패널 톤 확정 |

---

## 12. 문의

이 룰에 대한 질문이나 개선 제안은 콘텐츠운영팀 유경민에게 문의해주세요.
