# Senior check-in backend

Voice or text check-in from an older adult, in their language, turned into a
structured record, run through a deterministic safety layer, placed on a
four-rung action ladder, pushed to the family over Linq, and handed to the ED as
a pre-arrival packet when it matters.

**Sprint 0 and the Sprint 1 spine are running.** The contract is frozen, the
server is live, the demo path works end to end in English, Spanish and French,
and 124 tests guard it (under 3 seconds, no network).

## Architecture diagram

```mermaid
flowchart TD

subgraph group_check_in_intake["Check-in intake"]
  node_fastapi_app["FastAPI app<br/>[main.py]"]
  node_check_in_api["Check-in API<br/>[api.py]"]
  node_voice_transcription["Voice transcription<br/>[voice.py]"]
  node_llm_symptom_pass["LLM symptom pass<br/>[llm.py]"]
  node_symptom_extraction["Symptom extraction<br/>[extraction.py]"]
  node_risk_scoring["Risk scoring<br/>[risk.py]"]
  node_red_flag_rules["Red-flag rules<br/>[rules.py]"]
  node_action_ladder["Action ladder<br/>[ladder.py]"]
  node_explanation_templates["Explanation templates<br/>[explain.py]"]
end

subgraph group_people_and_messaging["People and messaging"]
  node_circle_and_alerts["Circle and alerts<br/>[circle.py]"]
  node_family_notifications["Family notifications<br/>[notify.py]"]
  node_linq_messaging["Linq messaging<br/>[linq.py]"]
  node_linq_event_webhooks["Linq event webhooks<br/>[linq_events.py]"]
  node_post_discharge_follow_up["Post-discharge follow-up<br/>[followup.py]"]
  node_reminders["Reminders<br/>[reminders.py]"]
end

subgraph group_evidence_and_data["Evidence and data"]
  node_evidence_resolution["Evidence resolution<br/>[evidence.py]"]
  node_ingredient_lookup["Ingredient lookup<br/>[lookup.py]"]
  node_retrieval_context["Retrieval context<br/>[retrieval.py]"]
  node_persistence["Persistence<br/>[persistence.py]"]
  node_store["Store<br/>[store.py]"]
  node_risk_model["Risk model<br/>[model.py]"]
end

subgraph group_caregiver_dashboard["Caregiver dashboard"]
  node_dashboard_app["Dashboard app<br/>[App.tsx]"]
  node_risk_panel["Risk panel<br/>[RiskPanel.tsx]"]
  node_risk_copy["Risk copy<br/>[riskCopy.ts]"]
  node_api_client["API client<br/>[api.ts]"]
end

subgraph group_outside["Outside"]
  node_older_adult(("Older adult"))
  node_family_caregiver(("Family caregiver"))
end

node_older_adult -->|"sends check-in"| node_check_in_api
node_check_in_api -->|"transcribes speech"| node_voice_transcription
node_check_in_api -->|"extracts symptoms"| node_llm_symptom_pass
node_check_in_api -->|"schedules follow-up"| node_post_discharge_follow_up
node_llm_symptom_pass -->|"unions lexicon"| node_symptom_extraction
node_llm_symptom_pass -->|"builds context"| node_retrieval_context
node_risk_scoring -->|"evaluates rules"| node_red_flag_rules
node_risk_scoring -->|"resolves ingredients"| node_ingredient_lookup
node_risk_scoring -->|"scores risk"| node_risk_model
node_action_ladder -->|"evaluates rules"| node_red_flag_rules
node_action_ladder -->|"renders explanation"| node_explanation_templates
node_action_ladder -->|"records action"| node_store
node_check_in_api -->|"runs ladder"| node_action_ladder
node_check_in_api -->|"opens alerts"| node_circle_and_alerts
node_circle_and_alerts -->|"sends message"| node_linq_messaging
node_family_notifications -->|"sends message"| node_linq_messaging
node_linq_event_webhooks -->|"opens alerts"| node_circle_and_alerts
node_linq_event_webhooks -->|"replies in chat"| node_linq_messaging
node_post_discharge_follow_up -->|"sends message"| node_linq_messaging
node_reminders -->|"sends message"| node_linq_messaging
node_action_ladder -.->|"persists record"| node_persistence
node_risk_panel -.->|"fetches risk"| node_api_client
node_risk_panel -->|"labels risk"| node_risk_copy
node_family_caregiver -->|"views dashboard"| node_dashboard_app
node_evidence_resolution -->|"resolves ingredient"| node_ingredient_lookup
node_fastapi_app -->|"uses"| node_persistence

click node_fastapi_app "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/main.py"
click node_check_in_api "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/routers/api.py"
click node_voice_transcription "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/voice.py"
click node_llm_symptom_pass "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/llm.py"
click node_symptom_extraction "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/extraction.py"
click node_risk_scoring "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/risk.py"
click node_red_flag_rules "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/rules.py"
click node_action_ladder "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/ladder.py"
click node_explanation_templates "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/explain.py"
click node_circle_and_alerts "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/circle.py"
click node_family_notifications "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/notify.py"
click node_linq_messaging "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/linq.py"
click node_linq_event_webhooks "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/linq_events.py"
click node_post_discharge_follow_up "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/followup.py"
click node_reminders "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/reminders.py"
click node_evidence_resolution "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/evidence.py"
click node_ingredient_lookup "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/datasets/lookup.py"
click node_retrieval_context "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/retrieval.py"
click node_persistence "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/persistence.py"
click node_store "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/store.py"
click node_risk_model "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/backend/app/datasets/model.py"
click node_dashboard_app "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/frontend/src/App.tsx"
click node_risk_panel "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/frontend/src/RiskPanel.tsx"
click node_risk_copy "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/frontend/src/riskCopy.ts"
click node_api_client "https://github.com/aaravhmodi/seniorhealthdashboard/blob/main/frontend/src/api.ts"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_fastapi_app,node_check_in_api,node_voice_transcription,node_llm_symptom_pass,node_symptom_extraction,node_risk_scoring,node_red_flag_rules,node_action_ladder,node_explanation_templates toneBlue
class node_circle_and_alerts,node_family_notifications,node_linq_messaging,node_linq_event_webhooks,node_post_discharge_follow_up,node_reminders toneAmber
class node_evidence_resolution,node_ingredient_lookup,node_retrieval_context,node_persistence,node_store,node_risk_model toneMint
class node_dashboard_app,node_risk_panel,node_risk_copy,node_api_client toneRose
class node_older_adult,node_family_caregiver toneIndigo
```

Drawn from the code by [GitDiagram](https://gitdiagram.com/aaravhmodi/seniorhealthdashboard), where you can explore it.

## Run it

```bash
cd backend
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt   # macOS/Linux: .venv/bin/python
.venv/Scripts/python -m pytest -q
.venv/Scripts/python -m uvicorn app.main:app --reload --port 8000
```

Then open <http://localhost:8000/docs>. It seeds three synthetic seniors on
startup, so the dashboard has data on first load.

```bash
curl -X POST localhost:8000/checkins -H 'content-type: application/json' -d '{
  "senior_id":"sen_rosa","source":"voice","language":"es",
  "text":"Me falta el aire y tengo nausea, y estoy sudando frio.",
  "transcript_confidence":0.93}'
```

That returns level 3, the `cardiac_acs` red flag, a Spanish explanation, and a
PHI-free text for the daughter. `GET /demo/scenarios` has the rest of the
scripted demo inputs with their expected levels.

## What is real and what is a stand-in

| piece | status | notes |
|---|---|---|
| red-flag rules, action ladder | **real** | the safety layer; never overridden by a model |
| symptom extraction | **real** | lexicon (6 languages) unioned with an LLM pass |
| explanations | **real** | templates in 6 languages; LLM rephrases when a key is set |
| senior voice persona | **real** | `persona.py`, enforced by `lint()` in tests |
| baseline (own history) | **real** | split-half trend over 14 days |
| vector retrieval | **real** | OpenAI embeddings, hashed offline fallback |
| OpenAI | **wired** | `gpt-5.6-luna`; falls back to templates without a key |
| dataset pipelines | **written and tested** | run the loaders (docs/DATA.md) to replace the MOCK cards |
| NHAMCS / NEISS / FAERS numbers | placeholder until loaded | `source` starts with `MOCK` |
| Linq send and scheduled reminders | mocked unless `LINQ_API_KEY` set and `MOCK_MODE=false` | The website schedules or sends; FastAPI delivers through Linq |
| Deepgram | **real** | speech in and out, verified by a live round trip; streaming is the next piece |
| storage | in memory, behind a `Store` interface | swap to DuckDB/Postgres |

## Languages

English, Spanish, French, Chinese, Portuguese and Hindi for intake and
explanations. Parity is tested: the same complaint must reach the same rung in
English, Spanish and French, because the clinical answer cannot depend on which
language you speak.

Deepgram listens in far more languages than it speaks. Checked against its
models endpoint on this account: nova-3 hears all six of ours, while Aura-2
speaks only English, Spanish and French. Chinese, Portuguese and Hindi patients
are marked `voice_output_supported: false` and read the reply instead. Wei
(Mandarin) is seeded to make that path visible in the demo.

Transcripts come back properly accented, so `extraction.fold()` strips Latin
accents before matching -- without it, "náusea" missed and "nausea" hit, which
is a bug that only ever appears with a live microphone.

## Design decisions worth knowing

**The LLM never picks the level.** Rules set a floor from can't-miss
presentations, evidence can only raise it, and low confidence rounds up. The
model extracts and explains. That is what makes this defensible in front of
judges, and it is enforced by `test_rules_are_never_overridden_downward`.

**Geriatric presentations are the point.** The rules encode the misses that
generic triage makes in older adults: an MI without chest pain (breathless plus
nausea or cold sweat), a UTI presenting as new confusion, a minor fall on an
anticoagulant, two abnormal vitals as a sepsis screen.

**No PHI over SMS.** iMessage and SMS are not HIPAA-grade, so an outbound text
carries a status word and a consented link. `notify.compose` asserts on leaks
and a test checks it.

**The model is on a leash.** LLM extraction is a *union* with the lexicon, so a
model can add what the lexicon missed but never delete a symptom that triggered
a red flag. Generated text is rejected unless it passes the style lint, stays in
the right language, and still contains the action word for its level. No key, a
timeout, bad JSON or elderspeak all land on the same deterministic template, and
`evaluation.llm_used` reports which path ran.

**Nothing here is real patient data.** Every senior and check-in is synthetic,
and every statistic is a labelled placeholder until the loaders run.

## Layout

```
backend/app
  schemas.py     the contract (see ../CONTRACT.md)
  rules.py       deterministic red flags -> level floor
  ladder.py      floor + evidence + confidence -> Evaluation
  persona.py     how we speak to an older adult (see ../docs/PERSONA.md)
  llm.py         OpenAI extraction + phrasing, guarded, always with a fallback
  retrieval.py   vector index: guidelines, cohort stats, their own history
  evidence.py    real cards when the warehouse is loaded, MOCK when it is not
  extraction.py  text -> symptoms, 6 languages, explicit negations
  explain.py     patient-facing wording per language
  notify.py      Linq send, PHI-free composition
  handoff.py     ED pre-arrival packet
  seed.py        four synthetic seniors, 14 days of history
  store.py       in-memory store + baseline computation
  events.py      /events fan-out
  datasets/      NHAMCS / NEISS / FAERS loaders -> DuckDB (see ../docs/DATA.md)
  routers/       api.py (REST), ws.py (WebSocket)
```

## Turning on the real integrations

Everything below is optional; the app runs without any of it.

```bash
# backend/.env  (gitignored -- never commit a key)
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-5.6-luna
DEEPGRAM_API_KEY=...
LINQ_API_KEY=...
MOCK_MODE=false        # only once Linq is real
```

Then `pytest -m live --live` — that hits OpenAI and does a real Deepgram round
trip (synthesize a sentence with Aura, transcribe it back with nova-3, assert
the words survived), which is what catches a wrong model name or a dead key.
Run `python scripts/smoke.py <deployed-url>` after every deploy.

## Next

1. Deepgram **streaming** over the Voice Agent socket. Batch transcription
   already works (`POST /voice/transcribe`, `audio_url` on a check-in), and
   `GET /voice/agent-config/{id}` returns the tuned Settings frame for it.
2. A real Linq send plus the inbound photo -> medication-list path.
3. Download and load the datasets (docs/DATA.md) so the MOCK badges disappear.
4. The NHAMCS under-triage model: triage-time features only, split by year,
   report AUC and calibration.
