# skill-finder

Claude Code 플러그인/스킬 트렌드 스카우터.

GitHub에서 인기 급상승 중인 Claude Code 플러그인을 찾아 사용자의 기술 스택에 맞는 **Top 5**를 추천하고, 확인 후 바로 설치까지 도와줍니다.

## Features

- **GitHub 트렌드 검색** — 최신 인기 Claude Code 플러그인 자동 탐색
- **중복 제외** — 이미 설치된 플러그인 + 등록된 마켓플레이스 자동 배제
- **기술 스택 매칭** — 현재 프로젝트의 언어/프레임워크에 맞는 추천
- **장단점 분석** — 각 플러그인의 장점, 주의점, 구체적 사용법 제공
- **원클릭 설치** — 번호 선택하면 바로 설치

## Install

```bash
claude plugins marketplace add joyuno/skill-finder
claude plugins install skill-finder@skill-finder
```

## Usage

Claude Code에서 아래처럼 말하면 자동으로 트리거됩니다:

- "오늘 뭐 좋은 스킬 있어?"
- "추천 플러그인 알려줘"
- "요즘 핫한 Claude Code 플러그인"
- "새로 나온 쓸만한 플러그인 없나"
- "trending plugins"

## How it works

1. **컨텍스트 수집** (병렬 실행)
   - 설치된 플러그인 + 등록 마켓플레이스 → 제외 목록 생성
   - 현재 프로젝트 기술 스택 감지
   - GitHub 트렌드 + 마켓플레이스 레지스트리 검색

2. **평가 & 랭킹**
   - 인기도/성장세 (40%) + 기술 스택 적합성 (35%) + 신규성 (25%)

3. **Top 5 추천**
   - 장점 / 단점·주의점 / 사용법 포함

4. **선택 설치**
   - 번호 선택 → 자동 설치 → `/reload-plugins`

## License

MIT
