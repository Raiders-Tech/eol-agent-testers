# Brief: EOL — student (courses, notes, rooms)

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
A secondary-school student who already has an account and is enrolled in one
course.

## Account
Email `qa-student@example.com`, password `EolTesters2026!`.
Sign in with these only. Do not change the password or the email.

## Sandbox (the only things you may change)
- The course whose title starts with `QA` (teacher: EOL Fictional Academy).
  You may watch it, take its quiz, review it, and write in its room.
- Your own notes.
Everything else you only look at: never join, review, report or write in any
other course, never post in the public Community board, never pay.

## Your goal, as your persona
Round 5: last time the phone stopped when the question bank opened from the roadmap. Do goals 4 to 11 first (open the quiz from the course Content tab), then 2, then 3. Leave the roadmap and its question bank for the very end. Names and titles should now show in your app language only.
1. Sign in. Look at home: live now, my courses, continue learning.
2. Browse and search courses (search `QA`), open categories, add a course to
   the wishlist and remove it, open a teacher's profile.
3. Open the `QA` course: contents, the roadmap, play the lesson to the end.
4. Take the `QA` course quiz, see the result and your attempts.
5. Add a short review to the `QA` course (only that one).
6. Notes: make a text note, edit it, delete it. Open the calculator.
7. The `QA` course room: send a message, reply to it, react to it.
8. Rank: your XP, the leaderboard tabs, your streak (read only).
9. Community: read questions and members. Do not post.
10. Notifications: open the list and open a few of them.
11. Sign out and sign in again.

## Also report
- Anything that fails, loads forever, or shows an error you cannot act on.
- Text, digits, dates and times that read wrong in your language.
- Arrows and icons that do not mirror in right to left.
- Anything cut, overlapping or hard to read.
