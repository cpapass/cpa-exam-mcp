# CPAPass Uniform CPA Exam MCP Server

A free, public, read-only **Streamable HTTP Model Context Protocol (MCP) server** for the **Uniform CPA Examination**, operated by [CPAPass](https://www.cpapass.ai).

Connect Claude, ChatGPT, Cursor, Windsurf, or any MCP-compatible AI client directly to verified **2027 AICPA Blueprints**, **2027 testing windows & Prometric blackout dates**, **50 U.S. state + UK/International CPA requirements**, and **30 original source-reviewed CPA practice MCQs** — with zero authentication required.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://www.cpapass.ai/api/mcp`
- **Protocol Version**: `2025-03-26` (JSON-RPC 2.0, single & batch requests, CORS enabled)
- **Authentication**: None (public, read-only)
- **LLM Discovery**: [`llms.txt`](https://www.cpapass.ai/llms.txt) · [`llms-full.txt`](https://www.cpapass.ai/llms-full.txt) · [Structured FAQs API](https://www.cpapass.ai/api/faqs)

---

## Quick Connect

### Claude Desktop / Cursor / Windsurf (Remote Streamable HTTP)

```json
{
  "mcpServers": {
    "cpapass-cpa-exam": {
      "url": "https://www.cpapass.ai/api/mcp"
    }
  }
}
```

### Verify with `curl`

```bash
# 1. Server discovery card
curl -s https://www.cpapass.ai/api/mcp | jq .

# 2. Initialize MCP session
curl -s -X POST https://www.cpapass.ai/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","clientInfo":{"name":"curl","version":"1.0"},"capabilities":{}}}'

# 3. Query 2027 CPA testing windows
curl -s -X POST https://www.cpapass.ai/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_cpa_testing_windows_2027","arguments":{}}}'
```

---

## Available Tools (4)

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `get_cpa_blueprint_2027` | Returns 2027 AICPA Blueprint content area weights, 2026 Q1–Q3 AICPA pass rates, verified CPAPass study inventory, and official AICPA links. | `section` (`FAR`, `AUD`, `REG`, `BAR`, `ISC`, `TCP`, or `ALL`) |
| `get_cpa_testing_windows_2027` | Returns 2027 Core H1 cutoffs, the July 1–11 Prometric/AICPA blackout, Core H2 windows, quarterly Discipline windows, and NASBA 45-day/5-day booking rules. | `section` (optional) |
| `get_state_cpa_requirements` | Returns education, experience, ethics, and fee requirements for all 50 U.S. jurisdictions plus the UK / International Washington State pathway (US$3,142.36 first-attempt 4-section total; US$761.59 retake). | `jurisdiction` (e.g. `"California"`, `"TX"`, `"NY"`, `"UK"`) |
| `get_sample_cpa_question` | Returns an original, source-reviewed CPA Exam practice MCQ with full rationale and explanation across FAR, AUD, REG, BAR, ISC, or TCP. | `section`, `index` (optional) |

---

## Available Resources (4)

| URI | Content |
| --- | --- |
| `cpapass://overview` | CPAPass platform overview, verified inventory (20,000+ MCQs, 900+ TBS, 600+ videos), and CPA Exam coverage |
| `cpapass://2027-testing-windows` | Complete 2027 CPA Exam testing windows, score release cutoffs, and blackout schedule |
| `cpapass://2026-pass-rates` | Official AICPA 2026 Q1–Q3 pass rates across all six CPA Exam sections |
| `cpapass://uk-cpa-guide` | UK & International candidate guide for sitting the U.S. CPA Exam in London/UK via Washington State |

---

## Official Sources & Links

- Website: [https://www.cpapass.ai](https://www.cpapass.ai)
- Practice Question Bank: [https://www.cpapass.ai/cpa-practice-questions](https://www.cpapass.ai/cpa-practice-questions)
- Choosing a CPA Discipline (BAR vs. ISC vs. TCP): [https://www.cpapass.ai/choosing-a-cpa-discipline](https://www.cpapass.ai/choosing-a-cpa-discipline)
- CPA Exam Schedule & 2027 Testing Windows: [https://www.cpapass.ai/cpa-exam-schedule](https://www.cpapass.ai/cpa-exam-schedule)
- CPA Exam in the UK Guide: [https://www.cpapass.ai/cpa-exam-uk](https://www.cpapass.ai/cpa-exam-uk)
- Support: support@cpapass.ai

## Free Printable CPA Formula & Quick-Reference PDFs (No Sign-Up)

Download any 4-page Letter desk reference PDF directly from CPAPass:

- **FAR (Core):** [CPA FAR Formula & Accounting Rules Cheat Sheet (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-far-formula-sheet.pdf) · [FAR Section Guide](https://www.cpapass.ai/sections/far)
- **AUD (Core):** [CPA AUD Standards, Risk & Audit Reports Quick Reference (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-aud-quick-reference.pdf) · [AUD Section Guide](https://www.cpapass.ai/sections/aud)
- **REG (Core):** [CPA REG Tax Rules, Basis & Business Law Quick Reference (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-reg-tax-quick-reference.pdf) · [REG Section Guide](https://www.cpapass.ai/sections/reg)
- **BAR (Discipline):** [CPA BAR Financial Analysis & Cost Accounting Formula Sheet (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-bar-formula-sheet.pdf) · [BAR Section Guide](https://www.cpapass.ai/sections/bar)
- **ISC (Discipline):** [CPA ISC SOC Reports, COSO & IT Controls Quick Reference (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-isc-quick-reference.pdf) · [ISC Section Guide](https://www.cpapass.ai/sections/isc)
- **TCP (Discipline):** [CPA TCP Tax Planning, Basis & Entity Quick Reference (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-tcp-tax-planning-sheet.pdf) · [TCP Section Guide](https://www.cpapass.ai/sections/tcp)

## License

MIT License — see [LICENSE](./LICENSE).
