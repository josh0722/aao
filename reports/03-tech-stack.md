# AAO 기술 스택 & 프로토콜 분석 리포트

> 마지막 업데이트: 2026-03-23

## 핵심 요약

- **ACP(OpenAI+Stripe)**와 **UCP(Google+Shopify)** 두 오픈 표준이 2025년 등장하며 Agentic Commerce의 기술 기반을 형성 중. 아직 표준화 경쟁 진행 중.
- Shopify가 2026년 3월 말 Agentic Storefronts를 전 스토어 기본 활성화 예정 → **기술 구현 장벽이 급격히 낮아지는 시점**.
- 바이브코딩(AI 보조 개발)으로 MVP 충분히 가능. 단, AI 플랫폼 알고리즘의 블랙박스화가 핵심 리스크.

---

## 1. 주요 프로토콜 & 표준

### 1-1. ACP (Agentic Commerce Protocol)

| 항목 | 내용 |
|------|------|
| **주체** | OpenAI + Stripe (공동 개발, Apache 2.0 오픈소스) |
| **현재 상태** | Beta (2025년 9월 런칭) |
| **스펙 버전** | YYYY-MM-DD 형식 (2025년 9월~2026년 초) |
| **공식 문서** | [agenticcommerce.dev](https://www.agenticcommerce.dev/) |
| **GitHub** | [agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) |
| **구현 방식** | REST API 또는 MCP 서버 |
| **구현 난이도** | **보통** — REST API 구현 가능. 단, 결제(Stripe)·인증 연동 필요 |

**핵심 동작 방식**: ChatGPT(구매자 AI) ↔ 셀러 시스템 간의 표준 통신 규약. 구매 흐름(product discovery → cart → checkout → payment)을 AI 에이전트가 자동 처리.

**수수료**: OpenAI가 ChatGPT 경유 판매에 4% 수수료 부과 (2025년 9월~)

**AAO 관련성**: ChatGPT Shopping 노출 최적화의 핵심 기술. ACP 미구현 = ChatGPT Instant Checkout 불가

**출처**: [OpenAI 공식](https://openai.com/index/buy-it-in-chatgpt/), [Stripe 블로그](https://stripe.com/blog/developing-an-open-standard-for-agentic-commerce), [checkout.com](https://www.checkout.com/blog/openai-acp-google-ucp-difference)

---

### 1-2. UCP (Universal Commerce Protocol)

| 항목 | 내용 |
|------|------|
| **주체** | Google + Shopify (공동 개발, 오픈 표준) |
| **현재 상태** | 런칭 2026년 1월, 확산 중 |
| **공식 문서** | [ucp.dev](https://ucp.dev/), [developers.google.com/merchant/ucp](https://developers.google.com/merchant/ucp) |
| **파트너** | Walmart, Target, Home Depot, Wayfair, Etsy, Adyen, Visa, Mastercard, Stripe, American Express 등 20개+ |
| **구현 방식** | REST, MCP, AP2 (Agent Payments Protocol), A2A (Agent2Agent) |
| **구현 난이도** | **보통~어려움** — 다중 프로토콜 지원, 대형 리테일러 맞춤 설계 |

**핵심 동작 방식**: Google AI Mode·Gemini 앱 내에서 직접 결제(checkout) 가능. 카탈로그 실시간 연동(재고·가격·변형 상품)

**수수료**: 현재 0% (Google 정책)

**AAO 관련성**: Google AI Mode 노출 최적화의 핵심. UCP 미구현 = Google AI Mode 인앱 결제 불가

**출처**: [Google Developers Blog](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/), [TechCrunch 2026.01.11](https://techcrunch.com/2026/01/11/google-announces-a-new-protocol-to-facilitate-commerce-using-ai-agents/), [Shopify Engineering](https://shopify.engineering/ucp)

---

### 1-3. Shopify Agentic Storefronts

| 항목 | 내용 |
|------|------|
| **주체** | Shopify |
| **현재 상태** | 2026년 3월 말 전 스토어 기본 활성화 예정 |
| **공식 문서** | [shopify.dev/docs/agents](https://shopify.dev/docs/agents) |
| **지원 플랫폼** | ChatGPT, Google AI Mode, Microsoft Copilot (예정) |
| **구현 난이도** | **쉬움** — Shopify 사용 중이면 자동 적용 |

**핵심 동작 방식**: ChatGPT에서 Shopify 상품 검색 시 자동 노출 + Instant Checkout. JavaScript 라이브러리로 외부 페이지 임베딩 가능.

**AAO 관련성**: **Shopify 셀러는 별도 ACP/UCP 직접 구현 없이 자동으로 agentic 커머스에 참여** — 이는 곧 "기본 참여는 자동"이지만 "우선 노출을 위한 최적화"는 별도로 필요함을 의미

**출처**: [Shopify News](https://www.shopify.com/news/winter-26-edition-agentic-storefronts), [Shopify Dev Docs](https://shopify.dev/docs/agents)

---

### 1-4. llms.txt

| 항목 | 내용 |
|------|------|
| **주체** | Jeremy Howard (개인 제안, 2024.09) |
| **현재 상태** | 비공식 표준 (사실상 초안) |
| **채택 현황** | 2025년 6월 기준 0.3% (약 844K 사이트, 2025.10) |
| **공식 문서** | [llmstxt.org](https://llmstxt.org/) |
| **구현 난이도** | **쉬움** — Markdown 파일 1개 생성 |

**핵심 동작 방식**: 웹사이트 루트에 `/llms.txt` 파일을 배치하여 AI 크롤러에게 사이트 구조와 주요 콘텐츠를 안내

**리스크**: 실제 AI 인용에 통계적으로 유의미한 효과 없음 (seranking.com 연구). LLM 제공업체들이 아직 공식 지원하지 않음.

**AAO 관련성**: 단독으로는 효과 미입증. Schema.org + 피드 품질이 더 중요.

**출처**: [Rankability 채택 연구](https://www.rankability.com/data/llms-txt-adoption/), [SE Ranking: llms.txt doesn't work](https://seranking.com/blog/llms-txt/), [BigCommerce 가이드](https://www.bigcommerce.com/blog/ecommerce-llms-txt/)

---

### 1-5. Schema.org Product Markup

| 항목 | 내용 |
|------|------|
| **주체** | Schema.org (Google, Microsoft, Yahoo, Yandex 공동) |
| **현재 상태** | Production (기존 표준) |
| **채택 현황** | 광범위 (대부분 플랫폼 자동 지원) |
| **구현 난이도** | **쉬움** — JSON-LD 마크업 추가 |

**AAO 관련성**: AI 에이전트가 상품 정보를 파싱하는 기반 데이터. Product, Offer, Review, AggregateRating 스키마가 핵심.

**출처**: 기존 표준, 별도 출처 불필요

---

### 1-6. MCP (Model Context Protocol)

| 항목 | 내용 |
|------|------|
| **주체** | Anthropic (2024 오픈소스 공개) |
| **현재 상태** | Production (스펙 버전 2025-03-26) |
| **채택 플랫폼** | Claude, ChatGPT(OpenAI), VS Code Copilot, Cursor, MCPJam 등 |
| **공식 문서** | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2025-03-26) |
| **구현 방식** | JSON-RPC 2.0 기반, 3대 기능: Resources / Tools / Prompts |
| **구현 난이도** | **보통** — Python/TypeScript SDK 제공 |

**AAO 관련성**: ACP의 구현 옵션 중 하나 (ACP = REST API 또는 MCP 서버로 구현 가능). 셀러가 MCP 서버를 만들면 Claude·ChatGPT 등 여러 AI 에이전트와 통신 가능.

**출처**: [modelcontextprotocol.io](https://modelcontextprotocol.io/introduction)

---

## 2. 플랫폼별 API & 연동 방법

### 2-1. Shopify Agentic Checkout
- **방법**: Agentic Storefronts 자동 활성화 (2026.03 말) + Shopify Admin에서 관리
- **추가 최적화**: 상품 메타데이터 품질 향상, AI 친화적 설명 작성

### 2-2. ChatGPT Shopping (OpenAI)
- **방법 A**: ACP 구현 (REST 또는 MCP 서버)
- **방법 B**: Shopify 사용 시 자동 (Shopify가 ACP 구현 대신)
- **수수료**: 4% (OpenAI)
- **참고**: [openai.com/commerce](https://developers.openai.com/commerce)

### 2-3. Google AI Mode (UCP)
- **방법**: UCP 구현 또는 Shopify를 통한 간접 지원
- **수수료**: 현재 0%
- **참고**: [developers.google.com/merchant/ucp](https://developers.google.com/merchant/ucp)

### 2-4. Amazon Rufus
- **방법**: Amazon 셀러 센트럴 내 상품 데이터 최적화 (별도 API 없음)
- **Rufus가 참조하는 데이터**: 상품 제목, 설명, 리뷰, A+ 콘텐츠

### 2-5. Perplexity
- **방법**: Perplexity Merchant Program 신청 (현재 무료)
- **추가 연동**: Firmly.ai (네이티브 결제)
- **수수료**: 현재 0%

---

## 3. 기술 구현 난이도 평가

| 기술 | 난이도 | 이유 |
|------|--------|------|
| Schema.org 마크업 | 쉬움 | JSON-LD, 플랫폼 자동 지원 많음 |
| llms.txt | 쉬움 | Markdown 파일 1개 |
| Shopify Agentic Storefronts | 쉬움 | 자동 활성화 예정 |
| ACP (ChatGPT) | 보통 | REST/MCP 구현, Stripe 연동 필요 |
| UCP (Google) | 보통~어려움 | 다중 프로토콜, 대형 리테일러 설계 |
| MCP 서버 구현 | 보통 | SDK 제공, 하지만 서버 인프라 필요 |
| Amazon Rufus 최적화 | 보통 | 알고리즘 불투명, 데이터 품질 중심 |

---

## 4. 바이브코딩 MVP 가능성 평가

**가능한 범위 (바이브코딩으로 4~8주):**
- Shopify 상품 데이터 분석 및 AI 친화적 설명 자동 생성
- Schema.org 마크업 자동 생성/검증
- Amazon Rufus 최적화 권고사항 생성
- ChatGPT/Perplexity 인용 모니터링 대시보드
- llms.txt 자동 생성

**어려운 범위 (전문 개발 필요):**
- ACP 서버 전체 구현 (Stripe 결제 연동 포함)
- UCP 완전 구현 (멀티 프로토콜)
- 실시간 AI 검색 트래킹 인프라

**결론**: MVP 충분히 가능. ACP/UCP 직접 구현 대신 Shopify의 자동 지원을 활용하면 기술 장벽 최소화 가능.

---

## 5. 기술적 해자(moat) 가능성

| 영역 | 해자 가능성 | 이유 |
|------|------------|------|
| 프로토콜 구현 | 낮음 | 오픈소스, 누구나 구현 가능 |
| 데이터 품질 최적화 알고리즘 | 중간 | AI 알고리즘이 블랙박스이므로 경험적 know-how 축적 가능 |
| 다중 플랫폼 통합 | 중간 | 통합 복잡도가 barrier |
| 실시간 AI 인용 모니터링 | 높음 | 데이터 수집 인프라 구축에 시간과 비용 필요 |
| 셀러별 최적화 데이터 누적 | 높음 | 네트워크 효과 가능 |

---

## 불확실성 & 리스크

1. **ACP vs UCP 표준 경쟁**: OpenAI(ACP)와 Google(UCP)이 각자 표준을 밀고 있음. 두 표준 동시 지원 필요 시 개발 부담 2배. 어느 쪽이 주류가 될지 현재 불확실.
2. **플랫폼 수수료 변동**: ChatGPT 4% 수수료, Perplexity 0% → 향후 Perplexity 수익화 시 수수료 도입 가능.
3. **Shopify 자체 최적화 도구 확대**: Shopify가 자체적으로 AI 최적화 도구를 제공하면 미들웨어 SaaS 압박.
4. **AI 알고리즘 블랙박스**: Rufus, ChatGPT Shopping의 상품 선택 알고리즘이 공개되지 않아 최적화 방법론이 실험적.
5. **프로토콜 버전 업데이트**: ACP가 YYYY-MM-DD 버전 관리 중. 빈번한 업데이트 시 유지보수 부담.

---

## 출처 목록

- [OpenAI: Buy it in ChatGPT (ACP 공식 발표)](https://openai.com/index/buy-it-in-chatgpt/) 🟢
- [Stripe: Developing an open standard for agentic commerce](https://stripe.com/blog/developing-an-open-standard-for-agentic-commerce) 🟢
- [ACP GitHub Repository](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) 🟢
- [agenticcommerce.dev (공식 사이트)](https://www.agenticcommerce.dev/) 🟢
- [Google Developers Blog: UCP](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/) 🟢
- [Google Developer Docs: UCP](https://developers.google.com/merchant/ucp) 🟢
- [TechCrunch: Google announces UCP (2026.01.11)](https://techcrunch.com/2026/01/11/google-announces-a-new-protocol-to-facilitate-commerce-using-ai-agents/) 🟡
- [Shopify Agentic Storefronts](https://www.shopify.com/news/winter-26-edition-agentic-storefronts) 🟢
- [Shopify Dev Docs: Agents](https://shopify.dev/docs/agents) 🟢
- [Shopify Engineering: Building UCP](https://shopify.engineering/ucp) 🟢
- [MCP Specification 2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26) 🟢
- [llmstxt.org](https://llmstxt.org/) 🟡
- [Rankability: llms.txt Adoption Research](https://www.rankability.com/data/llms-txt-adoption/) 🟡
- [SE Ranking: llms.txt doesn't work](https://seranking.com/blog/llms-txt/) 🟡
- [checkout.com: ACP vs UCP difference](https://www.checkout.com/blog/openai-acp-google-ucp-difference) 🟡
