# No More Amnesia v3 for Just Natsuki

A fan-made continuity submod for [Just Natsuki](https://github.com/Just-Natsuki-Team/NatsukiModDev), built in Ren'Py 6.99 to give Natsuki better continuity across the entire JN experience. 

<p align="center">
  <img src="media/JN-No-More-Amnesia-v3-header.png" alt="No More Amnesia: Supercharged memory to build her a better brain" width="100%">
</p>

No More Amnesia safely expands JN’s persistent memory into a connected history of your relationship with Natsuki. It contextualizes how your visits, routines, conversations, affection, and shared experiences unfold across days, months, and beyond, creating a foundation for Natsuki to learn and recognize how both you, and your relationship with her, evolve over time.

Trust a zombie to know how to build a better brain. They'll never let me hear the end of it.

---

> [!WARNING]
> **This is an unofficial fan-made submod for Just Natsuki. It is not affiliated with the Just Natsuki team.**  
> The developers are **not responsible for troubleshooting this submod** or problems caused by installing it.
>
> > Before installing, **please back up your persistent data:** [How to back up your JN persistent file](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save)

*Seriously please for the love of god it takes like zero effort, just back up your persistent file (it is a really good habit)*

---

## What Is This?

**Just Natsuki** already stores a large amount of information about the player and their relationship with Natsuki. Most of that information is stored as isolated facts and lifetime totals; the vanilla code remembers the date you *first* did something, the most *recent* date you did, and the *total number*. That's **best-case** scenario. This means Natsuki lacks context for *when* nearly anything ever happens. Let's say you've complimented your Natsuki on her confidence 102 times. Was this over months? Did you spam it yesterday? The vanilla code has no idea.

This submod gives your relationship with Natsuki a living continuity. From the day it's installed, she gains a much stronger foundation for learning from the player and recognizing how their relationship develops over time. This is done via ~~*magic*~~ responsibly adding a dedicated continuity record to start connecting those facts together. Rather than dumping isolated events into a persistent soup, it builds a history of the relationship over time. This gives Natsuki, her source code, future dialogue of mine, and my upcoming submods a far better foundation for recognising:

- What the player usually does during a visit
- How often the player comes to see her
- Which player habits are becoming more or less frequent
- How long their visits tend to last
- Which subjects they return to most often
- How and when the player expresses affection
- Changes in the information the player has shared about themselves
- Important stages in the relationship
- How the player's routines change across days, months, and seasons
- Whether a particular visit was ordinary, unusually busy, unusually short, or part of a larger pattern
- And much, much more

None of these things are tracked by vanilla JN. Now, they can be.

No More Amnesia doesn't replace the existing Just Natsuki persistent file. It adds one self-contained continuity record within it (using the information JN already stores as its source of truth) and begins safely and carefully observing persistent changes—*reversibly*. For more information, check the wiki page [All Continuity Features](https://github.com/Zhaumbie/No-More-Amnesia-for-Just-Natsuki/wiki/All-Continuity-Features-(Spoilers)).


## Feature Comparison (AKA "Why Upgrade From V2.3.8?")
I could come at you with reams of feature tables but you don't want to read them and I would rather sleep again than write them. Sleep. _Who is she?_ I barely remember. Anyway, here are some of the highlights but trust me, I could have made like half a dozen more of these. I respect your time. (I don't respect my sleep schedule. Don't be like me.)

### Memory Retention
**V3 more than doubles the number of visits Natsuki can remember in detail**, on top of giving her an entire month's worth of individual memories. Daily summaries have been dialled back a little to accommodate this, but particularly significant memories are now hers to keep indefinitely.

| Record                                 | Vanilla JN | NMA v2.3.8 |   NMA v3   |
| :------------------------------------- | :--------: | :--------: | :--------: |
| Individual routine memories            |     ❌      |     ❌      |  30 days   |
| Detailed recent visits                 |     ❌      |     60     |  **150**   |
| Detailed daily summaries               |     ❌      |  120 days  |  90 days   |
| Monthly historical summaries           |     ❌      | 20 months  | 20 months  |
| Seasonal historical summaries          |     ❌      | Indefinite | Indefinite |
| Recorded relationship and profile changes|     ❌      |    100     |    100     |
| Detailed relationship-tier periods     |     ❌      |    100     |    100     |
| Recent location visits                 |     ❌      |    120     |    120     |
| Location visits per session            |     ❌      |     40     |     40     |
| Permanent individual memory episodes   |     ❌      |     ❌      | Indefinite |


### General Relationship Memory
With v3, **Natsuki can now much better remember individual experiences you've shared together,** right down to when they happened and which visit they happened during. Particularly meaningful memories, like celebrating her birthday together, get to stick around indefinitely. Be pretty bloody embarrassing if _No More Amnesia_ gave her amnesia about your anniversary, wouldn't it?

| Feature                                    | Vanilla JN | NMA v2.3.8 | NMA v3 |
| :----------------------------------------- | :--------: | :--------: | :----: |
| Relationship start date                    |     🧁     |     🧁     |   🧁   |
| Total visit count                          |     🧁     |     🧁     |   🧁   |
| Most recent visit date                     |     🧁     |     🧁     |   🧁   |
| Current relationship status                |     🧁     |     🧁     |   🧁   |
| Existing player information                |     🧁     |     🧁     |   🧁   |
| Timeline of relationship stages            |     ❌     |     🧁     |   🧁   |
| Individual chronological memories          |     ❌     |     ❌     |   🧁   |
| Individually identifiable memory records   |     ❌     |     ❌     |   🧁   |
| Related memories linked together           |     ❌     |     ❌     |   🧁   |
| Permanent individual relationship episodes |     ❌     |     ❌     |   🧁   |
| Permanent memories for holidays            |     ❌     |     ❌     |   🧁   |
| Permanent memories for birthdays           |     ❌     |     ❌     |   🧁   |
| Permanent memories for anniversaries       |     ❌     |     ❌     |   🧁   |

### Affection and Relationship Development
Personally, I think there's a pretty substantial difference between remembering that someone apologised to you and remembering _what they apologised for_. **V3 allows Natsuki to better connect those experiences together** and remember how things actually played out between the two of you, and to help you both grow as people.

| Feature                                                 | Vanilla JN | NMA v2.3.8 | NMA v3 |
| :------------------------------------------------------ | :--------: | :--------: | :----: |
| Current relationship progression                        |     🧁     |     🧁     |   🧁   |
| Recognition of an accepted confession                   |     🧁     |     🧁     |   🧁   |
| Outstanding apologies                                   |     🧁     |     🧁     |   🧁   |
| Pattern of affection by visit                           |     ❌     |     🧁     |   🧁   |
| Pattern of relationship progression                     |     ❌     |     🧁     |   🧁   |
| Chronological relationship-era history                  |     ❌     |     🧁     |   🧁   |
| Activity statistics within individual relationship eras |     ❌     |     🧁     |   🧁   |
| Permanent individual confession attempts                |     ❌     |     ❌     |   🧁   |
| Recorded confession outcomes                            |     ❌     |     ❌     |   🧁   |
| Individual memories of significant upsets               |     ❌     |     ❌     |   🧁   |
| Individual apology offers and outcomes                  |     ❌     |     ❌     |   🧁   |
| Apologies linked to their original incidents            |     ❌     |     ❌     |   🧁   |
| Individual upset resolution history                     |     ❌     |     ❌     |   🧁   |
| Permanent memories of relationship-tier transitions     |     ❌     |     ❌     |   🧁   |

### Storage and Data Protection
Turns out, giving a digital person an increasingly detailed recollection of potentially years of their life presents a few logistical problems. Who'd have thunk? I've put a pretty ridiculous amount of work into keeping your persistent from developing its own gravitational pull, **with additional safeguards in place should NMA encounter damaged records.**

| Feature                                      | Vanilla JN | NMA v2.3.8 | NMA v3 |
| :------------------------------------------- | :--------: | :--------: | :----: |
| Dedicated relationship continuity dictionary |     ❌     |     🧁     |   🧁   |
| Automatic historical record pruning          |     ❌     |     🧁     |   🧁   |
| Automatic monthly and seasonal archiving     |     ❌     |     🧁     |   🧁   |
| Compact completed visit records              |     ❌     |     🧁     |   🧁   |
| Individual memory expiration                 |     ❌     |     ❌     |   🧁   |
| Permanent episode storage                    |     ❌     |     ❌     |   🧁   |
| Individual memory duplicate prevention       |     ❌     |     ❌     |   🧁   |
| Memory record validation                     |     ❌     |     ❌     |   🧁   |
| Dedicated memory format migration            |     ❌     |     ❌     |   🧁   |
| Priority saving of permanent memories        |     ❌     |     ❌     |   🧁   |
| Compressed memory size diagnostics           |     ❌     |     ❌     |   🧁   |
| Memory processing performance diagnostics    |     ❌     |     ❌     |   🧁   |
| Automatic migration from NMA v2              |     ❌     |     ❌     |   🧁   |


---

> [!NOTE]
> This comparison concerns the information each version can retain or make available to compatible content. Some features require compatible companion submods, and individual memories depend on the information available when an experience occurs.
>
> Future dialogue can draw upon these memories as it's written. Installing v3 won't immediately give Natsuki unique dialogue for every experience she remembers. That's a different submod, hold your HORSES, PEOPLE

---

## Installation
1. [Back up your persistent data first.](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save)) I am going to keep saying this forever.
2. Download the latest release.
3. Copy `no_more_amnesia.rpy` into your Just Natsuki `submods/` folder.
4. Launch Just Natsuki.
5. It's already working. Ta-da!

## Uninstallation
1. [Back up your persistent data first.](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save)) I am going to keep saying this forever.
2. Copy `no_more_amnesia_uninstaller.rpy` into your Just Natsuki `submods` folder.
3. Launch Just Natsuki.
4. Open the Chat menu.
5. Navigate to new temporary chat category, "Debug".
6. Choose "I want to uninstall No More Amnesia".
7. Listen to Natsuki explain what's happening in-character, then confirm.
8. After her "Okay but for *real*, real?" spiel, confirm again.
9. Remove `no_more_amnesia.rpy` and `no_more_amnesia_installer.rpy` from your `submods` folder.

---

## Bug reports
You know the deal by now: bring receipts. If you run into a bug, please report an issue and include:

- what happened
- the traceback, if the game threw one
- what you were doing immediately before it happened
- literally anything and everything relevant
- your operating system
- what other submods you have installed

---

## Credits
- Team Salvato for Doki Doki Literature Club
- The Just Natsuki Team for building this crazy thing that submodding for is eating all my goddamn free time
- My beta testers (humanbean and others), willing to repeatedly close and reopen the game like a banging screen door in the name of science
- **And especially Wowm and Zombie_B**, who beta tested the *shit* out of this, everyone say hi Wowm and Zombie_B
