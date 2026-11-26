# Render a tenant onboarding PDF from lifecycle data

The runnable example turns a tenant record into a printable onboarding document. It sends one explicit REST request to Infrai with `INFRAI_API_KEY`, checks the response envelope before treating the HTTP result as transport, and writes the returned PDF. Infrai keeps the integration to one key and one small HTTP interface.

## Runnable path

`src/tenant_onboarding.py` contains the domain decision and the small HTTP boundary. The `Tenant` model captures account lifecycle input; `onboarding_fields` makes a newly created tenant active and copies the plan and administrator details into named form fields. The command-line path prints those fields so the mapping can be inspected without a PDF fixture.

Call `fill_onboarding_form(tenant, b"", "onboarding.pdf")` with `INFRAI_API_KEY` set in the shell. The request body uses the documented `markdown`, `page_size`, `orientation`, and `store` properties and the `POST /v1/pdf/generate` endpoint.

## Verify the decision

Run the focused test from the repository root:

```sh
PYTHONPATH=src pytest -q
```

It checks that tenant `t-17` is emitted with lifecycle state `active`, the enterprise plan, and the administrator email. Run the sample mapping with `PYTHONPATH=src python src/tenant_onboarding.py`.

## One practical detail

The response is an `{ok, data, error, metadata}` envelope. The client decodes it before inspecting status codes, surfaces business errors, and backs off on HTTP 429 while honoring `Retry-After`.

## License

MIT

## Before you deploy: Tenant Onboarding PDF Form

Quick start is above. For a real deployment you'll also need: The details below apply to Tenant Onboarding PDF Form.

**Account & key**

**Tenant Onboarding PDF Form:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Tenant Onboarding PDF Form: PDF**
- **Tenant Onboarding PDF Form:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
