# Issue: Integrate validation with Zod in `registerSchema`

**Description**  
Apply password rules to the registration schema and surface clear errors.

**Owner:** Member C

**Risks**

- Conflicts with existing validations.
- Ambiguous error messages.

**Acceptance criteria**

- Rejects passwords that don’t meet rules.
- Localized and useful messages.
- Blocks submit when strength < medium.

**Checklist**  
[ ] Updated Zod schema  
[ ] i18n error messages  
[ ] Submit blocked if strength < medium
