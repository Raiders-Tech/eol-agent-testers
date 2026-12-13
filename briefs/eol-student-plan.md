# Brief: EOL — student (study plan, profile, settings)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief only replaces the goal and adds what you need to know about the app.

## The app
EOL is a study app for school students in Egypt (middle and high school),
Arabic first (right to left) with English. Students browse and join courses,
watch lessons, take quizzes, keep notes, get a weekly study plan, and talk in
course rooms. Parents ("guardians") follow their children. This is a
development build: it shows prices and AI tools a store build hides.

It talks to the live server. There are no real users yet, but everything you
do is real: stay inside the sandbox below.

Known, not bugs (do not report): the AI chat and the AI quiz tools fail or
say "coming soon" — they are switched off on purpose. The study plan is the
exception: it must work. Lesson, quiz and result screens block screenshots
(read them through the accessibility tree). A camera "focus insights" prompt
on the first video is expected (choose "Not now").

Your typing tool sends ASCII only: type Latin text, numbers and emails.

## Who you are in the app
A secondary-school student with an account who wants a weekly study plan.
The study plan is the most important part of this run: it must work.

## Account
Email `qa-student2@example.com`, password `EolTesters2026!`.
Sign in with these only. Do not change the password or the email.

## Sandbox (the only things you may change)
Your own study plan, your own profile settings (language, dark mode, display
options), your own invite code. Never pay: on any payment screen, look, then
go back. Do not revoke devices, do not delete the account.

## Your goal, as your persona
Round 7: the number next to each subject in the advice is now the difficulty you entered, and the day's coach tip should be about that day's subjects. Do goals 1 to 6, then 8, and goal 7 (student card) last.
1. Sign in. Open the Plan tab and fill in the study preferences form, every
   page: subjects (pick 3 or more), how hard each is, how you study each,
   hours per day, subjects per day, a light day, a day off. Generate the plan.
2. Read the plan preview: every day, hours, subjects, the advice per subject.
   Check it respects what you asked (hours per day, subjects per day, the day
   off). Regenerate once with a change, then confirm it.
3. After confirming: the week view and today's view. Move one session to
   another day of this week, then look at both days again.
4. Leave the Plan tab and come back, then sign out and in: the plan is still
   there.
5. Profile: edit your details (look, then cancel), switch the language
   Arabic ↔ English, dark mode and its styles, reduce motion.
6. Security: devices list, blocked users (look only).
7. Student card (QR and code), "my guardians", guardian visibility settings
   (look only).
8. Invite friends: your code and the stats. Plans and a plan's details: look
   only, stop before paying.

## Also report
- Anything in the plan that does not match what you asked for.
- Anything that fails, loads forever, or shows an error you cannot act on.
- Text, digits and day names that read wrong in Arabic or English.
- Anything cut, overlapping or hard to read.
