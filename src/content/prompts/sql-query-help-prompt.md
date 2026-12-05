---
title: 'SQL Query Help Prompt for Students and Freshers'
description: 'Give your table columns and the question in plain words. The AI writes the SQL query and explains each clause, so you can learn from it.'
category: coding
tools: [chatgpt, any-chat-ai]
difficulty: Beginner
prompt: 'Tum ek SQL teacher ho. Mere paas ye tables hain: [table ka naam aur columns, jaise students(id, name, marks)]. Mujhe ye nikalna hai: [kya chahiye, simple bhasha mein]. [database ka naam, jaise MySQL ya PostgreSQL] ke liye ek SQL query likho. Query ke baad har clause (SELECT, FROM, WHERE, GROUP BY, jo bhi use hua ho) alag line mein samjhao ki wo kya kar raha hai. Agar mera sawal ek se zyada tarah se samjha ja sakta hai, to pehle mujhse poochho.'
problem: 'You know what you want from the data but cannot turn it into a query, and a copied query teaches you nothing.'
placeholders:
  - token: '[table ka naam aur columns, jaise students(id, name, marks)]'
    meaning: 'Table names and column names only. Never paste real rows or customer data.'
  - token: '[kya chahiye, simple bhasha mein]'
    meaning: 'Your question in plain Hindi or English, for example: the 3 students with the highest marks.'
  - token: '[database ka naam, jaise MySQL ya PostgreSQL]'
    meaning: 'The database you use. Small syntax differences exist between databases.'
exampleInput:
  text: 'Tum ek SQL teacher ho. Mere paas ye tables hain: students(id, name, marks). Mujhe ye nikalna hai: sabse zyada marks wale 3 students ke naam. MySQL ke liye ek SQL query likho. Query ke baad har clause alag line mein samjhao.'
  note: 'Sample, write your own tables and question.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 23
relatedEpisodes: [prompt-engineering, interview-prep]
relatedPrompts: [interview-practice-prompt, step-by-step-prompt, explain-code-line-by-line-prompt]
---

## Kab use karein

Jab tumhe assignment, project ya SQL interview practice ke liye query banani hai aur pata nahi kahan se shuru karein.

## Kaise use karein

1. Prompt copy karo aur apne tables ke naam aur columns likho. Asli data ya rows mat daalo.
2. Apna sawal simple bhasha mein likho, aur database ka naam bhi.
3. Query milne par har clause ki explanation padho.
4. Query apne database mein chalao aur dekho ki jawab tumhari ummeed se match karta hai ya nahi.

## Dhyan rahe

- Real customer ya company ka data, passwords aur private database details paste mat karo. Sirf table aur column ke naam kaafi hain.
- Practice ke liye ek tarika: pehle apni query likho, phir AI ki query se compare karo.
- AI ki query galat ho sakti hai. Chhote sample data par chalakar check karo.
