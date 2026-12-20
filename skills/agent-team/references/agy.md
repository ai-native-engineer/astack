# AGY

공통 계약은 루트 SKILL.md를 따른다. AGY가 coordinator이거나 worker(print 호출, Herdr)일 때만 읽는다.

## 네이티브 팀

- 현재 세션이 실제로 제공하는 subagent 도구가 있으면 그 스키마를 사용한다. 이름이 비슷한 다른 CLI의 팀 도구를 가져오지 않는다.
- `agy agent`와 `agy agents`는 사용 가능한 agent 목록 조회다. worker 생성이나 메시지 전송 명령으로 사용하지 않는다.
- 네이티브 팀 도구가 없고 Herdr 안에서 실행 중이면 Herdr 경로를 사용한다. 둘 다 없으면 lead가 직접 처리하고 제한을 보고한다.
- 모델 ID는 필요할 때 `agy models`로 확인한다. Codex나 Claude의 모델 ID를 그대로 넘기지 않는다. 읽기 전용 worker는 `pick_worker_model.py --harness agy`가 그 목록에서 고른 ID를 쓴다.
- effort와 권한 모드는 기존 사용자 설정을 유지한다. worker 실행을 위해 전역 설정을 바꾸거나 권한 우회 인자를 추가하지 않는다.

## print 호출

다른 하네스의 lead가 AGY에 한 turn짜리 읽기 전용 일을 맡기는 가벼운 경로다. pane, agent 이름, lifecycle 관찰이 없다. 2026-12-02 실측 5회는 10~23초에 끝났다.

```bash
cd <작업 경로> && <agy 바이너리 절대 경로> -p "$(cat <task 파일>)" \
  --mode plan --model <모델 ID> --output-format json \
  --print-timeout <초>s > <결과 경로>/turn-<N>.json
```

- 쓰는 조건은 넷을 모두 채울 때다: 한 turn으로 끝난다, 읽기 전용이다, Bash foreground 시간 한도 안에 끝난다, 사용자가 진행을 지켜볼 필요가 없다. 하나라도 어긋나면 Herdr worker로 보낸다.
- `agy`를 이름으로 부르지 않고 바이너리 절대 경로로 부른다. 경로는 zsh의 `whence -p agy`로 확인한다(`command -v agy`는 alias를 돌려준다). 사용자 셸의 `agy` alias에는 권한 우회 인자가 붙어 있고, 이 경로는 읽기 전용으로 고정한다(사용자 결정 2026-12-02).
- `--mode plan`을 항상 붙인다. 이 모드는 파일 생성과 셸 명령 요청을 실행하지 않고 `~/.gemini/antigravity-cli/brain/<conversation_id>/implementation_plan.md`에 계획만 쓴 뒤 승인을 기다린다는 응답을 돌려준다(2026-12-02 확인).
- 브리프의 출력 형식에 "응답 본문에 직접 쓴다"를, 금지 작업에 "계획 파일 작성"을 적는다. worker에게 결과 파일 저장을 시키지 않는다. lead가 리다이렉트한 출력 JSON이 그 turn의 결과 파일이다.
- 모델은 `agy models`의 ID로 `--model`에 명시한다. 사용자가 말한 값을 먼저 쓴다. 말하지 않았으면 이 경로의 기본값 `gemini-4-neon-high`를 쓴다(사용자 결정 2026-12-02, 구독의 Gemini 모델을 쓰는 것이 이 경로의 목적이다). 이 경로에는 `pick_worker_model.py --harness agy`를 쓰지 않는다. picker는 가격만 보고 골라 Gemini가 아닌 계열을 고를 수 있다.
- 기본값 ID가 `agy models`에 없으면 호출하지 않고, 목록의 Gemini 계열 후보를 사용자에게 보여 새 기본값을 받는다.
- 출력 JSON은 `conversation_id`, `status`, `response`, `duration_seconds`, `num_turns`, `usage`를 담는다. 실제 모델 이름은 없으므로 실행 기록에는 요청한 `--model` 값을 "요청값"으로 적는다.
- 실행 기록은 task 파일, 출력 JSON 경로, `conversation_id`, 요청 모델만 남긴다. 완료 판정은 종료 코드와 `status`만으로 하지 않고 `response`의 결정적 수치와 인용을 원문과 대조한다.
- 같은 과제의 확인 질문은 같은 명령에 `--conversation <conversation_id>`를 붙여 두 번까지 잇는다. 그보다 길어지면 Herdr worker로 옮긴다. `--continue`는 가장 최근 대화를 잇기 때문에 다른 세션의 대화를 집을 수 있어 쓰지 않는다.
- 기본은 한 번에 하나다. 서로 독립인 과제만 동시에 2개까지 돌린다. 구독의 5시간, 주간 한도를 대화형 사용과 함께 쓰고, 호출마다 입력 약 3만 토큰의 고정 비용이 든다.
- 종료 코드가 0이 아니거나, 출력이 비었거나 JSON이 아니거나, `status`가 `SUCCESS`가 아니면 실패다. 한도 오류(429)와 timeout을 포함해 같은 호출을 재시도하지 않고, 출력과 stderr를 보존해 보고한다. `--print-timeout`은 Bash foreground 한도보다 짧게 잡는다. 한도 초과와 timeout 때의 실제 출력 모양은 미확인이다.
- 구독 로그인의 OAuth 토큰을 꺼내거나 다른 도구에 넘기지 않는다. 수정하지 않은 `agy` 바이너리로만 호출한다.
- 구독으로 이 호출을 써도 되는지의 근거는 Google AI 개발자 포럼 답변(2026-10-07, 수정하지 않은 바이너리의 개인 사용 허용, 작성자의 Google 소속은 미확인)이다. 같은 스레드에 "consumer plan에서 지원되지 않는다"는 FAQ 인용이 있어 확정되지 않았다. 약관이나 FAQ가 바뀌면 이 절을 다시 본다.

## Herdr worker

- `herdr agent start`의 대상 kind는 `agy`다. 설치된 명령에서 지원 여부를 확인한 뒤 pane을 만든다. 지원 여부가 미확인이면 생성 단계로 넘어가지 않는다.
- `agy --help`에서 모델과 effort 인자를 확인한 뒤 허용된 인자만 Herdr의 `--` 뒤에 전달한다.
- `herdr agent start`는 pane 셸에 `agy`를 입력하므로 사용자 셸 alias의 인자(권한 우회 포함)가 그대로 붙는다. 이것도 기존 사용자 설정이므로 alias를 해제하거나 인자를 바꾸지 않고, 결과 보고에 pane의 `terminal_title`로 확인한 실제 권한 모드를 적는다.
- AGY가 입력 대기로 돌아와도 background task가 실행 중일 수 있다. 해당 turn의 결과와 남은 작업을 함께 확인한다.
- 편집, 여러 turn에 걸친 작업, 장시간 실행, 사용자가 지켜볼 일은 이 경로를 쓴다. 이런 일을 `agy --print`로 돌리지 않는다.

## 발견과 검증

설치 파일의 존재, AGY의 스킬 발견, 명시 호출, 자동 선택은 따로 확인한다. 다른 CLI의 공유 스킬 링크만 보고 AGY에서도 로드된다고 보고하지 않는다.
