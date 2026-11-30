# Bug Bounty & AI Security Research Log

This page tracks my ongoing learning in authorized web security and AI security testing. I only test assets that I own, intentionally vulnerable training environments, or targets explicitly included in a bug bounty program's current scope. I follow the program's rules, stop if testing could affect other users or service availability, and avoid collecting sensitive data.

## Current web security practice

I am learning to assess API and GraphQL applications, authorization boundaries, session handling, and safe handling of user-controlled input. My workflow includes reviewing browser-captured traffic and organizing observations with small scripts, then validating findings only with accounts and data I am authorized to use.

I use a focused, time-boxed approach for each in-scope target: define the permitted scope and test plan, record what areas I reviewed, and stop or move on when the time box ends. I do not publish private target details, live endpoint paths, traffic captures, parser scripts, credentials, or other information that could enable testing outside the authorized program.

## AI and agent security learning

Areas I plan to study in authorized programs and controlled environments include:

- Indirect prompt-injection risks and safe handling of untrusted content
- MCP and agent tool-use authorization boundaries
- Retrieval-augmented generation (RAG) privacy and tenant isolation
- Authentication and authorization issues in AI-enabled applications

Potential programs to review include Mozilla 0DIN, OpenAI, Google, Microsoft, and HackerOne-hosted AI security programs. Program availability, eligibility, scope, and rules can change; I will verify the current official program policy before any testing. Listing a program here does not imply participation, authorization, or affiliation.

## Responsible testing checklist

- Confirm written authorization and the exact in-scope assets before testing.
- Use test accounts and synthetic data; do not access, retain, or disclose other users' information.
- Avoid destructive actions, persistence, denial-of-service testing, and tests that could disrupt production unless the program explicitly permits them.
- Follow reporting and disclosure requirements, and share findings privately through the program's approved channel.
- Keep research notes free of secrets, sensitive request/response data, and details that would facilitate misuse.

This is a record of personal learning and planned research, not a claim of professional security-testing experience or endorsement of unauthorized activity.
