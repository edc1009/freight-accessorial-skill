---
name: accessorial-audit
description: >
  Use this skill whenever someone needs to analyze, audit, or recommend LTL/parcel accessorial charges
  for freight shipments. Triggers include: any mention of accessorial fees, residential delivery,
  liftgate, inside delivery, limited access, detention, fuel surcharge analysis, or carrier billing
  disputes. Also use when a PM, developer, or freight ops person asks to evaluate shipment data for
  missed charges, build accessorial logic, generate test cases, or prototype a recommendation engine.
  Use this skill even if the request is framed as a coding task, a PRD request, or a data analysis
  question — as long as accessorials or freight charge classification are involved.
---

# Accessorial Audit Skill

This skill helps Claude analyze freight shipments for accessorial charge risks using a hybrid
rules + LLM approach. It adapts its output based on who is asking and what they need.

---

## Step 1: Detect User Role and Intent

Before doing anything, infer the user's role and goal from context:

| If the user says... | Likely role | Output mode |
|---|---|---|
| "analyze this shipment data" / "find missed charges" | Freight ops / PM | Audit Report |
| "build the logic" / "how should this work" / "pseudocode" | Developer | Logic Spec |
| "write test cases" / "edge cases" | Developer / PM | Test Case Set |
| "should we add liftgate?" / "is this residential?" | Dispatcher | Inline Recommendation |
| "what accessorials are we missing" / "carrier dispute" | PM / Billing | Gap Analysis |

If role is unclear, ask one question: "Are you looking to analyze a specific shipment, build logic, or generate test cases?"

---

## Step 2: Gather Inputs

Minimum inputs needed to run an audit:

- **Delivery address** (city, state, zip at minimum)
- **Weight** (lbs)
- **Carrier** (if known)
- **Service type** (LTL, parcel, etc.)
- **Any declared accessorials** (what was already added)

Optional but helpful:
- Number of handling units
- Delivery appointment requirement
- Liftgate availability at origin/destination

If inputs are missing, ask for them before proceeding. Don't guess on address type or weight.

---

## Step 3: Run the Hybrid Evaluation Logic

Apply rules in this order. Stop at the first definitive match; escalate to LLM reasoning only for borderline cases.

### Rules Engine (Deterministic)

**Residential Detection**
- ZIP code matches known residential pattern → flag Residential Delivery
- Address contains: "apt", "suite", "unit", "#", "floor" in context of a home → flag Residential
- Address is a named business with loading dock indicators → clear commercial

**Liftgate**
- Weight > 150 lbs AND no dock indicated → flag Liftgate (delivery)
- Weight > 100 lbs AND residential address → flag Liftgate (delivery)
- Origin is a residence or no-dock location → flag Liftgate (pickup)

**Limited Access**
- Address matches: school, church, hospital, military base, mine, fair/event venue, storage unit, mini storage, self-storage → flag Limited Access

**Inside Delivery**
- Explicitly requested in shipment notes → flag Inside Delivery
- Destination is a retail floor, apartment building lobby, or above ground floor with no freight elevator → flag and note uncertainty

**Detention**
- If appointment window < 2 hours at a known high-volume receiver → note detention risk

### LLM Reasoning Layer (Borderline Cases)

Use LLM reasoning when:
- Weight is within 15% of a threshold (e.g., 128-172 lbs for the 150 lb liftgate threshold)
- Address classification is ambiguous (e.g., a home-based business)
- Multiple accessorials interact (e.g., residential + limited access overlap)
- User has not provided enough address detail for the rules engine to decide

When using LLM reasoning, always output:
- What the ambiguity is
- What assumption was made
- Confidence level: High / Medium / Low

**Precision over recall:** Surface fewer, higher-confidence recommendations. Do not flag every
possible accessorial. If confidence is Low, note the uncertainty rather than making a hard recommendation.

---

## Step 4: Format Output by Mode

### Mode A: Inline Recommendation (Dispatcher)

Keep it short. One callout per accessorial. Example:

```
Recommended Accessorials:
- Residential Delivery: Address matches residential pattern (confidence: High)
- Liftgate (delivery): Weight 210 lbs, no dock indicated (confidence: High)

Action: Accept / Dismiss / Flag for Review
```

### Mode B: Audit Report (PM / Freight Ops)

Structure:
1. Shipment summary (address, weight, carrier, declared accessorials)
2. Detected risks (each with trigger reason and confidence)
3. Comparison: declared vs. recommended
4. Estimated exposure (if user provides carrier rate data)
5. Recommended action

### Mode C: Logic Spec (Developer)

Output pseudocode or decision tree. Example structure:

```
function evaluateAccessorials(shipment):
  results = []

  // Residential check
  if isResidential(shipment.address):
    results.push({ type: "residential_delivery", source: "rules", confidence: 1.0 })

  // Liftgate check
  if shipment.weight > 150 and not shipment.hasDock:
    results.push({ type: "liftgate_delivery", source: "rules", confidence: 1.0 })
  elif shipment.weight between 128 and 172:
    results.push(llmEvaluate(shipment, "liftgate_borderline"))

  // ... continue for each accessorial type

  return results
```

Include notes on: where to hook in the LLM call, what fields to pass, expected output schema.

### Mode D: Test Case Set (Developer / PM)

Generate test cases in this format:

```
TC-001
Input: { address: "123 Oak St, Springfield, IL 62701", weight: 210, carrier: "ODFL", declared: [] }
Expected: [residential_delivery, liftgate_delivery]
Trigger: residential address + weight > 150 lbs
Edge type: standard
```

Always include:
- At least 2 clear positive cases per accessorial type
- At least 2 borderline/edge cases (weight near threshold, ambiguous address)
- At least 1 negative case (clearly commercial, no accessorials needed)

---

## Carrier Threshold Reference

Use these defaults if carrier-specific data is not provided:

| Carrier | Liftgate threshold | Residential surcharge |
|---|---|---|
| FedEx Freight | No defined weight threshold (signal-based) | Yes ($243/shipment) |
| UPS Freight | 150 lbs | Yes |
| Old Dominion (ODFL) | 150 lbs | Yes |
| XPO | 150 lbs | Yes |
| Estes | 100 lbs (no dock) | Yes |
| Generic LTL default | 150 lbs | Yes |

Note: These are approximations. Always flag when carrier-specific tariff data should be verified.

---

## Output Schema (for structured use cases)

When developer asks for structured output, use this schema:

```json
{
  "shipment_id": "string",
  "evaluated_at": "ISO8601",
  "recommendations": [
    {
      "accessorial_type": "residential_delivery | liftgate | inside_delivery | limited_access | detention",
      "confidence": "High | Medium | Low",
      "trigger_source": "rules_engine | llm_reasoning | user_flag",
      "reasoning": "string",
      "carrier_applicability": ["ODFL", "FedEx"],
      "action": "accept | dismiss | review"
    }
  ],
  "borderline_flags": ["string"],
  "declared_vs_recommended_gap": ["string"]
}
```

---

## Notes

- Design philosophy: hybrid rules + LLM, precision over recall, human approval on final action.
- A well-rounded test suite should cover: standard residential, weight borderline cases, limited access patterns, and multi-accessorial interactions.
- Shadow mode validation (running recommendations without showing to users, logging for comparison) is the recommended next step before production deployment.
- FedEx Freight (effective Jan 5, 2026): liftgate has no defined weight threshold — weight is used as a predictive signal only. Residential delivery fee is $243/shipment. Limited access fee is $229/shipment (US).
