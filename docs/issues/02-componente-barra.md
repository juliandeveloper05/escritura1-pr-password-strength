# Issue: Build `PasswordStrengthBar.tsx` component

**Description**  
Visual component that indicates password strength in real time as the user types.

**Owner:** Member B

**Risks**

- UX/responsive inconsistencies.
- Poorly calibrated entropy scoring.

**Acceptance criteria**

- Bar/labels update dynamically.
- Matches the defined rules.

**Checklist**  
[ ] Hook/utility for strength calculation  
[ ] States: Weak / Medium / Strong  
[ ] Accessibility (aria-live/labels)
