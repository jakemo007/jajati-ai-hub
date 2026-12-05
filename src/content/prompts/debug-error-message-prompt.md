---
title: 'ChatGPT Prompt to Debug an Error Message'
description: 'Paste your error and code. The AI explains the cause first, then the fix, and asks for the missing line instead of guessing.'
category: coding
tools: [chatgpt, any-chat-ai]
difficulty: Beginner
prompt: 'Tum ek patient senior developer ho. Main [language aur version] use kar raha hoon aur mujhe ye error aa raha hai: [error message yahan paste karo]. Ye mera code: [code yahan paste karo]. Pehle simple bhasha mein batao ki error ka matlab kya hai aur wajah kya ho sakti hai. Phir fix do, sirf badli hui lines dikhao. Agar error samajhne ke liye mujhse koi aur line, file ya version chahiye, to guess mat karo, pehle wo mujhse poochho.'
problem: 'You get an error, paste it into AI, and get a confident fix that does not match your code.'
placeholders:
  - token: '[language aur version]'
    meaning: 'For example Python 3.12 or Node 22. Error messages and their causes can differ between versions.'
  - token: '[error message yahan paste karo]'
    meaning: 'The full error text from your terminal, including the last lines.'
  - token: '[code yahan paste karo]'
    meaning: 'Only the part of the code the error points to, plus a few lines around it.'
exampleInput:
  text: 'Tum ek patient senior developer ho. Main Python 3 use kar raha hoon aur mujhe ye error aa raha hai: TypeError: can only concatenate str (not "int") to str. Ye mera code: print("Total: " + total). Pehle simple bhasha mein batao ki error ka matlab kya hai aur wajah kya ho sakti hai. Phir fix do, sirf badli hui lines dikhao.'
  note: 'Sample, write your own error and code.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 20
relatedEpisodes: [prompt-engineering, hallucination]
relatedPrompts: [explain-code-line-by-line-prompt, step-by-step-prompt, role-context-task-format]
---

## Kab use karein

Jab terminal ya IDE mein error aaya hai aur samajh nahi aa raha ki matlab kya hai. Beginners aur freshers ke liye khaas, kyunki pehle "kyun hua" samajhna fix copy karne se zyada kaam aata hai.

## Kaise use karein

1. Prompt copy karo aur ChatGPT ya kisi bhi chat AI mein paste karo.
2. `[language aur version]`, error ka poora text aur code apne se badlo.
3. AI pehle error ka matlab batayega, phir fix. Agar wo koi aur line maange, wo do.
4. Fix lagane ke baad code khud chalao. Error chala gaya ya nahi, ye tumhara run batayega, AI ka bharosa nahi.

## Dhyan rahe

- Passwords, API keys aur tokens AI mein kabhi paste mat karo. Company ka ya private code bhi paste mat karo: apna khud ka code, public code ya ek chhota nakli example use karo.
- AI ka fix galat ho sakta hai. Har fix ko khud run karke check karo.
- "Guess mat karo, pehle poochho" wali line hi AI ko andaza lagane se rokti hai. Use mat hatao.
