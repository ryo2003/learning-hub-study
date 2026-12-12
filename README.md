# Learning Hub

Next.js · Supabase · Playwright · [Portfolio](https://ryo2003.github.io/#work)

Two people studying together need to see each other’s progress while keeping their study space private. I designed the database to enforce membership and keep completion records separate for each learner.

## How it works

```mermaid
flowchart TD
    A["Owner issues invite"] --> B["Member joins"] --> C["Learner completes item"] --> D["Group sees progress"]
```

The database stores a hash of each invitation. A transaction locks the invitation during redemption, adds the member and marks the invitation used. A unique key on space, learner and item prevents repeated clicks from increasing the count.

## Worked example or test

The browser test creates three accounts. Two race to redeem one code. It expects one success and one rejection. Another check submits the same completion three times and expects one completed item.

## Limitations

The test suite targets a local database. It documents expected behavior under specific races. It does not measure production capacity.

This public case study omits private source and original datasets.
