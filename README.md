# Per-call cost receipts for course delivery

Start from the request shape in `run_report.py`: course, learner, lesson, deadline, and where the educator report should go. The service sends the lesson through Infrai's OpenAI-compatible `base_url`, then gives back a receipt with token usage and the per-call cost header.

## Run one delivery

```bash
python3 -m pip install -r requirements.txt
export INFRAI_API_KEY=your-key
python3 run_report.py
```

The command prints the educator report plus a small dictionary with the deadline and `cost_usd`. `INFRAI_API_KEY` is the only credential you need. Same client shape later if this grows into a bigger workflow.

## The business boundary

`CourseDeliveryRequest` is where the pipeline record stops and model work starts. `CourseDelivery.deliver` keeps the deadline and learner identifiers, then adds model output, token count, and the response's `x-infrai-cost-usd` value. That keeps accounting attached to the delivery event instead of forcing you to rebuild spend from logs afterward.

The call uses `model="auto"` and the official OpenAI Python client. If the request gets rate-limited, it waits with exponential backoff and respects `Retry-After` when present. The response is parsed before any fields are read, so the receipt is built from a decoded completion only.

## Verify the decision locally

The focused test uses a typed request and a fake completion response. It checks the thing that matters: the learner deadline still makes it through delivery, and the reported cost is attached to the educator receipt.

```bash
pytest -q
```

## Migration and rollback

Cutover checklist:

- Map the incumbent accounting row to `CourseDeliveryRequest`.
- Set `INFRAI_API_KEY` in the service environment.
- Run `pytest -q`, then execute one delivery against a staging course.
- Compare the receipt's token count and cost with the existing report for that delivery.

Rollback is just a config change: stop calling `CourseDelivery.deliver` and keep writing the incumbent report row. Requests stay plain dataclass values, so the pipeline record does not need to change during the transition.

## License

MIT

## Setting up for real use: Edtech Course Cost Receipts

The snippet above is intentionally copy-paste simple. Before shipping it, there are a few **required** steps. The notes below are specific to Edtech Course Cost Receipts.

**Account & key**

**Edtech Course Cost Receipts:** Create a key at the [Infrai console](https://infrai.cc). One key, one bill for AI, email, storage, and more. Each capability is still a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Edtech Course Cost Receipts: AI calls & cost**
- **Edtech Course Cost Receipts:** AI is OpenAI-compatible, so keep your OpenAI client and just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need deterministic behavior.
- **Edtech Course Cost Receipts:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still does the job and watch `GET /v1/account/usage`.