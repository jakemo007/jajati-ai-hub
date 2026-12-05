---
title: 'AI Code Review Prompt: Find Bugs Before You Commit'
description: 'A review prompt that checks bugs, naming and missing tests, ranks the issues, and says no issue instead of inventing one.'
category: coding
tools: [chatgpt, claude, any-chat-ai]
difficulty: Intermediate
prompt: 'Tum ek senior code reviewer ho. Commit se pehle ye [language] code review karo: [code yahan paste karo]. Ye code kya karna chahiye: [ek line mein kaam]. Sirf in teen cheezon par dhyan do: bugs, galat ya confusing naam, aur missing tests. Har issue ke liye batao: kaun si line, kya problem hai, aur kya badalna chahiye. Issues ko importance ke hisaab se rank karo, sabse zaroori pehle. Agar kisi hisse mein koi issue nahi hai, to seedha "koi issue nahi" likho. Issue invent mat karo. Jis cheez ke baare mein pakka nahi ho, uske liye "pakka nahi" likho.'
problem: 'AI review either praises everything or invents small issues to look useful.'
placeholders:
  - token: '[language]'
    meaning: 'The programming language, for example Python or JavaScript.'
  - token: '[code yahan paste karo]'
    meaning: 'The change you are about to commit. Keep it to one file or one function for a sharper review.'
  - token: '[ek line mein kaam]'
    meaning: 'What the code should do. A reviewer cannot find a bug without knowing the goal.'
exampleInput:
  text: 'Tum ek senior code reviewer ho. Commit se pehle ye Python code review karo: def average(numbers): return sum(numbers) / len(numbers). Ye code kya karna chahiye: list ka average dena. Sirf bugs, naam aur missing tests par dhyan do. Issues ko importance ke hisaab se rank karo.'
  note: 'Sample, write your own code.'
source:
  label: 'Written for this site (Jajati AI, Dec 2026)'
added: 2026-12-04
featured: false
order: 24
relatedEpisodes: [evals, prompt-engineering]
relatedPrompts: [write-unit-tests-prompt, debug-error-message-prompt, say-i-dont-know-prompt]
---

## Kab use karein

Pull request ya commit se pehle, jab tumhe ek doosri nazar chahiye aur koi senior abhi available nahi hai. Ye kisi human reviewer ki jagah nahi hai, uske pehle ka ek check hai.

## Kaise use karein

1. Prompt copy karo, apna code aur uska ek line ka kaam bhar do.
2. Issues ki list padho. Sabse upar wale issue se shuru karo.
3. Har issue ko khud check karo: kya wo sach mein problem hai? Phir fix karo.
4. Fix ke baad code aur tests khud chalao.

## Dhyan rahe

- Passwords, API keys aur tokens AI mein kabhi paste mat karo. Company ka ya private code bhi paste mat karo: apna khud ka code, public code ya ek chhota nakli example use karo.
- "Koi issue nahi" bhi ek valid jawab hai. Agar AI phir bhi issue de, to dekho ki wo issue asli hai ya nahi.
- AI ka review final nahi hai. Code ko khud run karo aur tests chalao.
