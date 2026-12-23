## Format Tests

**Format A — Labeled fields:**
System prompt used:

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Result:

PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor's degree in Business Administration.

STRENGTHS: She demonstrates strong conflict resolution skills, proficiency in CRM tools, and fluency in English.

WATCH OUT: No information is provided about measurable achievements in previous roles.

**Format B — Bullet list:**
System prompt used:

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:

- Sophie Bernard has 3 years of experience as a customer support manager.
- Her key strengths include conflict resolution, CRM tools, and fluent English.
- She holds a Bachelor's degree in Business Administration.
- Her team size and measurable professional achievements are not specified.

**Format C — One-line verdict:**
System prompt used:

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:

SHORTLIST: Sophie has relevant management experience, strong customer support skills, and a solid educational background.

**My recommendation to the hiring committee:**

I recommend Format A because its fixed field names make candidate summaries easier for ATS software to parse and compare. 
Format B lacks fixed labels, while Format C provides too little detail for a comprehensive candidate assessment.

---
