# the-crooks-list

종교 계열의 언론사와 신뢰할 수 없는 출처를 사람이 읽기 쉽고 AI가 처리하기 쉬운 마크다운 표로 관리하는 레지스트리입니다.

## 레지스트리 규칙

- 항목은 반드시 마크다운 표의 한 행으로 등록합니다.
- `identifier` 는 각 표 안에서 `1`, `2`, `3`처럼 순차 번호로 부여합니다.
- `website` 는 대표 웹사이트 또는 도메인을 적습니다.
- `email` 은 공개된 대표 이메일이 있으면 적고, 없으면 `-` 로 둡니다.
- `sns` 는 대표 SNS 계정 또는 채널 주소가 있으면 적고, 없으면 `-` 로 둡니다.
- `registered_at` 는 ISO 8601 UTC 형식(`YYYY-MM-DDTHH:MM:SSZ`)으로 기록합니다.
- `reason` 은 등록 사유를 한 줄로 요약합니다.
- `evidence` 는 공개적으로 확인 가능한 근거 또는 설명을 적습니다.
- `status` 는 `active`, `reviewing`, `removed` 중 하나를 사용합니다.

## 종교 계열 언론사 목록

| identifier | name | website | email | sns | registered_at | reason | evidence | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 현재 등록된 항목 없음 | - | - | - | - | 초기 레지스트리 상태 | 등록 대기 | reviewing |

## 신뢰할 수 없는 출처 목록

| identifier | name | website | email | sns | registered_at | reason | evidence | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 현재 등록된 항목 없음 | - | - | - | - | 초기 레지스트리 상태 | 등록 대기 | reviewing |

## 새 항목 추가 템플릿

아래 형식을 그대로 복사해 새 행을 추가하면 사람과 AI가 같은 구조로 항목을 해석할 수 있습니다.

```md
| identifier | name | website | email | sns | registered_at | reason | evidence | status |
| 1 | 출처 이름 | https://example.com | contact@example.com | https://sns.example.com/source | 2026-07-01T00:00:00Z | 등록 사유 요약 | 공개 근거 또는 설명 | active |
```
