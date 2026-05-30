## 2024-05-24 - Added visual required indicators
**Learning:** Gradio UI forms can easily lack visual required indicators, causing frustration when Pydantic backends enforce missing field validations later on submission.
**Action:** When building or updating Gradio applications, always add `info="Required"` to `gr.Textbox`, `gr.Dropdown` and other inputs corresponding to mandatory fields in underlying Pydantic schemas.

## 2024-05-30 - Gradio Textbox Enter Key Navigation
**Learning:** In Gradio, `.click()` bindings on buttons do not automatically capture the "Enter" key press inside nearby `gr.Textbox` widgets. This causes poor keyboard accessibility for search and lookup forms, forcing users to Tab over to the button or use a mouse.
**Action:** When building search, lookup, or ID-based forms with `gr.Textbox`, explicitly wire up the `.submit()` method of the textbox to the same handler and inputs/outputs as the button's `.click()` method to ensure smooth keyboard-only workflows.
