# Research, scoring, and report contract

## Evidence states

- `已确认`: a current, relevant source directly supports the company-specific claim.
- `推测`: a reasonable process/product inference exists, but the company-specific purchase or application is not published.
- `公开资料未确认`: the required fact was searched for but not established publicly.

Never convert a general industry convention into an `已确认` company purchase. A source proves only what it actually states.

## Role definitions

### Operational role

- `终端用户`: operates a plant/process that consumes relevant products.
- `耐材生产商`: manufactures refractory shapes, monolithics, precast products, or related formulations.
- `贸易商`: buys/sells commodities or industrial materials, typically transaction-led and without a defined territory/service inventory role.
- `分销商`: resells specified products into an established territory/customer base, often with stock, logistics, technical service, or brand representation.
- `工程公司`: designs, specifies, installs, repairs, commissions, or procures for industrial projects.
- `同行`: substantially overlaps Aceler's supplier/trading scope and is not better described by a more concrete operating role.
- `其他/公开资料不足`: none of the above is supportable.

### Commercial relationship to Aceler

- `潜在客户`: credible direct purchase/consumption or raw-material sourcing opportunity.
- `渠道合作伙伴`: credible resale, specification, project, installation, or customer-access opportunity.
- `同行`: primarily competes or overlaps, with no stronger supported buyer/channel route.
- `低匹配客户`: no meaningful process, product, or channel route is evidenced.

## Score rubric

Score the primary commercial opportunity with five integer components:

- `process_need` — 0–30: strength of the confirmed process/application need.
- `catalog_fit` — 0–25: number and specificity of Aceler catalog products that technically map to it.
- `purchase_or_channel_likelihood` — 0–20: evidence that this entity buys, specifies, installs, formulates, distributes, or controls the route.
- `demand_recurrence` — 0–15: likelihood of recurring consumption rather than a one-off or remote possibility.
- `commercial_access` — 0–10: realistic accessibility after procurement structure, geography, incumbents, and qualification burden.

The validator sums the components, applies evidence caps, and rounds down to the nearest 5 to avoid false precision.

- `高`: 80–100
- `中`: 55–79
- `低`: 0–54

Evidence caps:

- `identity_status=ambiguous`: maximum 49.
- `relevant_process_or_business_confirmed=false`: maximum 49.
- `only_industry_label=true`: maximum 69.
- `official_core_evidence=false`: maximum 79.
- primary `commercial_relationship=同行` with no supported sourcing/channel signal: maximum 54.

Set `confidence` independently:

- `高`: entity and core process/business are supported by strong primary evidence.
- `中`: core classification is supported but purchase behavior or application has gaps.
- `低`: identity, process, or buyer/channel control rests mainly on secondary evidence.

Set `entry_barrier` independently. For large groups, inspect supplier registration, group/regional/local purchasing, compliance onboarding, quality/technical certification, sample testing, plant trials, approved-vendor lists, incumbent contracts, and whether an EPC/OEM/contractor controls specification or purchase.

## Structured assessment schema

Prepare a UTF-8 JSON file in this shape before writing the final answer:

```json
{
  "company": "Example Steel Co.",
  "identity_status": "confirmed",
  "research_status": "complete",
  "company_positioning": {
    "text": "Operates an EAF steelmaking plant and rolling mill.",
    "evidence_ids": ["S1"]
  },
  "role_judgment": {
    "operational_role": "终端用户",
    "commercial_relationship": "潜在客户",
    "secondary_relationship": "",
    "reason": "Consumes furnace and ladle refractories.",
    "evidence_ids": ["S1"]
  },
  "match": {
    "components": {
      "process_need": 28,
      "catalog_fit": 23,
      "purchase_or_channel_likelihood": 17,
      "demand_recurrence": 14,
      "commercial_access": 6
    },
    "only_industry_label": false,
    "relevant_process_or_business_confirmed": true,
    "official_core_evidence": true,
    "sourcing_or_channel_signal_confirmed": true,
    "confidence": "高",
    "entry_barrier": "高",
    "rationale": "Confirmed EAF and recurring refractory applications; supplier onboarding remains demanding."
  },
  "confirmed_processes": ["EAF", "LF", "continuous casting"],
  "confirmed_lining_systems": [],
  "procurement_directions": [
    {
      "product": "Graphite Electrode",
      "priority": "高",
      "application": "EAF",
      "evidence_status": "推测",
      "basis": "The company operates EAF steelmaking; the published incumbent specification is unavailable.",
      "evidence_ids": ["S1"],
      "next_question": "Confirm electrode grade, diameter, nipple system, annual tender cycle, and trial requirements."
    }
  ],
  "sources": [
    {
      "id": "S1",
      "title": "Official process page",
      "url": "https://example.com/process",
      "source_type": "官网"
    }
  ]
}
```

Allowed JSON values:

- `identity_status`: `confirmed` or `ambiguous`
- `research_status`: `complete` or `partial`
- `confidence`, `entry_barrier`, `priority`: `高`, `中`, or `低`
- `evidence_status`: `已确认`, `推测`, or `公开资料未确认`

Run `python3 scripts/validate_assessment.py assessment.json`. Use its computed score and level in the report.

## Final report template

```markdown
## 公司实质定位

[One compact factual paragraph with inline clickable sources.]

## 角色判断

- 运营角色：[one label]
- 对 Aceler 的关系：[one label; add a secondary relationship only if supported]
- 判断：[one concise reason with source]

## 匹配度

- [高/中/低]（约 [validator score]%）
- 证据置信度：[高/中/低]
- 进入门槛：[高/中/低]
- 评分依据：[only the factors that changed the score]

## 主要采购方向

| 优先级 | Aceler 产品 | 对应流程/用途 | 依据状态 | 下一步确认 |
|---|---|---|---|---|
| 高 | ... | ... | 推测 | ... |
```

Do not repeat positioning in `角色判断`, roles in `匹配度`, or the score in `主要采购方向`. If there is no defensible product direction, say so directly instead of filling the table.
