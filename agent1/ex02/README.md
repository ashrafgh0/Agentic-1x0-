## First Card

**Difference Between USER_PROMPT_TEMPLATE and USER_PROMPT:**

Unlike USER_PROMPT in article.py, which contains fixed content, USER_PROMPT_TEMPLATE uses the {candidate_profile} placeholder to dynamically insert each candidate's information.
This allows a single reusable template to process multiple candidates while maintaining a consistent output format.

---
