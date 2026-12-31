---
id: text-input
name: Text Input
version: 0.3.1
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/gY1PT31BWxfnH1sBKC99Kf/?node-id=2013-420
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-31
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
* **Box**: the area someone types in
* **Value**: the text inside the box
* **Error message** (only in error): made of the **error icon**, the visually hidden **error prefix** and the **error text**

## Functional requirements

* F1: The label is always present.
* F2: The parts stack in this order: label, help text, box, error message.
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
* F16: The short box is sized to fit 10 characters and grows with text size, so they still fit when text is enlarged.
* F17: A read-only value can be selected and copied but not changed.
* F18: A read-only field never shows an error.
* F19: The label, help text and error message wrap onto new lines and are never cut off.
* F20: The box has a minimum height, not a fixed one, so it grows with enlarged text.

## States

* S1: Resting: the box is empty and not in use.
* S2: Hover: an editable box changes its border colour only. A box in error keeps its error border.
* S3: Focus: the box shows the focus border, plus a focus ring just outside it.
* S4: Filled: the box shows the value.
* S5: Error: the error message shows, and the box takes the error border: the error colour, and thicker than at rest.
* S6: The error border is drawn inwards, so the box doesn't change size.
* S7: Error and focus: the box shows the error border and the focus ring, and the error message stays.
* S8: Read-only: the box has no visible background or border until it receives focus, when it shows the same focus border and ring as S3.
* S9: Autofilled: the box's background shows the system's own subtle tint in place of the browser's.
* S10: Autofilled and error: the box shows the tint and the error border.
* S11: Autofilled and focus: the box shows the tint and the same focus border and ring as S3.
* S12: A read-only value lines up with the start of the label.
* S13: Read-only and focus: the box extends outwards on both sides, so the value doesn't move.
* S14: Autofilled, error and focus: the box shows the tint, the error border and the focus ring.

## Behaviour

* B1: A field shows no error before the form is first submitted.
* B2: After a failed submit, a field in error is checked again each time focus leaves it.
* B3: The error message stays while someone types, and changes or clears only when the field is checked again.
* B4: The error border stays during focus, and clears only when the field is checked again and is right.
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
* A10: A read-only box is exposed to assistive technology as read-only, because the only visible sign is the missing box.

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
* Red background on errors: the background is kept for the autofill tint (S10)
* A pale box for read-only: a border faint enough to look different is too faint for the contrast rule
* Error above the box: the box moves down when an error appears, and the error is easily confused with help text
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
| `value` | Variant | `empty` | `empty`, `filled`, `autofilled`, `read-only` | `autofilled` is set by the browser, not by a prop. Edit the value's text inside the box |
| `state` | Variant | `default` | `default`, `hover`, `focus` | Interaction states, not props. Read-only has no `hover`; nor does an error, because its border doesn't change on hover |
| `error` | Variant | `false` | `false`, `true` | Not available with `read-only` (F18) |
| `width` | Variant | `full` | `full`, `short` | Figma shows `short` at a fixed width; the rule is F14 to F16 |
| `Show help text` | Boolean | `true` | | |
| `Label` | Text, on the label | `Label` | | |
| `optional` | Variant, on the label | `false` | `false`, `true` | Leave off for read-only (F5) |
| `Help text` | Text, on the help text | `Help text` | | |
| `Error text` | Text, on the error message | `Error text` | | |

## Design decisions

* 2026-12-29: Password input is a separate component built from the same internal parts (I1), so the two can't drift. Precedent: GOV.UK's Password input is built on its text input.
* 2026-12-29: Help text sits above the box (F2), so it's read before typing and stays in view.
* 2026-12-29: Help text stays alongside the error (F3), because the hint often explains the fix.
* 2026-12-29: The error message carries an icon and a hidden prefix, so it never relies on colour or sight alone.
* 2026-12-29: Fields are first checked on submit (B1), so nobody is interrupted mid-form.
* 2026-12-29: Error changes wait for the click to finish (B5), because a form that moves mid-click can make someone miss the submit button.
* 2026-12-29: Autofilled boxes keep a tint (S9), so people can spot and check what the browser entered.
* 2026-12-29: The tint is a background and errors are a border (S10), so both can show at once.
* 2026-12-29: The error border is thicker as well as coloured (S5), so it doesn't rely on colour alone.
* 2026-12-29: The autofill purpose must be stated (F8), because a forgotten one goes unnoticed until the wrong value is filled in.
* 2026-12-29: The box gets its own Component token set, shared later with Password input, because it has many states. The label, help text and error message use Semantic tokens.
* 2026-12-30: The value has its own text style, larger than body copy, because iPhones zoom the page when a field with small text gets focus.
* 2026-12-30: The box's minimum height is taller than first sketched, to stay on the size scale and be easy to tap. It's a minimum so enlarged text isn't clipped (F20).
* 2026-12-30: Hover changes the border and autofill changes the background, so each means one thing and both can show together.
* 2026-12-30: Read-only drops the box (S8), so it can't be mistaken for a field that's broken. The value lines up with its label (S12), because an indent with no box looks like a mistake.
* 2026-12-30: The short width fits 10 characters (F16), enough for a UK postcode or a verification code.
* 2026-12-30: Focus adds a ring (S3, S7, S11, S14), so it never relies on a change of border colour alone.
* 2026-12-30: A field in error keeps its error border on focus (S7, S14). The ring shows focus, so the border can keep showing the error, as on Checkbox.
* 2026-12-30: Figma cuts a long value at the box's padding, with no dots, because dots would suggest that text was removed (F11, B6). This is an exception to the foundations rule that text wraps or truncates, for typed values only.
* 2026-12-30: Help text and error text match the label's size, because both carry instructions people need to read.
* 2026-12-31: The error message sits below the box (F2), so the box stays still when an error appears, and help and error are easier to tell apart.
* 2026-12-31: Accepted risk: autofill suggestions or a phone keyboard can cover the error message. The error border stays on focus (S7), so the field still shows an error.
* 2026-12-31: The gaps above and below the box are equal, with or without an error. The one below leaves room for the focus ring.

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
* Leave 24px between fields. It's three times the biggest gap inside a field, so each label and error clearly belongs to its own box.
* Say at the top of the form that all fields are required unless marked optional.
* After a failed submit, the form has to move focus itself (A7).
* If the click that left the field was on the submit button, the submit check replaces the recheck (B2), so nothing is announced twice.
* Turn off the browser's own validation on the form, so its pop-ups don't appear as well as the error message.
* Prevent double submission with the submit button.

**Content:**

* Labels are short nouns, not questions: "Email address", not "What's your email?". Aim for one to three words, and put any explanation in the help text.
* Help text says what's needed before typing: "Up to 30 characters". Error text says what to do now: "Shorten your display name to 30 characters or fewer". Never use the same sentence for both.
* Set generous limits, based on a real constraint. If people are likely to reach one, state it in the help text.
* Put examples in the help text.
* On a read-only field, use the help text to say why the value is fixed or where to change it.

## Gotchas

* An autofill purpose of "none" means the field isn't about the person filling in the form. Using it to switch autofill off makes people retype their own details.
* Browsers ignore made-up autofill names (F8). Use standard ones such as `email`, `name`, `given-name` and `family-name`.
* The CSS workaround that replaces the browser's autofill colour can paint over the box's borders. It must not overwrite the focus border (S11), the error border (S10, S14) or the focus ring (S11, S14).
* The autofill tint is faint, and some people won't see it. Never rely on it to tell them something they need to know.
* Borders and rings drawn as shadows disappear in Windows high contrast mode. Use real borders and outlines.
* On focus, a read-only field's box and ring reach past the field on both sides (S13), and a container that hides overflow cuts them off. Leave at least 16px clear on each side.
* Pasted verification codes often contain spaces. Remove them in the product rather than showing an error.
