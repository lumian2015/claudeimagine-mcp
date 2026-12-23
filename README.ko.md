# Claude Imagine — 클로드 이미지 생성 MCP 서버 & Claude Code 플러그인
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lumian2015-claudeimagine-mcp-d2544f26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lumian2015-claudeimagine-mcp-d2544f26)


[English](./README.md) | **한국어** | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português](./README.pt.md)

클로드(Claude)에 이미지 생성·편집·영상 생성 기능을 추가하는 원격 [Model Context Protocol (MCP)](https://modelcontextprotocol.io) 서버입니다. 별도의 Google/OpenAI API 키 없이 한 번만 연결하면 `claude.ai`, Claude Desktop, Claude Code 대화창 안에서 한국어로 바로 이미지를 만들 수 있습니다.

> 본 프로젝트는 [Claude Imagine](https://claudeimagine.com/ko) 기반의 **독립·비공식** MCP 서버입니다. Anthropic과 제휴하거나 공식 보증을 받지 않습니다.

- 한국어 메인 스튜디오: [클로드 이미지 생성 — claudeimagine.com/ko](https://claudeimagine.com/ko)
- 한국어 MCP 상세 가이드: [클로드 이미지 생성 MCP 설정 가이드](https://claudeimagine.com/ko/claude-image-mcp)
- 클로드 이미지 생성 가능 여부: [클로드 이미지 생성 못함? 원인과 해결법](https://claudeimagine.com/ko/can-claude-generate-images)

## MCP 엔드포인트

```
https://claudeimagine.com/api/mcp
```

- 전송 방식: Streamable HTTP
- 인증 방식: OAuth 2.1 (PKCE + 동적 클라이언트 등록) — API 키를 복사해 붙일 필요 없이 브라우저 로그인 1회로 연결됩니다.
- 무료 체험: 가입 시 9크레딧 무료 + 첫 OAuth MCP 연결 시 6크레딧 추가(유효기간 14일), 총 **15크레딧 무료** (카드 불필요).

## 1분 설치 및 연결 방법

**Claude Code — 플러그인으로 설치 (추천):**

```bash
/plugin marketplace add lumian2015/claudeimagine-mcp
/plugin install claude-imagine@claudeimagine-mcp
```

설치 후 `/mcp`를 실행해 브라우저 OAuth 로그인을 한 번 완료하면 즉시 활성화됩니다.

**Claude Code — 원격 커넥터 1줄 명령어:**

```bash
claude mcp add --transport http claude-imagine https://claudeimagine.com/api/mcp
```

**claude.ai / Claude Desktop:**  
`Customize` → `Connectors` → **+** → `Add custom connector`에서 위 엔드포인트 URL을 붙여넣고 로그인하세요.

## 지원 MCP 도구 (총 11종)

| 도구 이름 | 기능 설명 |
| --- | --- |
| `generate_image` | 텍스트로 이미지 생성. 지원 모델: `nano-banana-2`(기본, 1K 5크레딧), `nano-banana-2.1`, `gpt-image-2.6`(1K 표준 3크레딧, 품질·GIF 지원), `gpt-image-2.5`, `seedream-5.5`, `flux-3-image`, `flux-3-klein`, `z-image`(1크레딧). |
| `edit_image` | 기존 이미지 URL을 참고해 배경 변경·사물 추가·스타일 변환 등 편집. |
| `vectorize_image` | 생성 이미지나 PNG/JPG/WebP를 편집 가능한 SVG 벡터로 변환 (2크레딧). |
| `list_styles` | 유튜브 썸네일·책 표지·포스터·제품 사진 등 24종 프리셋 스타일 조회 (무료). |
| `generate_video` | 텍스트·이미지·참고 클립으로 영상 생성 (`h3-max-turbo` 첫 5초·480p 무료, `grok-imagine`, `seedance-2.5`/`2.0`, `gemini-omni-1.2-flash`, `veo-3.1-fast`, `kling-4.0` 등). |
| `plan_product_ad` | 제품 사진 기반 광고 비주얼·숏폼 제작 워크플로우 가이드. |
| `quote_generation` | 실행 전 정확한 크레딧 비용과 잔액을 무료로 사전 견적. |
| `check_generation` | 시간이 오래 걸리는 렌더링 작업 결과를 작업 ID로 재조회. |
| `list_generations` | 웹과 MCP에서 만든 최근 생성 기록 조회. |
| `list_models` | 사용 가능한 이미지·영상 모델 목록과 실시간 크레딧 단가 확인. |
| `get_credits` | 남은 크레딧 잔액 확인. |

실패한 생성 작업은 크레딧이 자동 환불됩니다.

## Skill과 MCP의 차이

Claude Code에서 프로젝트 폴더에 바로 이미지 파일을 저장하는 로컬 스크립트 방식이 필요하다면 [Nano Banana Claude Skill](https://github.com/lumian2015/nano-banana-claude-skill/blob/main/README.ko.md)을 사용할 수 있습니다. MCP와 Skill, 웹 생성기는 모두 하나의 크레딧 잔액을 공유합니다.

## 라이선스

MIT — [LICENSE](LICENSE) 참고.
