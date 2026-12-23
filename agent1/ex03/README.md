## Format Robustness

**Which candidate broke my format:**

Candidate 1 introduced a "Recruiter assessment:" label in the plain prose version, even though labels were not allowed. This showed that the system prompt needed more explicit constraints.

**How I handled the incomplete profile:**

I instructed the AI to write "Not provided" whenever information was missing, preserve the required structure, and never invent information. The verdict states that there is insufficient information to assess the candidate.

**How I adapted for the prose version:**

After my manager explained that Legal had flagged field labels in official HR documents, I changed the system prompt to require a single paragraph without labeled fields or bullet points while preserving the same information categories. I also explicitly instructed the AI to integrate the recruiter assessment naturally into the paragraph.


