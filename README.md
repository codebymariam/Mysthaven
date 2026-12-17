<h1 align="center">M Y S T H A V E N</h1>
<p align="center"><em>Trust no one. Uncover the truth. Survive the manor.</em></p>

<p align="center">
  <a href="https://mariam04.itch.io/mysthaven"><img src="https://img.shields.io/badge/Play_now-itch.io-fa5c5c?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Play now on itch.io"></a>
</p>

<p align="center">
  <a href="#gameplay">Gameplay</a> · <a href="#room-tasks">Tasks</a> · <a href="#hci-design">HCI design</a> · <a href="#from-storyboard-to-game">Storyboard</a> · <a href="#usability-testing">Usability testing</a> · <a href="#documentation">Docs</a> · <a href="#team">Team</a>
</p>

<p align="center"><a href="https://mariam04.itch.io/mysthaven"><img src="https://img.itch.zone/aW1nLzMyMzEyMzExLnBuZw==/original/IQwFew.png" width="680" alt="Mysthaven cover art showing a moonlit gothic manor"></a></p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6-222222?logo=unity&logoColor=white" alt="Unity 6">
  <img src="https://img.shields.io/badge/C%23-scripts-512BD4" alt="C#">
  <img src="https://img.shields.io/badge/WebGL-browser-990000?logo=webgl&logoColor=white" alt="WebGL">
  <img src="https://img.shields.io/badge/Players-4--8_online-6b4fa0" alt="4 to 8 players online">
</p>

## Enter the manor

Mysthaven is a gothic social-deduction game for **4–8 players**. Explore a candlelit manor, solve room puzzles, face supernatural threats, and decide who to trust before the next vote.

| Rooms | Tasks | Characters | Rewards |
| :---: | :---: | :---: | :---: |
| **15** | **33** | **9** | **76** |

## Gameplay

| | |
| --- | --- |
| **Explore the manor** <br> Move through 15 interconnected rooms and use the map to track your location. | **Complete tasks** <br> Light chandeliers, decode runes, and repair the manor’s machinery. |
| **Discover characters** <br> Choose a character at the lobby mirror and use their ability to help your side. | **Survive the threats** <br> Watch for Veil enemies, report discoveries, and decide whom to eject. |

[Host or join a match](docs/HOW_TO_PLAY.md) · [Controls](docs/HOW_TO_PLAY.md#controls) · [Meet the cast](docs/CHARACTERS.md) · [Explore Veil enemies](docs/ENEMIES.md)

## Room tasks

Every task belongs to its room and uses the objects you'd expect there. You play it with your hands: drag a flame, fit a broken crest, turn clock hands, plug in cables.

<table>
<tr>
<td width="33%"><img src="docs/images/tasks/01-light-the-chandeliers.jpg" alt="Light the Chandeliers task"></td>
<td width="33%"><img src="docs/images/tasks/02-restore-the-crest.jpg" alt="Restore the Crest task"></td>
<td width="33%"><img src="docs/images/tasks/04-decode-the-cipher.jpg" alt="Decode the Cipher task"></td>
</tr>
<tr>
<td align="center"><b>Light the Chandeliers</b><br><sub>Grand Hall · carry the flame from the torch to each wick</sub></td>
<td align="center"><b>Restore the Crest</b><br><sub>Grand Hall · fit each piece into the gap of the same shape</sub></td>
<td align="center"><b>Decode the Cipher</b><br><sub>Library · the symbol key stays on screen while you translate</sub></td>
</tr>
<tr>
<td><img src="docs/images/tasks/16-synchronize-the-clock.jpg" alt="Synchronize the Clock task"></td>
<td><img src="docs/images/tasks/18-reconnect-cctv.jpg" alt="Reconnect CCTV task"></td>
<td><img src="docs/images/tasks/26-repair-wiring.jpg" alt="Repair Wiring task"></td>
</tr>
<tr>
<td align="center"><b>Synchronize the Clock</b><br><sub>Clock Tower · drag the hands, or use the + and − buttons</sub></td>
<td align="center"><b>Reconnect CCTV</b><br><sub>Security · cables match by colour <i>and</i> symbol</sub></td>
<td align="center"><b>Repair Wiring</b><br><sub>Maintenance · every terminal is labelled with its colour</sub></td>
</tr>
</table>

[All 33 tasks by room](docs/TASK_REFERENCE.md) · [Task screenshots](task-screenshots/) · [How each task gives feedback and lets you recover](docs/task-design-reference.md)

## HCI design

Mysthaven was built for **COSC 452 Human-Computer Interaction**. The course puts usability and interaction quality ahead of technical complexity, so every design decision in the game traces back to something we learned. We followed a user-centred design process:

| 1 · Users | 2 · Tasks | 3 · Sketch | 4 · Build | 5 · Test and improve |
| --- | --- | --- | --- | --- |
| Target users, context of use and three personas | User scenarios and a task analysis of reporting and voting | A 16-frame low-fidelity storyboard of a full match | An interactive Unity 6 prototype that runs in the browser | A usability test with five players, then redesigns |

### Who we designed for

Our main players are 16–30-year-olds who play online with friends in groups of 4–8, plus newcomers those friends invite. They play short evening matches, often with a voice app open, and sometimes in a shared room where talking out loud is awkward.

| Persona | What they need | What we built |
| --- | --- | --- |
| **Noura, 19 · The newcomer**<br><sub>Casual mobile gamer, new to social deduction</sub> | Plain words, time to read, clicking instead of dragging | A one-screen role reveal, task panels that restate the goal, and buttons as an alternative to dragging in tasks like the Clock |
| **Khalid, 24 · The veteran**<br><sub>400+ hours of social deduction games</sub> | Hotkeys, a HUD he can scan quickly, fast restarts | Hotkeys for the main actions, private ability feedback he can bluff about, and a quick return to the same lobby |
| **Yousef, 21 · The explorer**<br><sub>Plays for the lore; red–green colour blind</sub> | Colour paired with shapes or text, clues in the world | Colour-plus-symbol CCTV cables, labelled wire terminals, and the hidden character Dr. Sajid to discover |

### From storyboard to game

Before building anything, we sketched a whole match on paper in 16 frames: main menu, joining a room, choosing a character, host settings, the crew and impostor views, a task, being eliminated, reporting a body, the meeting, voting, the ejection and the results.

<table>
<tr>
<td width="50%"><a href="docs/images/storyboard-page-1.png"><img src="docs/images/storyboard-page-1.png" alt="Storyboard page 1: main menu, play screen, join with code, character select, lobby, host settings, crew and impostor match start"></a></td>
<td width="50%"><a href="docs/images/storyboard-page-2.png"><img src="docs/images/storyboard-page-2.png" alt="Storyboard page 2: Restore the Crest task, impostor kill, elimination, body found, meeting, vote confirmation, ejection and results"></a></td>
</tr>
<tr>
<td align="center"><sub>Frames 1–8 · menus, lobby and match start</sub></td>
<td align="center"><sub>Frames 9–16 · a task, a kill, the meeting, the vote and the results</sub></td>
</tr>
</table>

**Sketch vs. final game.** The paper version of Restore the Crest already had the parts that made it into the game: a reference picture, draggable fragments, a pieces counter and a Reset button.

| Low-fidelity storyboard | Final game |
| :---: | :---: |
| <img src="docs/images/storyboard-restore-crest.png" width="420" alt="Hand-drawn sketch of the Restore the Crest task"> | <img src="docs/images/tasks/02-restore-the-crest.jpg" width="300" alt="Restore the Crest task in the final game"> |

Other decisions we made on paper that are in the game:

- **A faded background behind windows**, so the task or result in front is what you look at (figure–ground).
- **A confirm step before a vote**, because "you cannot change your vote after confirming" (error prevention).
- **Walking up to the lobby mirror to change character**, which maps the action to a place in the world (mapping).
- **Game settings for the host only**, so guests can't change the rules (constraints).

### What we learned, and where it is in the game

**Nielsen's 10 usability heuristics**

| Heuristic | In Mysthaven |
| --- | --- |
| 1 · Visibility of system status | Task and crew progress, ability unlock progress, cooldowns, health, the meeting timer and who can hear you |
| 2 · Match with the real world | Tasks use familiar objects: clock hands, cables, a pantry list, a torn record |
| 3 · User control and freedom | Close and Reset in task windows, Esc, Cancel before a vote is confirmed, and Skip |
| 4 · Consistency and standards | Every task window has the same title, steps and footer; powers sit in equal slots with their keys |
| 5 · Error prevention | Votes need confirming, eliminated players can't be picked, and the Cipher's Confirm stays off until every box is filled |
| 6 · Recognition rather than recall | Room names, visible goals, key labels, and the Cipher's symbol key always on screen |
| 7 · Flexibility and efficiency | Hotkeys for experienced players; type or click in the Cipher; drag or use buttons on the Clock |
| 8 · Aesthetic and minimalist design | The HUD keeps the middle of the screen clear and puts secondary options in the Esc menu |
| 9 · Recognise, diagnose and recover from errors | The Cipher shows which letters are wrong, the Clock says which hand is off, and a wrong crest piece returns to the tray |
| 10 · Help and documentation | The Survival Guide, the role reveal, key prompts and step-by-step task instructions |

**Other ideas from the course**

| Idea | In Mysthaven |
| --- | --- |
| **Mapping** · Norman | Clock hands move around the dial, and feedback appears next to the object it's about |
| **Constraints** · Norman | Only valid actions work: a crest piece can't lock into the wrong gap, and dead players can't be voted for |
| **Closure** · Shneiderman | Each task ends with a success state, the ejection screen closes the vote, and the results screen explains who won and why |
| **Gestalt grouping** · Cognition | Key badges sit next to their actions, and instructions sit next to their task |
| **Mental models** · Cognition | Testers assumed everyone could hear them, so the voice panel now shows who's in earshot |
| **Working memory** · Cognition | References stay on screen, so players spend their memory on finding the impostor, not on remembering the puzzle |
| **Accessibility** · Perception | Colour is always paired with a symbol or text; text chat for players without a mic; keyboard on desktop and touch on iPad |
| **Playability** · Game evaluation | A vote timer keeps meetings moving, and a shared limit on enemy releases keeps matches fair |

More detail: [HCI design](docs/HCI_DESIGN.md) · [Phase 1 goals and task redesigns](docs/PHASE_1_ALIGNMENT.md)

## Usability testing

We ran a formative usability test in class with five players from another team. They played real tasks while thinking aloud; we observed, timed each task and asked questions afterwards. Each attempt was scored 2 (done alone), 1 (done after a hint) or 0 (not done), and rated for ease from 1 (very easy) to 5.

| Measure | Result |
| --- | ---: |
| Participants | 5 |
| Task attempts that applied to the player's role | 22 |
| Completed without help | **20/22 (90.9%)** |
| Completed with help allowed | 22/22 |
| Average ease rating | **1.05 / 5** (1 = very easy) |

**What we saw, and what we changed**

| What we saw | What we changed | Principle |
| --- | --- | --- |
| 2 of 5 testers thought players far away could hear them | The voice panel shows who is in earshot | Visibility, mental models |
| One player could hold up a whole meeting by not voting | A 30-second vote timer; missing votes count as Skip | Pacing |
| An impostor could release enemies again and again | Two releases per match, shared by all impostors | Fairness |
| The host had no way to hand over the game | Host handoff is planned | User control |

> [!NOTE]
> This was a small, early test to guide the design. We haven't re-tested the changes with players yet, and testing on more devices is still to do. [Methods and limitations](docs/USABILITY_TESTING.md)

## Documentation

| For players | For design reviewers |
| --- | --- |
| [How to play and controls](docs/HOW_TO_PLAY.md) | [HCI design](docs/HCI_DESIGN.md) |
| [Characters](docs/CHARACTERS.md) and [Veil enemies](docs/ENEMIES.md) | [Usability testing](docs/USABILITY_TESTING.md) |
| [Room task catalog](docs/TASK_REFERENCE.md) | [Phase 1 goals and task redesigns](docs/PHASE_1_ALIGNMENT.md) |
| [Progression and rewards](docs/PROGRESSION.md) | [Task feedback and recovery](docs/task-design-reference.md) |

## Team

**Mariam Alshehhi · Latifa Alnuaimi · Alhoor Alhosani · Fakhera Alhassani · Meera Aldarmaki**

Built for COSC 452 Human-Computer Interaction, Fall 2026.
