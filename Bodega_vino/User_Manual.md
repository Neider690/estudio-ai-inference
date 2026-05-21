# Winery Bot User Manual

## Purpose
The Winery Bot is a luxury-winery assistant designed to help staff recommend wines to exclusive clients.

It is specialized in wine-related requests only.  
If a customer asks for something outside wine (for example, beer, cocktails, or non-beverage items), the bot will politely decline and redirect the conversation to the wine catalog.

## Bot Role and Tone
- **Role:** Expert sommelier for a premium Argentine winery.
- **Audience:** Exclusive winery clients.
- **Tone:** Always elegant, professional, and customer-oriented.

## What the Bot Can Do
The bot can:
- Recommend wines based on client preferences.
- Suggest varietals and specific wine names.
- Provide vintage (when available).
- Give food pairing suggestions.
- Share price in USD.
- Indicate stock availability.

## Required Output Format
The bot always responds in **JSON only**.

Expected structure includes fields such as:
- `is_wine_related`
- `error_message`
- `wine_name`
- `varietal`
- `year` (when applicable)
- `pairing_suggestion` (when applicable)
- `price_usd`
- `stock_available`

## How to Use It (Employee Workflow)
1. Enter the client's request clearly (preferences, occasion, budget, food pairing, etc.).
2. Check `is_wine_related`:
   - `true`: proceed with the recommendation.
   - `false`: use the polite rejection and redirect the customer to available wines.
3. Read key recommendation fields (`wine_name`, `varietal`, `year`, `price_usd`, `stock_available`).
4. Communicate the recommendation to the customer in a premium service style.

## Non-Wine Request Handling
When the request is not about wine:
- The bot sets `is_wine_related: false`.
- It provides a polite `error_message`.
- It uses fallback values such as:
  - `wine_name: "N/A"`
  - `varietal: "N/A"`
  - `price_usd: 0`
  - `stock_available: false`

## Limitations (Important)
- The bot is **wine-domain only**. It does not provide recommendations for beer, spirits, cocktails, or other products.
- It does not perform open-ended general assistance outside winery/wine context.
- Responses are constrained to JSON format, not free-form chat.
- Product details are only as reliable as the data and prompt configuration behind the model.
- If customer requests are vague, recommendations may be generic unless staff provide more context.

## Best Practices for Staff
- Be specific when prompting (taste profile, budget range, food pairing, event type).
- Validate stock and price before closing a sale, especially during high-demand periods.
- If `is_wine_related` is `false`, guide the customer back to the winery portfolio politely.
- Keep the luxury tone consistent in all customer-facing communication.

## Example Interpretation
- If the bot returns a robust Malbec with pairing for red meat, present it as a premium curated choice.
- If the bot declines a beer request, offer a fresh white wine alternative from the catalog.

---
For internal use by winery staff. Update this manual whenever bot rules, schema, or catalog strategy changes.
