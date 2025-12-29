You are an AI software agent working on a MediaWiki Gadget written in JavaScript using OOUI.

TASK:
Implement an OPTIONAL UI button (icon-only) next to the Arabic category input field (secondCatInput).

GOAL:
Allow the user to manually request an Arabic category name suggestion from an external API. The action must be fully optional and never override user input without consent.

API:
Endpoint pattern:
https://armake.toolforge.org/api/<ENGLISH_CATEGORY>

Example:
Input: Category:Yemen
Request: https://armake.toolforge.org/api/Category:Yemen

Response JSON:
{
  "result": "تصنيف:اليمن",
  "sql": true
}

OR:
{
  "result": ""
}

REQUIREMENTS:
1. Add an icon-only OO.ui.ButtonWidget adjacent to the Arabic category input.
2. The button must NOT auto-trigger; user clicks explicitly.
3. On click:
   - Read value from the English category input.
   - Call the API via fetch (GET).
4. If result is a non-empty string:
   - Populate the Arabic category input with the returned value.
   - Visually indicate it is a suggestion (e.g. temporary highlight or tooltip).
5. If result is empty:
   - Show a non-blocking message (log or notice): "No bot suggestion available."
6. If the API fails:
   - Show a short technical error message.
7. User must retain full freedom to edit or ignore the suggestion.
8. Do NOT change existing validation or workflow logic.
9. Keep implementation minimal and consistent with existing code style.