# Jesse-James Black

I'm a **full-stack software engineer** based in Indianapolis. I build React and TypeScript interfaces, Node.js APIs, and cloud services on AWS. I'm especially interested in keeping data consistent when people edit a shared collection or a game syncs progress across devices.

| [Deckwright](https://github.com/jessejamesblack/Deckwright-showcase) | [Endless Helicopter Reborn](https://github.com/jessejamesblack/endless-helicopter-reborn) |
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

[Try the guest builder](https://deckwright.cards/?guest=1&work=builder) · [See screenshots and the design walkthrough](https://github.com/jessejamesblack/Deckwright-showcase)

A Magic: The Gathering player can include the same card in a dozen deck lists but use a single physical copy in only one deck at a time. I built Deckwright to show which decks a player can assemble without taking another apart.

I separated deck plans from reservations for physical copies. The interface and automated tests use the same allocation logic. One rule I test is that moving a card from a binder to a deck must leave the total number of owned copies unchanged.

## Endless Helicopter Reborn

**Godot 4.6 · GDScript · Android**

[Explore the source and gameplay](https://github.com/jessejamesblack/endless-helicopter-reborn) · [Read the architecture notes](https://github.com/jessejamesblack/endless-helicopter-reborn/blob/main/docs/ARCHITECTURE.md) · [Get the Android release](https://github.com/jessejamesblack/endless-helicopter-reborn/releases/latest)

I built a mobile arcade game where players dodge obstacles, fire missiles, and choose upgrades as each flight gets harder.

Upgrades last one run. Vehicle unlocks and daily mission progress carry over. I track mission progress during play so players can see it immediately, then guard against counting the same progress again when the results screen opens.

## Contact

I'm interested in **full-stack and general software engineering roles**. [Connect with me on LinkedIn](https://www.linkedin.com/in/jesse-james-b-229702136/) to discuss an opportunity or ask about either project.
