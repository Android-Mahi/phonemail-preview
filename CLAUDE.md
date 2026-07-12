# Phone Mail — Project Instructions

## Product Overview

Phone Mail is a phone-number-based digital inbox for transactional and important customer documents.

Every user receives a Phone Mail address using their mobile number:

mobilenumber@phonemail.com

Businesses can send invoices, receipts, warranties, account statements, hospital reports, insurance records, vehicle-service records, subscription receipts, and similar documents using the customer's existing phone number.

Phone Mail is not positioned as a replacement for Gmail or personal email.

Its main purpose is to provide a persistent, secure, searchable inbox for important customer records.

## Core Product Benefits

1. Customers do not need to remember or share a separate email address.
2. Important documents remain available in one persistent inbox.
3. Records are less likely to be lost than WhatsApp messages, SMS, paper receipts, or temporary links.
4. Documents can be organised and retrieved easily.
5. Inbox access is secured through mobile-number verification.
6. The experience should feel reliable like modern email, but simpler for everyday users.

---

# Critical Editing Rule

The latest approved implementation is the master design.

Every requested change must be treated as a targeted patch.

When the user requests one change:

- Modify only the explicitly requested component or behaviour.
- Preserve every other approved element exactly.
- Do not redesign surrounding components.
- Do not add new sections, text, illustrations, icons, badges, gradients, decorations, or features.
- Do not "improve" unrelated areas.
- Do not interpret a targeted edit as permission to regenerate the page.

Before making a change, state internally:

1. What exact element is allowed to change?
2. What must remain untouched?
3. What is the smallest code diff that satisfies the request?

Use the smallest possible diff.

---

# Mandatory Change Workflow

For every UI change:

1. Read the current implementation.
2. Identify the exact affected HTML, CSS, or JavaScript.
3. Make the smallest targeted change.
4. Review the git diff.
5. Confirm no unrelated lines changed.
6. Run the page.
7. Validate desktop and mobile behaviour.
8. Provide a short change summary.

Never rewrite the entire file for a small request.

Never create a new HTML file for every iteration.

Continue editing the same source file unless explicitly asked to create a version.

---

# Brand Rules

## Product Name

Always write the product name as:

Phone Mail

Do not write:

- PhoneMail
- Phone mail
- Phone-Mail

The HTML wordmark may visually place the words close together, but accessible text must say "Phone Mail".

## Approved Logo

Use the exact logo file stored at:

assets/phonemail-final-logo.png

The approved logo contains:

- Dark-charcoal phone outline
- Google Blue 500 envelope block
- Original white envelope illustration

Never:

- Redraw the logo
- Generate a similar logo
- Change its proportions
- Change the mail illustration
- Simplify it
- Recolour it
- Add a card behind it
- Add shadows or effects
- Put a second duplicate logo elsewhere

Use the real asset directly.

## Approved Brand Colour

Primary blue:

#4285F4

RGB:

66, 133, 244

Recommended supporting tokens:

- Primary: #4285F4
- Primary hover: #3367D6
- Primary pressed: #2A56C6
- Primary light: #E8F0FE
- Primary focus ring: rgba(66, 133, 244, 0.16)
- Dark charcoal: #202124
- Primary text: #111827
- Secondary text: #667085
- Border: #E6EAF0
- Background: #FBFCFE
- Surface: #FFFFFF
- Error: #C93636

Do not introduce indigo, violet, orange, or cyan as the primary brand colour unless explicitly requested.

## Typography

Approved brand font:

Cormorant Garamond

Use Cormorant Garamond for:

- Phone Mail wordmark
- Major display headings, where appropriate

Use Inter or the operating system sans-serif font for:

- Forms
- Labels
- Buttons
- Helper text
- Validation messages
- Functional UI

Do not use Cormorant Garamond for small functional controls because readability is more important.

---

# Approved Login Experience

The login screen is intentionally simple.

It should contain:

- One approved Phone Mail logo at the top-left
- A concise headline
- One short supporting sentence
- A mobile-number input
- Helper text about the OTP
- A primary action button
- A subtle phone-verification security message
- Terms and Privacy text, if already present

## Mobile Number Input

- Accept digits only.
- Maximum length: 10 digits.
- Do not show a separate country-code selector.
- Do not show a +91 pill or dropdown.
- The default demo assumes an Indian 10-digit number internally.
- Keep the field large and easy to use.

## Primary Button Behaviour

- The button must be disabled initially.
- It must remain disabled for 0–9 digits.
- It must become enabled only when exactly 10 valid digits have been entered.
- If the number becomes shorter than 10 digits, disable the button again.
- Non-numeric characters must be removed.
- Do not enable the button using only CSS; the HTML disabled state and JavaScript state must remain synchronized.

## OTP Flow

Preserve the existing OTP flow and functionality unless the user explicitly requests a change.

---

# Elements That Were Explicitly Rejected

Do not reintroduce any of these unless explicitly requested:

- Heavy violet background panels
- Orange primary theme
- Indigo primary theme
- Separate +91 selector or country-code pill
- Business portal section
- "For businesses" divider
- Repeated trust badges
- Feature lists under the login button
- Duplicate logos
- Decorative dot after the wordmark
- Large rectangular logo image with white card background
- Generic feature cards
- Samsung invoice, Sony warranty, or HDFC statement text cards
- Extra document lists
- Extra marketing sections
- Extra security blocks
- Unrequested illustrations
- Extra navigation
- Social-login buttons
- Password input
- Gmail-replacement messaging

---

# Layout and UX Principles

- Prioritise the mobile-number input and primary action.
- Functional elements must not feel visually smaller than marketing content.
- Use generous touch targets.
- Maintain strong contrast.
- Keep the interface calm and lightweight.
- Avoid unnecessary text.
- Preserve clear visual hierarchy.
- Do not sacrifice usability for decorative branding.
- Keep responsive behaviour for desktop and mobile.
- Respect prefers-reduced-motion.
- Use semantic HTML and accessible labels.

---

# Visual Baseline

Use this image as the visual master reference:

references/approved-login-design.png

When performing a targeted edit, compare the page against this baseline.

Only the requested difference should be visible.

Everything else should remain visually consistent.

---

# Definition of Done

A task is complete only when:

- The requested change works.
- No unrelated UI changed.
- The approved logo remains exact.
- The brand colour remains #4285F4.
- Desktop layout works.
- Mobile layout works.
- Keyboard navigation works.
- Focus styling is visible.
- Existing functionality remains intact.
- The git diff contains only the expected change.
