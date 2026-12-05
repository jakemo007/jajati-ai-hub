---
title: 'Exam Study Plan Prompt: Syllabus to Daily Plan'
description: 'Turn your syllabus and exam date into a day-wise plan with revision days and a weekly self-test. It tells you what to drop if time is short.'
category: education
tools: [chatgpt, gemini, any-chat-ai]
difficulty: Beginner
prompt: 'Tum ek study planner ho. Mera exam [exam ka naam] [exam ki date] ko hai. Aaj [aaj ki date] hai. Main roz [X] ghante padh sakta hoon. Syllabus ye hai: [syllabus yahan paste karo]. Mujhe din-ba-din plan do. Har hafte mein ek revision day rakho, aur hafte ke end mein 10 sawal ka ek self-test. Jo topics mere liye mushkil hain, wo pehle rakho: [mushkil topics]. Plan ek table mein do: din, date, topic, kitne ghante. Agar time syllabus ke liye kam padta hai, to saaf batao ki kya chhodna padega. Chupke se plan chhota mat karo.'
problem: 'The syllabus is long, the exam date is close, and you do not know where to start.'
placeholders:
  - token: '[exam ka naam]'
    meaning: 'Which exam it is.'
  - token: '[exam ki date]'
    meaning: 'The date of the exam.'
  - token: '[aaj ki date]'
    meaning: 'Today''s date, so the AI can count the days left.'
  - token: '[X]'
    meaning: 'Hours per day you can really study, not the hours you wish you could.'
  - token: '[syllabus yahan paste karo]'
    meaning: 'The topic list from your syllabus.'
  - token: '[mushkil topics]'
    meaning: 'The topics you find hard. Write "koi nahi" if you are not sure.'
exampleInput:
  text: 'Tum ek study planner ho. Mera exam semester 5 DBMS 20 January ko hai. Aaj 4 December hai. Main roz 3 ghante padh sakta hoon. Syllabus ye hai: ER model, normalization, SQL, transactions. Mujhe din-ba-din plan do. Mushkil topics: normalization.'
  note: 'Sample, write your own exam, dates and syllabus.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 27
relatedEpisodes: [ai-se-padhai, prompt-engineering]
relatedPrompts: [class-12-topic-explainer-prompt, quiz-me-prompt, explain-in-3-steps]
---

## Kab use karein

Exam ya semester ke 2 se 6 hafte pehle, jab syllabus bada hai aur tumhe ek seedha din-ba-din plan chahiye.

## Kaise use karein

1. Prompt copy karo aur exam, dates, roz ke ghante aur syllabus bhar do.
2. Table padho aur dekho ki kya tum sach mein roz itna kar paoge. Na kar sako to "X" kam karke dobara chalao.
3. Har hafte ke self-test ke sawal AI se alag se maang lo, ya "Quiz me" prompt ka use karo.
4. Plan ek hafte baad dobara dekho. Jo topic chhoot gaya, use agle hafte mein daalne ko AI se bolo.

## Dhyan rahe

- Plan sirf ek dhaancha hai. Syllabus mein jo topics hain, wahi plan mein rakho, AI ke naye topics nahi.
- Agar AI kuch chhodne ko bole, to apne teacher ya syllabus se check karo ki wo topic important hai ya nahi.
- Plan itna hi rakho jitna tum roz kar sako. Chhota plan jo follow ho, lamba plan se behtar hai.
