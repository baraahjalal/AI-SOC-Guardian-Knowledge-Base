---
tags: [setup]
---

# Extract from ChatGPT

استخدمي الطريقتين مع بعض: الأولى ملخص سريع، والثانية النسخة الخام.

## 1. ملخص من داخل الـ Project

افتحي محادثة جديدة **داخل نفس الـ Project** والصقي:

```text
I am moving this project to an external knowledge base. Extract everything you can access from this project: its chats, files, instructions, and memory.

Rules:
- Do not summarize away details. Keep numbers, names, file names, code, links, and reasons.
- Do not invent or fill gaps. Write UNKNOWN when something is missing.
- For each item give its date and the chat title if you can see them.
- Mark each item CONFIRMED, PROPOSED, REJECTED, or OUTDATED.
- When two chats disagree, show both and say which is newer.
- The current project is AI-SOC Guardian. Put anything about the older SOAR / Wazuh / Proxmox project in a separate section.

Output Markdown with these sections:
1. Chats and files you can access, and what you cannot access
2. Supervisor requirements and feedback
3. Decisions, with reasons and rejected alternatives
4. Dataset, split, and preprocessing details
5. Models, settings, and results
6. Code (complete, in code blocks)
7. Dissertation text already written, word for word
8. References
9. Tasks, deadlines, and open questions
10. Old project

If it does not fit in one reply, stop at a section boundary and wait for me to say "continue".
```

اكتبي `continue` لين يكمل، واحفظي الرد في `00 Inbox`.

> [!warning]
> ChatGPT ممكن ما يشوفش كل المحادثات، فالملخص هذا مش نسخة كاملة.

## 2. النسخة الخام

1. من chatgpt.com: **Settings → Data controls → Export data → Export → Confirm export**
2. يوصلك رابط بالإيميل أو SMS. ممكن ياخذ لين 7 أيام.
3. نزليه خلال 24 ساعة من وصوله، لأن الرابط ينتهي.
4. خلي الـ ZIP في Downloads. ما تحطيشه هنا، لأنه فيه محادثاتك كلها مش المشروع بس.

> [!note]
> الـ export للحساب كله. OpenAI ما توضحش هل محادثات الـ Projects وملفاتها داخلة فيه، فما تمسحيش الـ Project قبل ما نتأكدوا.

## 3. ملفات الـ Project

نزلي الملفات المهمة من قائمة sources داخل الـ Project واحد واحد.
