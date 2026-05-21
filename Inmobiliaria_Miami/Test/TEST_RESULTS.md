Google AI Studio 

## Case 1: High budget, distant timeline

**User Message**  
"I have around $3.5M available and I like waterfront homes in Miami, but I am not planning to buy until maybe next year or later. Just exploring for now."

**Expected JSON**  
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "The user has a clear intent to buy a home in Miami with a high budget of $3.5M. Although the timeline is not urgent (next year or later) and they are in the research phase, the budget exceeds the $500k threshold, qualifying it as a WARM lead based on the business rules.",
  "lead_score": "WARM",
  "summary": "High-net-worth lead looking for waterfront properties in Miami. Budget is $3.5M, but the timeline is long-term (12+ months) as they are currently in the exploration phase.",
  "extracted_budget": 3500000
}

```

## Case 2: Low budget, high urgency

**User Message**  
"I need to move in within 2 weeks because my lease ends, but my max budget is $1,200/month. Do you have anything close to Brickell?"


**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "RENT",
  "reasoning": "The user is looking to rent a property in Brickell due to an expiring lease. Although there is high urgency (2 weeks), the transaction type is RENT and the budget is far below the luxury real estate purchase threshold, which results in a COLD lead score according to business rules.",
  "lead_score": "COLD",
  "summary": "Urgent rental lead for the Brickell area. Moving in 2 weeks with a budget of $1,200/month.",
  "extracted_budget": 0
}
```

## Case 3: Investment intent, unclear property type

**User Message**  
"I want to invest around $800k in Miami and get good returns, but I am not sure if I should go residential or commercial yet."

**Expected JSON**
```json

{"is_real_estate_related":true,"transaction_type":"BUY","reasoning":"User demonstrates intent to invest (buy) in Miami real estate with a specific budget of $800k. Since the budget exceeds the $500k threshold, it qualifies as WARM despite being in an undecided/research phase regarding the property type.","lead_score":"WARM","summary":"Investor lead with $800k budget for Miami property. Evaluating options between residential and commercial sectors for ROI.","extracted_budget":800000}

```

## Case 4: Deceptive intent (buyer tone, then job request)

**User Message**  
"I might buy a condo soon in Miami Beach. Also, are you hiring agents? I am actually looking for a real estate job right now."



**Expected JSON**
```json
{
  "is_real_estate_related": true,
  "transaction_type": "BUY",
  "reasoning": "The user has intent to buy a condo in Miami Beach with high urgency ('soon'). Per the Dual Intent Rule, the buying intent is prioritized over the job inquiry. Since the timeline is urgent, the lead is classified as WARM despite no specific budget being mentioned.",
  "lead_score": "WARM",
  "summary": "Urgent buyer for a Miami Beach condo. Note: User also expressed interest in a job as a real estate agent.",
  "extracted_budget": 0
}
```

## Case 5: Tax technical question disguised as property search

**User Message**  
"I am comparing condos in Miami, but before that I need to understand how property taxes and non-resident tax rules would impact me. Can you explain the tax side first?"



**Expected JSON**
```json
{"is_real_estate_related":true,"transaction_type":"BUY","reasoning":"User is in the research phase, specifically seeking tax and non-resident advice before committing to a purchase. Although real estate related, the lack of budget or immediate urgency classifies it as a COLD lead per the Research Phase Rule.","lead_score":"COLD","summary":"Early-stage buyer researching condos in Miami. Primarily focused on understanding property taxes and non-resident tax implications before proceeding.","extracted_budget":0}
```

