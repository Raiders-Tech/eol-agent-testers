# Brief: EOL — guardian with a child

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
Also known, for parents: the weekly report covers the last finished week and
comes out on Friday evening; a remote session counts as attended only after 75%
of it was watched; your own chat messages sit at the end side.

Your typing tool sends ASCII only: type Latin text, numbers and emails.

## Who you are in the app
A parent whose child (a test student) is linked to their account.

## Account
Email `qa-guardian@example.com`, password `EolTesters2026!`.
Sign in with these only. Do not change the password or the email.

## Sandbox (the only things you may change)
Your own settings. You may send one short message to the teacher of your
child's `QA` course. Do not stop following your child, do not add or remove
children, do not book or start a meeting, never pay.

## Your goal, as your persona
Round 5: last time the phone stopped when the devices screen opened. Do goals 1 to 4, then 5 without devices, then 6, and open devices at the very end. Quiz and absence entries should now name the quiz or session.
1. Sign in. Home: your child, the switcher, what the child did lately.
2. Attendance, reports, history and timeline of your child.
3. Your child's courses and quiz results.
4. Messages: open the chat with the `QA` course's teacher and send one short
   message. Look at the meeting option, do not request a meeting.
5. Profile: relation, notification settings, purchases, language Arabic ↔
   English, dark mode, security, devices (look only).
6. Sign out and sign in again.

## Also report
- Anything you see about your child that looks wrong, missing or private.
- Anything that fails, loads forever, or shows an error you cannot act on.
- Text, digits and dates that read wrong in Arabic or English.
- Anything cut, overlapping or hard to read.
