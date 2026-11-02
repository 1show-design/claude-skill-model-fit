# model-fit — Claude 모델 적합성·사용량 관리 스킬

작업마다 "해낼 수 있는 가장 낮은 모델"을 고르고, 사용량을 Claude가 수시로 확인해 한 줄로 보고하게 하는 스킬입니다.
한국어로 썼고, 코딩이 아닌 일반 업무(문서·보고·기획)에도 맞춥니다.

## 설치

**Claude Code (터미널·데스크톱 앱)** — 모든 프로젝트에서 `/model-fit`으로 부릅니다.

```bash
git clone https://github.com/1show-design/claude-skill-model-fit ~/.claude/skills/model-fit-repo
ln -s ~/.claude/skills/model-fit-repo/model-fit ~/.claude/skills/model-fit
```

한 프로젝트에만 쓰려면 그 프로젝트의 `.claude/skills/model-fit/`에 `SKILL.md`를 복사합니다.

**claude.ai 채팅·Cowork** — 「Code → Download ZIP」으로 받아 `model-fit` 폴더를 압축한 뒤 설정 > 기능(Capabilities) > 스킬에 올립니다.

## 갱신

```bash
git -C ~/.claude/skills/model-fit-repo pull
```

## 고쳐 쓰는 곳

- 2장·3장의 업무 예시(회의록·보고서·법규)는 자기 업종으로 바꿉니다.
- 모델 이름은 Claude 5 세대 기준입니다. 플랜에 없는 모델은 "쓸 수 있는 가장 낮은 모델"로 읽습니다.
- 5장의 주간 초기화 시각은 자기 계정의 값으로 바꿉니다.

## 라이선스

MIT
