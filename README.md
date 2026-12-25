# XSI-Ai paid Apify Insomnia collection

Importable Insomnia collection (export format 4) for the 22 public paid XSI-Ai Apify Actors. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

Public site: https://xsi-ai.com

Page: https://xsi-hq.github.io/paid-apify-insomnia/

Collection: https://xsi-hq.github.io/paid-apify-insomnia/xsi-ai-paid-apify.insomnia.json

## Import

1. In Insomnia, open Import, choose URL, and paste `https://xsi-hq.github.io/paid-apify-insomnia/xsi-ai-paid-apify.insomnia.json` (or import the downloaded file).
2. In the base environment, replace `YOUR_APIFY_TOKEN` in `APIFY_TOKEN` with your own Apify API token.
3. Send an Actor request. Each request is `POST https://api.apify.com/v2/acts/xsi~<slug>/run-sync-get-dataset-items?maxTotalChargeUsd=1&timeout=300` with the Actor public example input, and returns the dataset items.
4. Apify charges the run to the account that owns the token. `maxTotalChargeUsd=1` caps the charge of one run.

The same 22 Actors are described as OpenAPI 3.1 at https://xsi-hq.github.io/paid-apify-openapi/openapi.json, which Insomnia can also import from a URL.

## Actors

- pdf-to-markdown: https://apify.com/xsi/pdf-to-markdown
- sitemap-url-extractor: https://apify.com/xsi/sitemap-url-extractor
- ats-jobs-api: https://apify.com/xsi/ats-jobs-api
- tech-stack-detector: https://apify.com/xsi/tech-stack-detector
- domain-rdap-checker: https://apify.com/xsi/domain-rdap-checker
- website-brand-kit: https://apify.com/xsi/website-brand-kit
- saas-pricing-page-extractor: https://apify.com/xsi/saas-pricing-page-extractor
- official-company-registries: https://apify.com/xsi/official-company-registries
- agent-readiness-audit: https://apify.com/xsi/agent-readiness-audit
- web-bot-auth-identity-monitor: https://apify.com/xsi/web-bot-auth-identity-monitor
- mcp-remote-conformance-interop-qa: https://apify.com/xsi/mcp-remote-conformance-interop-qa
- erc8004-agent-registration-validator: https://apify.com/xsi/erc8004-agent-registration-validator
- agents-md-validator: https://apify.com/xsi/agents-md-validator
- agent-skills-discovery: https://apify.com/xsi/agent-skills-discovery
- mcp-server-card-validator: https://apify.com/xsi/mcp-server-card-validator
- oauth-protected-resource-validator: https://apify.com/xsi/oauth-protected-resource-validator
- c2pa-ai-disclosure-validator: https://apify.com/xsi/c2pa-ai-disclosure-validator
- x402-payment-requirements-verifier: https://apify.com/xsi/x402-payment-requirements-verifier
- agent-tool-schema-linter: https://apify.com/xsi/agent-tool-schema-linter
- mcp-tool-change-monitor: https://apify.com/xsi/mcp-tool-change-monitor
- openapi-spec-finder-diff: https://apify.com/xsi/openapi-spec-finder-diff
- federal-register-ecfr-for-agents: https://apify.com/xsi/federal-register-ecfr-for-agents

## License

MIT
