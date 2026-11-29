<%*
const categories = ["java", "spring", "db", "cs", "algo"];
const category = await tp.system.suggester(categories, categories, false, "분야를 선택하세요");
const topic = await tp.system.prompt("주제 한 줄 제목");
const date = tp.date.now("YYYY-MM-DD");
await tp.file.move(`10_TIL/${date} ${topic}`);
tR += `---
date: ${date}
category: ${category}
tags: []
status: draft
---
# ${topic}
## TL;DR

## Why It Matters

## Key Concepts

## Hands-on

## Open Questions

## Interview Q&A
- Q.
- A.

## Links
- Related: [[ ]]
- References:
`;
%>