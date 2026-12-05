---
title: 'Explain Code Line by Line Prompt'
description: 'Understand public code, your own old code or a small example one block at a time, with new terms explained and 2 questions to test yourself.'
category: coding
tools: [chatgpt, claude, any-chat-ai]
difficulty: Beginner
prompt: 'Tum ek patient senior developer ho. Ye [language] code line by line samjhao: [code yahan paste karo]. Pehle 2 line mein batao ki poora code kya karta hai. Phir har line ya chhote block ko alag likho: wo kya karta hai aur kyun. Jo shabd mere liye naya ho sakta hai (jaise decorator ya closure), uska simple matlab bhi do. End mein mujhse 2 sawal poochho taaki main check kar sakun ki mujhe sach mein samajh aaya. Answers tab tak mat batao jab tak main jawab na doon.'
problem: 'You have code you did not write and you want to understand it, not just copy it.'
placeholders:
  - token: '[language]'
    meaning: 'The programming language, for example Python or JavaScript.'
  - token: '[code yahan paste karo]'
    meaning: 'One function or one file at a time. A short piece gives a clearer answer than a whole project.'
exampleInput:
  text: 'Tum ek patient senior developer ho. Ye Python code line by line samjhao: def add(a, b): return a + b. Pehle 2 line mein batao ki poora code kya karta hai. Phir har line ya chhote block ko alag likho. End mein mujhse 2 sawal poochho.'
  note: 'Sample, write your own code.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 21
relatedEpisodes: [prompt-engineering, ai-se-padhai]
relatedPrompts: [debug-error-message-prompt, quiz-me-prompt, show-an-example-prompt]
---

## Kab use karein

Jab tumhe open source ka function, tutorial ka code ya apna purana project padhna hai aur pehli baar mein samajh nahi aa raha.

## Kaise use karein

1. Prompt copy karo, ChatGPT ya Claude mein paste karo.
2. `[language]` aur `[code yahan paste karo]` badlo. Ek baar mein ek function ya ek chhota hissa do.
3. Pehle apna andaza lagao ki code kya karta hai, phir AI ka jawab padho. Isse yaad zyada rehta hai.
4. End ke 2 sawal ka jawab khud likho. Phir AI se feedback maango.

## Dhyan rahe

- Company ka ya kisi aur ka private code AI tools mein bilkul paste mat karo. Apna khud ka code, public ya open source code, ya ek chhota nakli example use karo. Passwords, keys aur tokens bhi kabhi mat daalo.
- AI ki explanation galat ho sakti hai. Jo line important lage, use khud run karke ya documentation mein dekhkar check karo.
- Sirf copy karne ke liye nahi, samajhne ke liye use karo. Wo 2 sawal isi ke liye hain.
