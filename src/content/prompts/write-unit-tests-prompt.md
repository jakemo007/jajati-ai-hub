---
title: 'Write Unit Tests with AI: pytest Prompt'
description: 'A prompt that lists normal, edge and error test cases for one Python function in a table first, then turns the table into pytest tests.'
category: coding
tools: [chatgpt, any-chat-ai]
difficulty: Intermediate
prompt: 'Tum ek careful QA engineer ho. Ye mera Python function hai: [function yahan paste karo]. Ye function kya karta hai: [ek line mein kaam]. Pehle ek table banao: test case ka naam, input, expected output, aur type (normal, edge ya error case). Kam se kam 3 normal, 3 edge aur 2 error cases do (error case matlab jahan error aana chahiye). Expected output upar likhe function ke kaam se nikalo, code se nahi. Agar kisi case ka expected output us kaam se tay nahi ho raha, to guess mat karo, pehle mujhse poochho. Phir wahi table pytest ke tests mein badlo.'
problem: 'You ask AI for tests and get only the easy happy-path cases, with expected values nobody checked.'
placeholders:
  - token: '[function yahan paste karo]'
    meaning: 'One function only, so the tests stay focused.'
  - token: '[ek line mein kaam]'
    meaning: 'What the function should do, in your own words. The AI tests against this, not against what the code happens to do.'
exampleInput:
  text: 'Tum ek careful QA engineer ho. Ye mera Python function hai: def average(numbers): return sum(numbers) / len(numbers). Ye function kya karta hai: numbers ki list ka average deta hai. Pehle ek table banao: test case ka naam, input, expected output, aur type. Phir wahi table pytest ke tests mein badlo.'
  note: 'Sample, write your own function.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 22
relatedEpisodes: [evals, hallucination]
relatedPrompts: [code-review-prompt, debug-error-message-prompt, role-context-task-format]
---

## Kab use karein

Jab tumne ek function likha hai aur commit ya submit karne se pehle uske tests chahiye. Assignment, project ya interview practice, teeno ke liye.

## Kaise use karein

1. Prompt copy karo aur apna function aur uska ek line ka kaam bhar do.
2. Pehle AI ka table dekho. Har expected output khud check karo: kya sach mein yahi aana chahiye?
3. Table theek lage to tests apni file mein daalo aur terminal mein `pytest` chalao.
4. Jo test fail ho, usse samjho. Kabhi function mein bug hota hai, kabhi AI ne expected value galat likhi hoti hai.

## Dhyan rahe

- Passwords, keys, tokens ya company ka private code paste mat karo.
- AI ke likhe tests ko khud run karo. Test pass hone ka matlab tabhi hai jab expected output sahi ho.
- Table pehle isliye maanga hai: code se pehle cases dikh jaate hain, aur tum galat case wahin hata sakte ho.
