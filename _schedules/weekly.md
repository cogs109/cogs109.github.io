---
# The "Weekly Rhythm" table on the Schedule page.
#
# Rendered by _layouts/schedule.html. Each row is one component of the course;
# `cells` maps a day name to what happens that day. A cell may set:
#   text  - the main line (markdown-ish inline HTML is allowed)
#   note  - a smaller second line
#   kind  - lecture | section | due | exam | hours | work   (controls the colour)
#   span  - number of day columns to stretch across (default 1)
heading: COGS 109 Weekly Rhythm
subtitle: "Here's how you can expect to spend your time in this course:"
term: Winter 2027
instructor: Prof. Brendan Tomoschuk

days:
  - Monday
  - Tuesday
  - Wednesday
  - Thursday
  - Friday

rhythm:
  - component: Lecture
    note: 2–2:50pm @ <a href="https://www.google.com/maps/search/?api=1&query=Solis+Hall+104+UC+San+Diego" target="_blank" rel="noopener">Solis 104 &#x2197;</a>
    cells:
      Monday:
        text: Lecture
        kind: lecture
      Wednesday:
        text: Lecture
        kind: lecture
      Friday:
        text: Lecture
        kind: lecture

  - component: Discussion section
    note: Mondays @ Solis 109 / Solis 110
    cells:
      Monday:
        text: "11–11:50am @ Solis 109<br>12–12:50pm @ Solis 109<br>3–3:50pm @ Solis 110<br>4–4:50pm @ Solis 110"
        kind: section

  - component: Assignments
    note: 8 quizzes + 8 homeworks · Due 11:59pm PT
    cells:
      Monday:
        text: Quiz + homework due
        kind: due

  - component: Course project
    note: Group submission
    cells:
      Monday:
        text: "Checkpoint 1 · Feb 1<br>Checkpoint 2 · Feb 22"
        kind: due
      Friday:
        text: "Checkpoint 3 · Mar 12<br>Course Project Expo"
        note: "Final submission<br>Oral exams TBD"
        kind: due

  - component: In-class exams
    note: During lecture · 2–2:50pm
    cells:
      Wednesday:
        text: "Exam 3 · Mar 10"
        kind: exam
      Friday:
        text: "Exam 1 · Jan 29<br>Exam 2 · Feb 26"
        kind: exam

  - component: Office hours
    group: hours
    cells:
      Monday:
        text: "Office hours TBD"
        kind: hours
        span: 5

  - component: Other
    cells:
      Monday:
        text: Readings, study for exams, work on the group project
        kind: work
        span: 5
---
