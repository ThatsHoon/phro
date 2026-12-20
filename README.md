# phro

thatshoon의 Claude Code 플러그인 마켓플레이스입니다. 각 플러그인은 자기 저장소에 있고, 이 저장소는 목록만 관리합니다.

## 설치

```bash
claude plugin marketplace add ThatsHoon/phro
claude plugin install <플러그인 이름>@phro
```

새 플러그인이 추가되면 `claude plugin marketplace update phro`로 목록을 갱신합니다.

## 플러그인

| 플러그인 | 설명 | 설치 |
|---|---|---|
| [phro-humanize](https://github.com/ThatsHoon/phro-humanize) | AI가 쓴 한글 텍스트에서 AI 티 패턴(10개 카테고리 85종)을 찾아 사람이 쓴 글처럼 윤문합니다. [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai)(MIT) 기반에 토큰 효율화를 더했습니다. | `claude plugin install phro-humanize@phro` |
| [phro-interactive-demo](https://github.com/ThatsHoon/phro-interactive-demo) | 앱 기획서(기능·플로우·상태 규칙)를 발표용으로 동작하는 데모 시뮬레이터로 만듭니다. | `claude plugin install phro-interactive-demo@phro` |
| [phro-prompt-nudge](https://github.com/ThatsHoon/phro-prompt-nudge) | 입력과 대화 맥락을 관찰해 더 나은 다음 질문·프롬프트를 입력창 위에 제안합니다. | `claude plugin install phro-prompt-nudge@phro` |
| [work-phro](https://github.com/ThatsHoon/work-phro-plugin) | Claude 답변에서 AI·IT 용어를 데스크톱 패널로 자동 수집합니다. 학습용 웹 서비스 workphro(work.phro.net)는 별도 서비스로, 연결하면 모은 용어가 그곳으로 갑니다(0.21.0에서 phro-learn에서 이름이 바뀜. 예전 이름으로 설치했다면 `claude plugin uninstall phro-learn@phro` 후 새 이름으로 설치하고 다시 로그인하세요). | `claude plugin install work-phro@phro` |
| [phro-trend](https://github.com/ThatsHoon/phro-trend) | Hugging Face 트렌딩 AI 논문 3편을 기존 방식, 문제, 개선, 활용 구조, 예시, 다이어그램을 담은 한국어 실무 설명자료로 만듭니다. | `claude plugin install phro-trend@phro` |
| [phro-project](https://github.com/ThatsHoon/phro-project) | 긴 프로젝트가 방향을 잃지 않게 합니다. 플러그인 설계·점검, 핵심 목표·아키텍처 문서 유지, 폴더 재구성, 소유자 결정 대기열을 다룹니다. | `claude plugin install phro-project@phro` |
| [phro-icon](https://github.com/ThatsHoon/phro-icon) | 서비스가 무엇을 위한 것인지부터 정리해 로고와 아이콘 세트를 SVG로 설계합니다. 심벌, 앱 아이콘, 파비콘, 워드마크, PNG·ico, 미리보기 페이지를 프로젝트 안의 생성기가 그립니다. | `claude plugin install phro-icon@phro` |

## 플러그인 추가하기

`.claude-plugin/marketplace.json`의 `plugins`에 항목을 하나 더합니다. 플러그인 저장소에는 `.claude-plugin/plugin.json`만 있으면 됩니다. `github` 소스는 SSH로 복제해서 SSH 키가 없는 사용자는 설치에 실패하므로 HTTPS `url` 소스를 씁니다.

```json
{
  "name": "phro-새-플러그인",
  "description": "한 줄 설명",
  "source": { "source": "url", "url": "https://github.com/ThatsHoon/새-플러그인-저장소.git" }
}
```

## 라이선스

목록 파일은 [MIT](LICENSE). 각 플러그인의 라이선스는 해당 저장소를 따릅니다.
