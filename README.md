# FormForge AI

> 영상 기반 운동 자세 분석과 상반된 관점의 AI 코치 토론을 결합한 멀티 에이전트 프로토타입.

- **Live demo:** https://formforge-app-988838927510.us-central1.run.app
- **Demo video:** https://www.youtube.com/watch?v=qO3w-3PMY-A
- **Hackathon:** Google Cloud Rapid Agent Hackathon — Arize Track

## Overview

FormForge AI는 운동 영상을 입력받아 자세 데이터를 추출하고, 서로 다른 관점을 가진 두 AI 코치가 분석 결과를 토론한 뒤 중재 에이전트가 실행 가능한 피드백으로 정리하는 서비스입니다.

- **Encourager:** 동기 부여와 긍정적인 코칭 관점
- **Scrutinizer:** 위험 신호와 개선이 필요한 동작을 엄격하게 검토
- **Mediator:** 두 코치의 의견과 사용자 경험 수준·부상 이력을 고려해 권고와 우선순위별 행동 항목을 구성

본 프로젝트는 운동 자세에 관한 참고용 정보를 제공하는 프로토타입이며, 의료 진단이나 전문적인 치료·운동 처방을 대체하지 않습니다.

## End-to-end workflow

1. **Video input** — 운동 영상, 운동 종류, 경험 수준, 부상 이력을 입력합니다.
2. **Pose extraction** — MediaPipe와 OpenCV로 반복 동작의 주요 프레임과 정량 지표를 추출합니다.
3. **Multimodal interpretation** — Gemini가 샘플링된 프레임을 해석하고 촬영 각도에 따라 관찰 가능한 안전 신호를 구조화합니다.
4. **Parallel coaching** — Google ADK 에이전트 두 개가 같은 데이터를 독립적으로 검토합니다.
5. **Adversarial debate** — 후속 라운드에서 각 에이전트가 상대의 직전 주장을 참고해 논점을 좁히고, 별도 judge가 합의 여부를 평가합니다.
6. **Mediation** — Mediator가 토론 결과와 사용자 맥락을 통합해 핵심 권고와 우선순위별 행동 항목을 생성합니다.
7. **Feedback loop** — 사용자 피드백을 저장하고 토론 품질을 평가합니다. warmth/harshness의 선택형 피드백은 결정론적 변화량으로 반영하고, 상세도(detail)는 LLM judge의 제안을 반영합니다.

## Architecture highlights

### Multi-agent orchestration

Google ADK 기반으로 Encourager와 Scrutinizer를 병렬 실행하고 여러 라운드의 교차 검토를 수행합니다. 합의 판정은 별도 judge 호출로 분리해 토론 결과와 판정 결과를 추적할 수 있도록 구성했습니다.

### Two-stage pose pipeline

- **Stage 1:** MediaPipe Pose와 수치 처리 로직으로 관절 위치·각도·반복 동작 관련 지표를 계산합니다.
- **Stage 2:** Gemini가 제한된 수의 키프레임을 보고 카메라 각도와 관찰 가능한 안전 플래그를 해석합니다.

촬영 각도상 확인할 수 없는 위험을 추측하지 않도록 프롬프트와 출력 스키마에 제약을 두었습니다.

### MCP and observability

커스텀 FastMCP 서버는 과거 토론 및 유사 안전 플래그 조회 도구를 제공합니다. Phoenix trace 조회가 불가능하면 과거 토론은 Firestore로 대체합니다. **현재 유사 안전 플래그 검색은 Vertex AI Vector Search가 운영 경로에 배포된 상태가 아니며 Firestore 스캔 fallback을 사용합니다.**

Arize Phoenix와 OpenTelemetry 계측을 통해 에이전트 및 평가 호출의 추적 정보를 수집하도록 구성했습니다.

## Tech stack

| Layer | Technology |
|---|---|
| Agent orchestration | Python, Google ADK |
| Generative AI | Gemini 2.5 Pro / Flash, Gemini 3.5 Flash judge |
| Pose / video | MediaPipe Pose, OpenCV, NumPy |
| MCP | FastMCP, MCP |
| Observability | Arize Phoenix, OpenTelemetry |
| Persistence | Google Cloud Firestore, Cloud Storage |
| Similar-flag lookup | Current Firestore scan fallback; Vertex AI Vector Search setup exists but is not the active lookup path |
| UI | Streamlit |
| Deployment | Google Cloud Run |

## Repository structure

- `agents/` — pose extraction, coach agents, debate orchestration, mediator, pipeline runner
- `evals/` — convergence judge, LLM judge, feedback and persona adjustment
- `mcp/` — Phoenix introspection MCP server
- `storage/` — Firestore, Cloud Storage and vector-search setup
- `ui/` — Streamlit application and result components
- `tests/` — sample pose data and component-level tests
- `ARCHITECTURE.md` — system design and component responsibilities

## Local development

Python 3.11+ is recommended.

```bash
git clone https://github.com/alsgur9865-sketch/formforge-ai
cd formforge-ai
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

mkdir -p data/models
curl -L -o data/models/pose_landmarker_full.task \
  https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_full/float16/latest/pose_landmarker_full.task

cp .env.example .env
# Configure Google Cloud, Gemini, Firestore/Storage and optional Phoenix credentials.
streamlit run ui/streamlit_app.py
```

Cloud Run deployment assets and configuration are documented in `deploy/`.

## Validation and limitations

The repository separates deterministic unit tests from credentialed integration checks.

Run the same offline-safe checks used by GitHub Actions:

```bash
python -m pytest -q \
  tests/test_feedback_loop.py \
  tests/test_pose_extractor.py \
  tests/test_mediator.py
```

These tests do not call Gemini, Phoenix or Firestore. The CI workflow runs this deterministic subset on pushes and pull requests.

The following acceptance scripts are **not** part of the credential-free CI job:

- `tests/test_debate.py` and `tests/test_orchestrator.py` call Gemini and Phoenix; they require valid credentials and can incur model usage costs.
- `tests/test_firestore.py` writes test records to Firestore and requires a configured Google Cloud project and credentials. Do not point it at production data.
- The `--e2e` path in `tests/test_feedback_loop.py` also requires Firestore and an existing debate record.

CI does not prove that Google Cloud credentials, Cloud Run, uploads or third-party services are currently available. External model calls and cloud resources require valid credentials and may incur usage costs.

AI-generated form analysis can be incomplete or incorrect; camera angle and video quality constrain what can be inferred. The service is informational only and is not medical advice.

## What this project demonstrates

- Multimodal AI workflow combining video frames and numerical pose measurements
- Multi-agent orchestration, adversarial debate and judge-based convergence
- MCP tool integration and trace-based observability
- Persistent user context and feedback-driven persona adjustment
- Cloud deployment of an AI application with asynchronous job execution
