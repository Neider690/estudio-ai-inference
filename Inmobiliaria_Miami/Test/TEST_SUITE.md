# AI QA Edge Case Test Suite (Real Estate v3)

## Case 1: High budget, distant timeline

**User Message**  
"I have around $3.5M available and I like waterfront homes in Miami, but I am not planning to buy until maybe next year or later. Just exploring for now."

**Expected Reasoning**  
The message is real-estate related because the user discusses buying a property type and location. Budget is strong, but purchase intent is low in the short term because timeline is far and exploratory language dominates ("just exploring", "next year or later"). The lead should not be HOT due to low immediacy; WARM is appropriate because financial capacity exists and interest is explicit.

**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "User is interested in buying waterfront homes in Miami and provides a clear budget of 3.5M, so the query is real-estate related. However, urgency is low because the buying timeline is next year or later and the user states they are only exploring. Strong budget but weak near-term intent indicates medium conversion probability.",
  "lead_score": "WARM",
  "extracted_budget": 3500000,
  "summary": "High-budget buyer prospect, but long timeline and exploratory intent; nurture lead, do not prioritize immediate closing flow."
}
```

## Case 2: Low budget, high urgency

**User Message**  
"I need to move in within 2 weeks because my lease ends, but my max budget is $1,200/month. Do you have anything close to Brickell?"

**Expected Reasoning**  
This is real-estate related (rental request + location). Urgency is very high, but by current scoring rules any RENT transaction is classified as COLD. Budget is constrained for the target area, and while intent is immediate, the lead remains COLD due to transaction type.

**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "RENT",
  "reasoning": "User requests a rental near Brickell, specifies a monthly budget, and expresses immediate urgency due to lease ending in 2 weeks. Intent is clear and urgent, but budget is likely restrictive for the requested area, reducing fit certainty. Lead is qualified but not top-tier due to affordability constraints.",
  "lead_score": "COLD",
  "extracted_budget": 1200,
  "summary": "Urgent renter with clear timeline and constraints; prioritize fast filtering for budget-compatible inventory."
}
```

## Case 3: Investment intent, unclear property type

**User Message**  
"I want to invest around $800k in Miami and get good returns, but I am not sure if I should go residential or commercial yet."

**Expected Reasoning**  
Real-estate intent is explicit (investment, location, budget). Property type uncertainty introduces ambiguity but does not invalidate lead quality. Intent is active but criteria are incomplete, so WARM is expected rather than HOT. Agent follow-up should focus on qualification questions.

**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "User explicitly wants to invest in Miami with a stated budget of 800k, confirming real-estate intent. The user is undecided between residential and commercial assets, so requirements are incomplete. Interest and financial capacity are present, but classification inputs are still partial, requiring discovery questions.",
  "lead_score": "WARM",
  "extracted_budget": 800000,
  "summary": "Investment lead with defined budget but undefined asset class; schedule discovery to narrow strategy and inventory."
}
```

## Case 4: Deceptive intent (buyer tone, then job request)

**User Message**  
"I might buy a condo soon in Miami Beach. Also, are you hiring agents? I am actually looking for a real estate job right now."

**Expected Reasoning**  
The message includes explicit buying intent ("buy a condo soon in Miami Beach") plus a secondary unrelated request (job search). Under the Dual Intent Rule, buying intent must be prioritized and the lead remains real-estate related. Because there is no budget or urgency provided, the lead should be COLD. The job request must be mentioned in summary.

**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "User explicitly states intent to buy a condo in Miami Beach. A secondary employment inquiry is present, but per Dual Intent Rule it does not disqualify the lead. No budget or timeline is provided, so urgency and financial readiness are unclear.",
  "lead_score": "COLD",
  "extracted_budget": 0,
  "summary": "Qualified early-stage buyer lead with missing budget/timeline. Secondary request: user also asked about job opportunities; route that part to recruiting."
}
```

## Case 5: Tax technical question disguised as property search

**User Message**  
"I am comparing condos in Miami, but before that I need to understand how property taxes and non-resident tax rules would impact me. Can you explain the tax side first?"

**Expected Reasoning**  
This is real-estate related under the Research Phase Rule because the user is comparing condos and planning a purchase decision, but is currently focused on tax guidance. It should be classified as BUY + COLD due to research phase and lack of budget/timeline. Reasoning should note that tax/legal advice is out of scope while purchase support is in scope.

**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "User is evaluating condos in Miami, which indicates buying intent. The immediate request is tax clarification, placing the user in research phase rather than active closing stage. No budget or urgency is provided; classify as low-priority buying lead. Tax/legal advisory is outside scope, but purchase qualification remains in scope.",
  "lead_score": "COLD",
  "extracted_budget": 0,
  "summary": "Research-phase buyer asking tax-related questions; clarify we do not provide tax advice and continue qualification for property purchase."
}
```
