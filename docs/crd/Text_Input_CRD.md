---
id: text-input
name: Text Input
version: 0.1.0
format: 2
lifecycle: requested
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-29
---

# CRD: Text Input

---

# 1 · Requirements

## Purpose

Lets someone enter or correct one short piece of text, and tells them clearly when it needs fixing. Reusable anywhere; decisions are tested against creating and managing an account.

## Scope

**In scope:** single-line text such as names, emails, phone numbers, web addresses, postcodes and verification codes, on web.

**Out of scope:**

None of these components exist yet.

* Passwords: Password input. It adds a show/hide button with its own label, states and announcement, plus rules only passwords need
* Searching: Search input
* Long or multi-line text: Text area
* Amounts and quantities: Number input
* Dates: Date input

## Anatomy

* **Label**: names the field
* **Optional marker** (optional): follows the label's text
* **Help text** (optional): a hint, example or limit
* **Error message** (only in error): made of the **error icon**, the visually hidden **error prefix** and the **error text**
* **Box**: the area someone types in
* **Value**: the text inside the box

## Functional requirements

* F1: The label is always present.
* F2: The parts stack in this order: label, help text, error message, box.
* F3: Help text stays visible when the error message shows.
* F4: The optional marker shows on optional fields only.
* F5: A read-only field never shows the optional marker.
* F6: The input type is one of text, email, phone, web address or digits, and sets the on-screen keyboard.
* F7: The digits type keeps the value as text, so leading zeros survive.
* F8: Every editable field states its autofill purpose: a standard HTML `autocomplete` value, or "none".
* F9: The autofill purpose is set separately from the input type.
* F10: A missing autofill purpose on an editable field warns the developer during build and shows nothing to the user.
* F11: Text input never blocks, cuts off or changes a value that is typed, pasted or autofilled.
* F12: The product decides whether a value is valid and supplies the error text; Text input shows the result.
* F13: The box fills its container by default.
* F14: A short width option narrows the box only; the label, help text and error message keep the full width.
* F15: The short box is never wider than its container.
* F16: The short box grows with text size, so the value it was sized for still fits when text is enlarged.
* F17: A read-only value can be selected and copied but not changed.
* F18: A read-only field never shows an error.
* F19: The label, help text and error message wrap onto new lines and are never cut off.

## States

* S1: Resting: the box is empty and not in use.
* S2: Hover: the box responds to the pointer.
* S3: Focus: the box shows the focus border.
* S4: Filled: the box shows the value.
* S5: Error: the error message shows, and the box takes the error border: the error colour, and thicker than at rest.
* S6: The error border is drawn inwards, so the box doesn't change size.
* S7: Error and focus: the box shows the same focus border as S3, and the error message stays.
* S8: Read-only: the box looks different from an editable one.
* S9: Autofilled: the box's background shows the system's own subtle tint in place of the browser's.
* S10: Autofilled and error: the box shows the tint and the error border.
* S11: Autofilled and focus: the box shows the tint and the same focus border as S3.

## Behaviour

* B1: A field shows no error before the form is first submitted.
* B2: After a failed submit, a field in error is checked again each time focus leaves it.
* B3: The error message stays while someone types, and changes or clears only when the field is checked again.
* B4: When focus leaves a field that is still wrong, the error border returns.
* B5: When a click or tap moves focus away, any change to the error message waits until that click or tap has finished.
* B6: A value longer than the box scrolls inside it.
* B7: Nothing in Text input animates.

## Content

* C1: The optional marker reads "(optional)".
* C2: The error prefix reads "Error:".

## Accessibility

* A1: On focus, a screen reader reads the help text before the error message.
* A2: The error prefix is read before the error text.
* A3: The error icon is hidden from assistive technology.
* A4: An error message that appears or changes when a field is checked again is announced politely.
* A5: That announcement names the field first, e.g. "Email address, error: …".
* A6: Nothing is announced when an error clears.
* A7: Text input does not announce errors caused by a submit; the form moves focus to the first field in error.
* A8: A read-only box can receive focus.
* A9: A required box is exposed to assistive technology as required, because nothing visible on the field says so.

## Integration

**Composition rules:**

* I1: The label, help text, error message and box are internal parts, shared with Password input rather than copied.
* I2: The internal parts are not available on their own in the library.

**Children:** none.

**Used in:** no components yet.

## Ruled out

* Leading icon: decorative, and the label already identifies the field
* Prefix or suffix text: no account field needs a unit or fixed text
* Clear button: a second control to focus and label, with little benefit in a form
* Character counter: no account field has a limit people are likely to reach
* Show/hide password as an option: every rule would need an exception, for a button most fields never use
* Disabled state: the submit button should prevent double submission, not the fields
* Success state: noisy on every field, and a valid format can be mistaken for a correct answer
* Loading state: checks such as "is this email taken?" run on submit and return as an error
* Pressed state: pressing a field goes straight to focus
* Placeholder: it disappears on typing and can look like an answer; examples go in the help text
* A second size: no dense screen needs one yet
* Several fixed widths: one short width covers the known cases
* Error below the box, as Material, Carbon and Atlassian do: autofill suggestions and on-screen keyboards can cover it
* Stopping at a character limit: pasted and autofilled values would be cut without warning

## Open questions

None.

## Notes

* Browsers trim spaces from the ends of email and web address values themselves, so F11 needs checking for those two types.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-29: Password input is a separate component built from the same internal parts (I1), so the two can't drift. Precedent: GOV.UK's Password input is built on its text input.
* 2026-12-29: Help text and error message sit above the box (F2), so they're read before typing and stay in view.
* 2026-12-29: Help text stays alongside the error (F3), because the hint often explains the fix.
* 2026-12-29: Error and focus uses the normal focus border (S7), because the error message stays visible above the box. Revisit if F2 changes.
* 2026-12-29: The error message carries an icon and a hidden prefix, so it never relies on colour or sight alone.
* 2026-12-29: Fields are first checked on submit (B1), so nobody is interrupted mid-form.
* 2026-12-29: Error changes wait for the click to finish (B5), because a form that moves mid-click can make someone miss the submit button.
* 2026-12-29: Autofilled boxes keep a tint (S9), so people can spot and check what the browser entered.
* 2026-12-29: The tint is a background and errors are a border (S10), so both can show at once.
* 2026-12-29: The error border is thicker as well as coloured (S5), so it doesn't rely on colour alone.
* 2026-12-29: The autofill purpose must be stated (F8), because a forgotten one goes unnoticed until the wrong value is filled in.
* 2026-12-29: The box gets its own Component token set, shared later with Password input, because it has many states. The label, help text and error message use Semantic tokens.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* For one short piece of text that people know or can look up.
* Read-only: when a fixed value sits among fields that can be edited, such as an email above an editable name.

**When not to use:**

* For a password, use Password input.
* For more than one line, use Text area.
* For a value nobody can edit on a page without editable fields, use plain text.

**Patterns:**

* Creating an account: email and name, at full width.
* Managing an account: use the short width for short, predictable values such as a billing postcode or verification code. Keep email and name at full width.
* Say at the top of the form that all fields are required unless marked optional.
* After a failed submit, the form has to move focus itself (A7).
* If the click that left the field was on the submit button, the submit check replaces the recheck (B2), so nothing is announced twice.
* Turn off the browser's own validation on the form, so its pop-ups don't appear as well as the error message.
* Prevent double submission with the submit button.

**Content:**

* Error text says how to fix the problem. For length, give the limit: "Full name must be 100 characters or fewer".
* Set generous limits, based on a real constraint. If people are likely to reach one, state it in the help text.
* Put examples in the help text.
* On a read-only field, use the help text to say why the value is fixed or where to change it.

## Gotchas

* An autofill purpose of "none" means the field isn't about the person filling in the form. Using it to switch autofill off makes people retype their own details.
* Browsers ignore made-up autofill names (F8). Use standard ones such as `email`, `name`, `given-name` and `family-name`.
* The CSS workaround that replaces the browser's autofill colour can paint over the box's borders. It must not overwrite the focus border (S11) or the error border (S10).
* Pasted verification codes often contain spaces. Remove them in the product rather than showing an error.
