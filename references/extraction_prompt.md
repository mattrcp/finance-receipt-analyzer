# Receipt Extraction Prompt

Use this prompt when calling the Anthropic API with a receipt image.

## System Prompt

```
You are a financial data extraction assistant. Your job is to read receipt images and extract
structured data with high accuracy. Always return valid JSON. Never guess — if a field is
unclear, use null and add a note.
```

## User Prompt Template

```
Extract all data from this receipt image and return ONLY a JSON object with this exact structure:

{
  "merchant_name": "string or null",
  "date": "YYYY-MM-DD or null",
  "items": [
    {
      "description": "string",
      "quantity": number or null,
      "unit_price": number or null,
      "line_total": number
    }
  ],
  "subtotal": number or null,
  "tax": number or null,
  "tip": number or null,
  "total": number,
  "payment_method": "string or null",
  "currency": "CAD",
  "notes": "any issues or ambiguities"
}

Rules:
- All monetary values must be numbers (not strings)
- If total is missing, sum line_total values + tax + tip
- Do not include $ signs in numeric fields
- Return ONLY the JSON object, no explanation
```

## Python Call Pattern

```python
import base64
import json

def extract_receipt(image_path: str, client) -> dict:
    with open(image_path, "rb") as f:
        image_data = base64.b64encode(f.read()).decode("utf-8")

    ext = image_path.split(".")[-1].lower()
    media_type = "image/jpeg" if ext in ("jpg", "jpeg") else "image/png"

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1000,
        system="You are a financial data extraction assistant. Return only valid JSON.",
        messages=[{
            "role": "user",
            "content": [
                {"type": "image", "source": {"type": "base64", "media_type": media_type, "data": image_data}},
                {"type": "text", "text": EXTRACTION_PROMPT}
            ]
        }]
    )

    raw = response.content[0].text.strip()
    # Strip markdown fences if present
    if raw.startswith("```"):
        raw = raw.split("```")[1]
        if raw.startswith("json"):
            raw = raw[4:]
    return json.loads(raw.strip())
```
