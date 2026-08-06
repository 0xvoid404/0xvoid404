# Mohammadamin Asadi

**Web Application Security Researcher**

I assess web applications and APIs through manual, evidence-driven testing. My main focus is the point where identity, object ownership, and workflow state meet: authorization boundaries, authentication and session behavior, business-logic flaws, and parser or request-handling inconsistencies.

## Research focus

- Authorization design, IDOR, and broken object-level access control
- Authentication, session lifecycle, JWT, and account recovery flows
- Multi-step business workflows and state-transition abuse
- API behavior, parameter ambiguity, and parser differentials
- Injection classes including SQLi, NoSQLi, SSTI, and XSS
- Root-cause analysis and remediation-oriented reporting

## Selected research

### Authorization in device-ownership workflows
A sanitized case study on testing the relationship between **actor, object, and action** across registration, claiming, renewal, and account-to-device state changes.

### Chained request-processing flaws
A technical write-up from the Terraria Talent Challenge showing how duplicate JSON-key ambiguity, internal parameter construction, and verbose backend errors can combine into a complete authorization bypass.

### Exposed Git history
A reconstruction of deleted application data from a publicly exposed `.git` directory, with emphasis on object traversal, historical secrets, and deployment hygiene.

### Browser-context validation
A practical note on distinguishing harmless reflection from exploitable XSS by identifying the exact rendering context and browser interpretation.

## Testing approach

```text
Map trust boundaries
→ establish a valid baseline
→ compare accounts, roles, and states
→ mutate one variable at a time
→ preserve protocol evidence
→ explain impact, root cause, and remediation
```

I prefer controlled manual validation over scanner-led conclusions. Burp Suite Professional is my primary assessment environment, supported by browser developer tools, Linux utilities, and small scripts for response comparison and workflow analysis.

## Featured repository

### [security-writeups](https://github.com/0xvoid404/security-writeups)
Sanitized research case studies, selected challenge write-ups, testing methodology, and small defensive utilities.

## Current direction

Deepening application-security engineering skills in Python, JavaScript, source review, API security, and secure design review.

## Contact

- Email: [0xvoid404@gmail.com](mailto:0xvoid404@gmail.com)
- Location: Tehran, Iran

> All published material is based on authorized programs, controlled environments, or educational challenges. Sensitive and reusable details are removed.
> 
