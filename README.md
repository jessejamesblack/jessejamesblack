# Jesse-James Black

I'm a **full-stack software engineer** based in Indianapolis. I build React and TypeScript interfaces, Node.js APIs, and cloud services on AWS. I'm especially interested in keeping data consistent when people edit a shared collection or a game syncs progress across devices.

| [Deckwright · Technical case study](https://github.com/jessejamesblack/Deckwright-showcase) | [Endless Helicopter Reborn](https://github.com/jessejamesblack/endless-helicopter-reborn) |
| :---: | :---: |
| [![Deckwright playtest with a seven-card opening hand and the option to keep or redraw](https://raw.githubusercontent.com/jessejamesblack/Deckwright-showcase/main/docs/screenshots/playtest.jpg)](https://github.com/jessejamesblack/Deckwright-showcase#inside-deckwright) | [![Endless Helicopter Reborn gameplay showing a flight through the obstacle course](https://raw.githubusercontent.com/jessejamesblack/endless-helicopter-reborn/main/docs/media/readme-run.png)](https://github.com/jessejamesblack/endless-helicopter-reborn#gameplay-preview) |

## Technical skills

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, JavaScript, HTML, CSS |
| Backend | Node.js, REST APIs, AWS Lambda, API Gateway |
| Data and authentication | DynamoDB, Supabase, Amazon Cognito |
| Testing and delivery | Node.js test runner, Playwright, GitHub Actions, Git |
| Game development | Godot, GDScript, Android |

## Deckwright

**React · TypeScript · Node.js**

[Read the technical case study](https://github.com/jessejamesblack/Deckwright-showcase#architecture) · [Explore the sample deck](https://deckwright.cards/?example=mothman) · [Try the guest builder](https://deckwright.cards/?guest=1&work=builder)

A Magic: The Gathering player can include the same card in a dozen deck lists but use a single physical copy in only one deck at a time. I built Deckwright to show which decks a player can assemble without taking another apart.

I separated deck plans from reservations for physical copies. Moving a card from a binder to a deck changes its location while keeping the total number of owned copies constant.

**Testing shared inventory.** I simulate importing four copies of a card and losing the confirmation from the server. When the client retries, the collection must still contain exactly four copies. A separate test checks that two simultaneous imports of 5,000 distinct rows each preserve all 10,000 entries. [See the test scenarios and results](https://github.com/jessejamesblack/Deckwright-showcase#verification).

## Endless Helicopter Reborn

**Godot 4.6 · GDScript · Android**

[Explore the source and gameplay](https://github.com/jessejamesblack/endless-helicopter-reborn) · [Read the architecture notes](https://github.com/jessejamesblack/endless-helicopter-reborn/blob/main/docs/ARCHITECTURE.md) · [Get the Android release](https://github.com/jessejamesblack/endless-helicopter-reborn/releases/latest)

I built a mobile arcade game where players dodge obstacles, fire missiles, and choose upgrades as each flight gets harder.

Upgrades last one run. Vehicle unlocks and daily mission progress carry over.

**Testing mission progress.** My regression test starts a player at four of five ammo pickups. The fifth pickup must complete the mission immediately. When the end-of-run summary reports that same pickup, the count must stay at five. [Read the regression test](https://github.com/jessejamesblack/endless-helicopter-reborn/blob/1baefc552f7c20aa49e0f44c15c7fb125bfa861b/tools/validate_daily_mission_expansion.gd#L167-L186).

## Contact

I'm interested in **full-stack and general software engineering roles**. [Connect with me on LinkedIn](https://www.linkedin.com/in/jesse-james-b-229702136/) to discuss an opportunity or ask about either project.
