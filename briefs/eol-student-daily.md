# Brief: EOL — student (notes, rank, community, notifications)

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
A secondary-school student who already has an account.

## Account
Email `qa-student2@example.com`, password `EolTesters2026!`.
Sign in with these only. Do not change the password or the email.

## Sandbox (the only things you may change)
- Your own notes. Your own notification settings.
Everything else you only look at: never post in the public Community board,
never write in any course room, never join or pay for a course, never change
your study plan.

## Your goal, as your persona
Your name in the app is "طالب اختبار تاني QA". The leaderboard row "طالب اختبار QA" is a different account, not you.
1. Sign in. Notes: make a text note, edit it, delete it. Open the calculator
   and do one sum.
2. Rank: your points, the leaderboard tabs, your streak (read only).
3. Community: read questions and members. Do not post.
4. Notifications: open the list and open a few of them.
5. Sign out and sign in again.

## Also report
- Anything that fails, loads forever, or shows an error you cannot act on.
- Text, digits, dates and times that read wrong in your language.
- Arrows and icons that do not mirror in right to left.
- Anything cut, overlapping or hard to read.
