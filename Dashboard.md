# Dashboard

## Status Flow
draft → reviewed → merged
- draft: 처음 쓴 TIL
- reviewed: 빈칸 채우고 직접 검증까지 끝낸 TIL
- merged: 주제 노트로 재구성이 끝난 TIL

## Drafts
```dataview
TABLE category AS Category, date AS Date
FROM "10_TIL"
WHERE status = "draft"
SORT date DESC
```

## Reviewed
```dataview
TABLE category AS Category, date AS Date
FROM "10_TIL"
WHERE status = "reviewed"
SORT date DESC
```

## Count by Category
```dataview
TABLE length(rows) AS Count
FROM "10_TIL"
GROUP BY category
```