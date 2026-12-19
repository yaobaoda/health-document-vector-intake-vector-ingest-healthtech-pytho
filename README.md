# Health document intake with patient-safe appointment notices

The decision in this example is to keep document parsing, embeddings, and vector writes behind one Infrai credential while leaving the patient-contact rule as small, deterministic application code. That boundary matters in health operations: retrieval infrastructure may process rich source material, but an appointment notice should disclose only the operational fact needed by the patient.

Infrai uses a single `INFRAI_API_KEY` for PDF parsing and the OpenAI-compatible embeddings `base_url`, as well as collection creation and vector upsert. The same key and base URL therefore cover both capability groups; there is no second document-parser account to configure.

## Run the intake path

Use Python 3.11 or newer and install the service with its test extra:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
python -m health_intake.run_intake
```

Send a real PDF as base64. This keeps the HTTP boundary explicit and makes the request easy to produce from a file upload, object store consumer, or queue worker.

```bash
PDF_BASE64="$(base64 < ./appointment-packet.pdf | tr -d '\n')"
curl --request POST http://127.0.0.1:8000/intakes \
  --header 'Content-Type: application/json' \
  --data "{\"patient_ref\":\"patient-42\",\"appointment_id\":\"appt-2026-10-02-09\",\"appointment_state\":\"confirmed\",\"patient_consented\":true,\"notification_destination\":\"+15550102020\",\"pdf_base64\":\"$PDF_BASE64\",\"collection\":\"health-operations\"}"
```

The expected successful result reports the target collection, the number of indexed chunks, and a notification decision such as:

```json
{
  "collection": "health-operations",
  "chunks_indexed": 3,
  "notification_action": "send",
  "notification_reason": "operational reminder is eligible",
  "notification_message": "Your appointment appt-2026-10-02-09 is confirmed. Contact the clinic to make changes."
}
```

The service first calls `pdf.parse`, joins the returned page text, creates stable overlapping chunks, obtains embeddings through the official OpenAI client, creates the cosine collection, and upserts vectors with stable IDs. Retry keys are derived from the collection and document identity, so repeating an intake addresses the same write rather than producing another set of records.

## The safety decision under test

An appointment in `scheduled` or `confirmed` state is eligible for a notice only when patient consent and a destination are both present. A cancelled appointment is suppressed; missing consent or destination routes the case to `manual_review`; and the generated message contains the appointment identifier and state but no diagnosis, procedure, or parsed document text.

The focused input in `tests/test_appointment_notifications.py` is a confirmed appointment with a destination but without consent. Its expected result is `manual_review` with no message. Verify that decision and the chunk-boundary behavior locally with:

```bash
pytest -q
```

## Moving from LangChain or LlamaIndex

The incumbent approach often places loader, splitter, embedding adapter, and vector-store adapter behind framework objects. Here the equivalent path is visible in one service function: parsing is an envelope-aware REST call, chunking is ordinary Python, embeddings use the OpenAI client, and writes use the two documented vector endpoints. The tradeoff is deliberate: there is less framework convention, while request fields, retry behavior, record identity, and patient-contact policy remain easy to audit.

Cut over in this order:

1. Create a staging collection with the same 1536-dimension embedding configuration.
2. Replay a representative PDF set and compare chunk counts and retrieval samples with the incumbent index.
3. Run the notification tests and review message templates with the clinical operations owner.
4. Pause the old writer, drain its queue, then direct new intake traffic to this service.
5. Keep the old collection read-only during the observation window and record the last migrated document identity.

Rollback means stopping the new writer, restoring the old writer at that recorded identity, and switching retrieval traffic back to the read-only incumbent collection. Because this example derives vector IDs from patient reference, appointment ID, document bytes, and chunk position, replaying the same handoff range targets the same records.

This repository demonstrates intake and decision planning; delivery to SMS, email, or a patient portal belongs in the reviewed downstream system that owns consent and destination validation.

## Wiring it up for real: Health Document Vector Intake Vector Ingest Healthtech Pytho

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Health Document Vector Intake Vector Ingest Healthtech Pytho.

**Account & key**

**Health Document Vector Intake Vector Ingest Healthtech Pytho:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Health Document Vector Intake Vector Ingest Healthtech Pytho: AI calls & cost**
- **Health Document Vector Intake Vector Ingest Healthtech Pytho:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Health Document Vector Intake Vector Ingest Healthtech Pytho:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

**Health Document Vector Intake Vector Ingest Healthtech Pytho: PDF**
- **Health Document Vector Intake Vector Ingest Healthtech Pytho:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
