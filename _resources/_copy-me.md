---
# HOW TO ADD A READING
# 1. Copy this file in the _resources folder and give it a short name, like my-reading.md.
#    Do not start the new name with an underscore.
# 2. Fill in every field. Keep the quotation marks.
# 3. Keep published: false until a team member has read the original and confirmed the note.
#    Then change it to published: true.
#
# RULES
# - Tell one short story with the people in _data/cast.yml.
# - Most days are 2 or 3 sentences of plain story, then one "Pause and think" question.
# - Use a chat window only where two teachers are actually messaging each other.
#   chat_with: joseph, rohan or farida. Asha's messages appear on the right.
# - Do not mention the reading during the story. Introduce it in the summary at the end.
# - Write in our own words. Do not paste paragraphs from the original.
# - Do not copy the original's figures or photos unless its licence allows it.
# - categories: "Teaching and learning", "Well-being", "Assessments", "Technology"
layout: resource
published: false
title: "Short name of the situation"
teaser: "One or two lines that make a teacher want to know what happens."
scene: ""
scene_description: ""
categories: ["Teaching and learning"]
added: "2026-11-23"
opening_day: "When the story starts"
ask: "If you were this teacher, what would you do?"
case:
  - "The moment, in two short sentences."
choices:
  - label: "First choice"
    cost: "What it gains and what it costs."
    response: "One short reaction."
  - label: "Second choice"
    cost: "What it gains and what it costs."
    response: "One short reaction."
  - label: "Neither is possible for me"
    cost: "Why not."
    response: "A smaller way in."
bridge: "Invite the reader to follow the story."
chapters:
  - day: "Next day"
    title: "A day with a conversation"
    story:
      - "One line that sets up the chat."
    chat_with: "joseph"
    messages:
      - who: "asha"
        time: "8:00 am"
        text: "A short message."
      - who: "joseph"
        time: "8:02 am"
        text: "A short reply."
    question: "A short question."
    answer: "One line."
  - day: "Later"
    title: "A day told as story"
    story:
      - "The story moves forward in 2 or 3 sentences."
    question: "Would you still choose your first answer?"
reading_title: "Title of the reading"
source: "Author or organisation, year"
link: "https://link-to-the-original"
reading_intro: "Who wrote this and what it is about."
in_one_line: "The reading's main message in one line."
ideas:
  - day: "Which day of the story"
    heading: "Key idea"
    text: "One line in our own words."
support_note: ""   # Only for sensitive topics: where to find help. Leave out otherwise.
ai_note: ""  # Optional. A disclaimer shown under the opening. A link to report or suggest changes is added after it.
graphic: ""
graphic_description: ""
try_this: "One small thing a teacher can do this week."
---
