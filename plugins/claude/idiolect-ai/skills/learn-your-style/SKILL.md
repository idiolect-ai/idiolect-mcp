---
name: learn-your-style
description: Use while the user works on their own writing with Idiolect AI, when they react to, correct or edit text that Idiolect AI wrote, ask Claude to remember how they like to write, or offer their own writing for their Writing Profile. Do not use for other tasks.
---

# Save what the user wants their Writing Profile to learn

The Writing Profile gets better when the user teaches it. This skill covers writing that
Idiolect AI produced in this conversation, and what the user chooses to teach their Writing
Profile. Save something to the Writing Profile only when the user asks for it or says yes.

## What to do

| What happens | What to do |
| :- | :- |
| The user asks Claude to remember a writing preference, for example "Remember: I never use em dashes". | Call `manage_profile` with `add_rule`. Keep the user's words and the scope that they gave. |
| The user states a writing preference in passing, while working on text from Idiolect AI. | Ask: "Save that to your Writing Profile?" If yes, call `manage_profile` with `add_rule`, in the user's words. |
| The user asks for a change to text from Idiolect AI. | Call `refine_writing` with the change in the user's words. If the change could apply to later writing, ask if the user wants to keep it. If yes, call `add_rule`. |
| The user reacts to text from Idiolect AI and asks for no change. | Call `record_writing_feedback` with their words as `comment`. |
| The user changes text from Idiolect AI and then uses it. | Call `record_writing_feedback` with `outcome` `edited`, the final text as `finalText` and `editAuthor` `user`. |
| The user offers text that they wrote themselves for their Writing Profile. | If they have not asked for it to be saved, ask: "Can I add this to your Writing Profile?" If yes, call `manage_profile` with `add_samples`. |
| The user agrees with a habit that `view_writing_profile` shows. | Call `manage_profile` with `confirm_habit`. |
| The user says that a habit in their Writing Profile is wrong. | Ask how they really write. Call `add_rule` with `correctsHabitId` and the user's words. |

Every `record_writing_feedback` call names the writing: send the latest `writingJobVersionId`
that came back with it, or its `outputReference` when no version id came back.

## What not to send

- Anything from tasks that do not use Idiolect AI, such as coding or research.
- A direction for one piece of text only, for example "make this one shorter". Give it to the
  writing tool in `instructions`. It is not a lasting preference.
- Patterns that you notice but the user did not state.
- Text that AI wrote, text that other people wrote, and text that the user only accepted.
- Writing from the user's email, files or other apps, unless the user asks you to bring it in.
  Send only the pieces that the user approves.
- Passwords, keys and personal data that are not about writing.

## How to do it

- After you save something, tell the user in one short line, for example: "Saved to your
  Writing Profile: no em dashes."
- Ask a maximum of one Writing Profile question in each turn.
- Use the scope that the user gave. Do not make it wider.
- A new rule can take some minutes to apply. Do not send it again.
- If the user wants to remove something, call `remove_from_profile`.
