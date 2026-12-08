# Final Design Journal - by Olivia (Mars) Lapierre-Furtado
# Week 1

##  Topic 
Selected track: Games and Entertainment (G&E) - Bitten Ball

I chose this track for many reasons. I am interested in game design and want to work in the video game industry. The project combines game design and interface/UX design, which is something I am particularly interested in. - The dual-interface aspect makes the project more interesting than designing a standard single-screen application. There is a lot of room for visual/design experimentation while still having to solve practical UX problems.

## Design Pillars

- **Clarity**
    - Information should be immediately understandable.
    - Players should know what phase the game is in and what they are supposed to do.
    - Avoid unnecessary information on screen.
- **Glanceability**
    - Players should be able to understand important information quickly.
    - Especially important for the shared room display.
    - Large, readable information for timers, phases, alerts, etc.
- **Privacy**
    - Private player information must stay private.
    - Role information and secret actions should not be accidentally visible to other players.
    - The interface should minimize opportunities for screen-peeking.
- **Fast / Low-Friction Interaction**
    - Players shouldn't have to navigate through multiple menus to perform a simple game action.
    - Important actions should be quick and obvious.
    - Especially important during timed phases.
- **Feedback**
    - Every important player action should produce clear feedback.
    - Players should know when an action has been registered and what happens next.
    - Public and private interfaces should communicate changes in the game state clearly.
- **Support the Physical Game**
    - The interface should support the social/physical gameplay.
    - Players should still be looking at and interacting with each other.
    - The UI should only provide the information/actions that are needed.

## Initial User Assumptions 

- Players will have access to a smartphone or compatible handheld device.
- Players will be able to read and understand basic game instructions without needing constant assistance.
- Players will have different levels of familiarity with social deduction / hidden-identity games.
- Some players may be completely new to this type of game.
- Players will be distracted by:
    - other players
    - conversations
    - the physical environment
    - the shared screen
- Players will not want to spend a lot of time navigating menus during gameplay.
- Players will need to understand their private information without accidentally showing it to others.
- Players may be looking at their phones quickly rather than continuously.
- The shared display needs to be readable from different positions in the room.
- Players may make mistakes or tap the wrong thing, especially when actions are time-sensitive.
- The game may be played in a relatively loud / chaotic social environment.
- Players will probably have different levels of familiarity with the rules, so the interface may need to provide some contextual guidance.

# Week 2

## Design Pillars 

**1. Clarity**

- Information should be immediately understandable.
- Players should always know what phase the game is in and what they are expected to do.
- Avoid unnecessary information and visual clutter.

**2. Privacy & Discretion**

- Secret information should remain private.
- Role information and secret actions should not be accidentally exposed to nearby players.
- Important private interactions should require minimal attention and screen exposure.

**3. Fast & Glanceable Interaction**

- Players should be able to understand and act quickly.
- Important information should be readable at a glance.
- Common actions should require as few interactions as possible.

**4. Supporting the Physical Game**

- The interface should support the social/physical gameplay rather than replace it.
- Players should still be interacting with each other instead of staring at their phones.
- The UI should provide information and actions only when they are useful to the game.

## User Personas

### Persona 1 — Jane (Experienced Party-Game Player)

- Has played social deduction / hidden-role games before.
- Comfortable learning game rules and understanding game phases.
- Likely to understand the purpose of buttons/actions quickly.
- May expect the interface to be fast and not interrupt the social gameplay.
- Might become frustrated by:
    - unnecessary instructions
    - too many confirmation screens
    - slow navigation
    - information they already understand
- **Assumption:** This player will prioritize speed and minimal interaction once they understand the game.

### Persona 2 — Jason (New / Inexperienced Player)

- Has little or no experience with hidden-role/social deduction games.
- May need more explanation about their role and what they are supposed to do.
- Could be unsure about what different phases mean.
- More likely to hesitate before taking an action.
- Might become frustrated by:
    - unclear instructions
    - unfamiliar terminology
    - not knowing whether they are allowed/expected to act
    - being given too much information at once
- **Assumption:** This player will need contextual guidance without having the interface become overly complicated.

### Optional Persona 3 — Julia (Distracted / Casual Player)

- Comfortable with games but not necessarily paying close attention to the interface.
- Talking to other players, reacting to the game, eating/drinking, moving around, etc.
- May only look at their phone for a few seconds at a time.
- Could miss notifications or phase changes.
- Might accidentally show their screen to someone nearby.
- **Assumption:** This player needs important information to be immediately visible and actions to be quick and difficult to misunderstand.

## Feature List 

| Feature             | User Story                                                                                      | Interface     |
| ------------------- | ----------------------------------------------------------------------------------------------- | ------------- |
| Role Reveal         | As a player, I want to privately reveal my role so that I know my secret identity.              | Mobile        |
| Game Phase          | As a player, I want to know what phase the game is in so that I know what I should be doing.    | Mobile +Room  |
| Secret Action       | As a player with a special role, I want to perform my action quickly and privately.             | Mobile        |
| Timer               | As a player, I want to know how much time remains in the current phase.                         | Mobile + Room |
| Public Results      | As a player, I want to see the results of the previous phase without seeing secret information. | Room          |
| Accusations         | As a player, I want to participate in an accusation/vote.                                       | Mobile + Room |
| Vote                | As a player, I want to submit my vote privately.                                                | Mobile        |
| Vote Results        | As a group, we want to see the current vote results.                                            | Room          |
| Eliminated Players  | As a player, I want to know who has been eliminated.                                            | Room          |
| Action Confirmation | As a player, I want confirmation that my action was successfully submitted.                     | Mobile        |

## Detailed Features 



### Feature 1 — Role Reveal

**Hypothesis**

- Players need a way to see their secret role without accidentally revealing it to nearby players.
- A deliberate "press to reveal" interaction may make the privacy of this information clearer.
- The role information should be visually obvious once revealed.

**Questions to investigate**

- Should the role require a tap, press-and-hold, or another interaction?
- How much information should be shown immediately?
- Should the role automatically hide again?
- How can the interface discourage accidental screen exposure?

**Initial experiment**

- Create 2–3 very simple versions of the role reveal screen.
- Test which one makes the purpose/action clearest.

### Feature 2 — Game Phase / Timer

**Hypothesis**

- Players need to understand the current phase immediately.
- The current phase and remaining time should be among the most visually prominent pieces of information.
- The same game state needs to be communicated consistently across the mobile and room interfaces.

**Questions**

- How large should the timer be?
- Should the phase name or timer be the primary focus?
- What happens when the phase changes?
- Does the mobile interface need the same amount of information as the room display?

### Feature 3 — Secret Action

**Hypothesis**

- Special-role actions should be accessible with minimal navigation.
- The action should clearly communicate what will happen before the player commits.
- Players need confirmation after submitting the action.

**Questions**

- Should the action button be available immediately or only during the correct phase?
- Should there be a confirmation step?
- What happens after the action is submitted?
- How do we communicate that the action is complete without exposing it?

## User Flows 

![user flows](userflows.png)
 
# Week 3

## Production Updates 
New information from the production team clarified the core gameplay loop and introduced new technical/interface constraints. 

- Vampires target one guest per round through a conversion ritual. 
- The vampire vote must be unanimous for the ritual to succeed. 
- Players can only submit one target action per round. 
- Once a player submits an action, their mobile interface immediately locks into a static state. 
- The game repeats through five phases until either: all vampires are banished, or vampires equal or outnumber the surviving guests.

### Game Phases
**Phase 1 — Role Confirmation** 
- Every player presses and holds their mobile envelope for 3 seconds. 
- The game begins with exactly one Master Vampire. 
- All other players confirm as Ball Guests. 
**Phase 2 — Night / Secret Actions** 
- The room becomes silent and players look down at their phones. 
- Vampires select one guest to target. 
- Guests see a decoy mingling screen instead of an active action. 
**Phase 3 — Morning / Outcome** 
- The room is informed whether someone was turned during the night. 
- The identity of the victim is not publicly revealed. 
- The victim's phone silently changes their role from Guest to Vampire. 
**Phase 4 — Discussion** 
- Phones lock into a passive state. 
- Players discuss face-to-face and try to determine who became a vampire. 
- The location hint is used to help players identify who may have changed allegiance.
**Phase 5 — Exile Vote** 
- Surviving players use a quick mobile ballot to vote for one suspect. 
- The room display tallies the votes. 
- The room announces who was exiled and their status.

## Updated Design Considerations 
The new information introduces several important constraints: 
- **One action per round:** The interface must prevent players from changing or repeatedly submitting a target. 
- **Immediate lock after submission:** Players need clear feedback that their action has been registered and that the interface is intentionally locked. 
- **Different interfaces for different game states:** The mobile interface needs to change depending on the player's role and the current phase. 
- **Secret vs. public information:** The mobile interface handles private information while the room display communicates shared game information. 
- **Passive phases:** Not every phase should require interaction. The interface should clearly communicate when players are supposed to put their phones down and interact with each other. 
- **Role changes:** A player's role can change during the game without being publicly announced, so the mobile interface needs to communicate this privately. 
- **Unanimous vampire action:** The vampire interface needs to communicate whether their target selection has been submitted without revealing other vampires' choices.

## New Hypothesis — Locked Mobile State 
- Players need immediate and unambiguous feedback after submitting an action. 
- The locked state should make it obvious that the player's input was successfully registered. 
- The interface should not appear broken or frozen. 
- The player should understand that they are now supposed to wait rather than trying to interact with the screen. 
### Questions to investigate 
- How should the locked state visually communicate that the action was successful? 
- Should the interface show a confirmation message? - Should the submitted target remain visible? 
- How can the interface distinguish "waiting" from an error or frozen screen?

## Updated feature list

- Role reveal / confirmation (mobile)
- Game phase (mobile + room)
- Vampire target selection (mobile)
- One-time Action Lock (mobile)
- Guest Decoy Screen (mobile)
- Silent Role Change (mobile)
- Passive discussion state (mobile + room)
- Exile Vote (mobile)
- Vote Results (room)
- Conversion Ritual Outcome (room)
- Eliminated players (room) 
- Timer (mobile + room)

### Feature Prioritization

For the first prototype, I will focus on the core mobile interaction during the secret action phase rather than attempting to prototype every feature of the game. The first prototype will specifically explore:

- understanding the current phase
- understanding what action is required
- knowing how much time remains
- selecting a target or completing the guest's decoy interaction
- submitting one action
- receiving confirmation
- understanding the locked/passive state
- maintaining privacy between the different player roles
- understanding when players should stop interacting with their phones

## Prototype 1 — Secret Action

### Goal

The first prototype focuses on the Night / Secret Action phase and tests whether players can understand what they are supposed to do, complete their role-specific action, and understand what happens after submitting it.

The prototype includes both the vampire and guest experiences so that I can also test whether the different mobile interfaces allow vampires to make secret choices without making their actions obvious to other players.

### Research Questions

- Can players tell what phase of the game they are currently in?
- Can players understand what they are supposed to do during the Night phase?
- Can players complete their action without unnecessary steps or confusion?
- Can players tell how much time is remaining in the phase?
- Do players understand that their action has been successfully submitted?
- Do players understand why the interface becomes locked after submitting?
- Does the locked state look intentional rather than broken or frozen?
- Can players distinguish between an active phase and a passive/waiting phase?
- Does the shared room display communicate enough information without revealing private actions?
- Does giving guests a decoy interaction make the vampire action less obvious?

### Prototype Medium

The prototype is a clickable Figma wireframe containing:

- Private mobile interface for the Vampire
- Private mobile interface for the Guest
- Shared room display
- Night / Secret Action phase
- Action selection and confirmation
- Locked / waiting state
- Morning outcome
- Discussion phase

The prototype is intentionally low-fidelity and focuses on interaction, information hierarchy, privacy, and feedback rather than visual styling.

### Testing / Data Collection Strategy

Testers will independently explore the prototype and complete the Night phase from either the Vampire or Guest perspective. They will then complete a short questionnaire about their understanding of the interface.

The questionnaire will focus on measurable aspects of the prototype, including phase recognition, task clarity, timer visibility, action feedback, privacy, and the locked state. Open-ended questions will be used to identify anything that felt confusing or unclear.

Link to form: https://docs.google.com/forms/d/e/1FAIpQLSddidlZiQAa4tI5eX0CcE8QQuG_W0JWt6FROcbOBD3ZCjeipw/viewform?usp=publish-editor 

Link to Figma prototype 1: [https://www.figma.com/design/pKR3NFbXmUbMc8HmQBsQ16/Bitten-Ball---prototype-1?node-id=0-1&t=nSD9XygJpVyzA1Sp-1 ](https://www.figma.com/design/pKR3NFbXmUbMc8HmQBsQ16/Bitten-Ball---prototype-1?node-id=0-1&p=f&t=5O3hjs62sVIFHcjt-0)

# Week 4

## Design Review #1 

### Feedback 

Mostly positive feedback from the google forms, some constructive comments

Was there anything you found confusing or unclear?
- i would say for the timer, make it clear by adding an icon, as at first I thought that was the time on the phone.
If you could change one thing about the interface, what would you change?
- I would say maybe make the text slightly bigger but other then that the interface is translates well and leaves no confusion.
- I would stylize the icons and interface a little bit more to the theme!
- I want the phone and tv screen to feel more connected since the timer is on the tv but it is not on the phone and feels a little disconnected.

### Reflecting on the design review feedback 

Looking back at the feedback from the first design review, most of the comments were positive, particularly regarding the clarity and overall flow of the interface. However, a few suggestions stood out as things worth addressing in the next iteration:

- **Timer clarity:** One tester initially mistook the timer for their phone's actual time. Adding a clock or timer icon could make its purpose more immediately recognizable.
- **Text size:** Increasing the size of some text could improve readability.
- **Visual identity:** The icons and interface elements could be more stylized to better reflect the game's theme.
- **Connection between devices:** The mobile interface and shared room display felt somewhat disconnected, particularly because the timer appeared on the room display but not on the phone.

These comments made me realize that clarity isn't only about whether information is technically present, but also how quickly players can recognize and understand it. The visual design needs to communicate the game's atmosphere while maintaining a consistent experience across both devices.

# Week 5

This week I focused on exploring the visual language of Bitten Ball and establishing a more cohesive aesthetic for the interface. Following the production team's suggestion to dedicate some time to UI art and atmosphere, I wanted to develop a visual direction that reflected the high-society gothic gala setting of the game, while still keeping usability and clarity as priorities.

I experimented with different colour palettes, typography, and overall moods before settling on a darker and more atmospheric direction. The final palette uses different shades of burgundy, ranging from very dark tones that are almost black for backgrounds, to lighter burgundy shades for headers and important interactive elements. I paired these with off-white text for primary information and light grey for secondary information, creating contrast and a clearer visual hierarchy without introducing too many competing colours.

For typography, I chose **Lora** for a more elegant, traditional feel, paired with **Inter** for its readability and clean, modern appearance. I wanted the combination to reflect the atmosphere of a gothic ball without making the interface feel overly decorative or difficult to navigate.

Overall, I aimed for something that feels dark, polished, and atmospheric, but still relatively clean and easy to understand. I also wanted the visual style to feel appropriate to the game's setting without letting the aesthetic get in the way of the actual gameplay.

## Goals for Next Week

Moving forward, I want to start incorporating the feedback from the first design review into the prototype while continuing to develop the new visual direction.

- Apply the updated colour palette and typography consistently across the mobile and room interfaces.
- Improve the visual hierarchy and increase text sizes where necessary.
- Introduce more thematic styling to icons and interactive elements.
- Make the timer more recognizable by adding a visual indicator and exploring how it could be represented on both devices.
- Improve the visual relationship between the mobile interface and shared room display so they feel like parts of the same game experience.

The next step will be to bring these visual decisions into the prototype and prepare for the second design review, with a greater focus on the aesthetic, readability, and overall clarity of the interface.

# Week 6

## Prototype Development

This week was primarily dedicated to developing the updated prototype for the second design review. After establishing a visual direction last week, I started applying the new visual identity throughout the interface, moving away from the earlier grayscale wireframes and towards a more complete and cohesive design.

I incorporated the darker burgundy colour palette, off-white and grey text, and the typography choices from the previous week. I also worked on making the different interface elements feel more connected to the atmosphere of the game, particularly through the use of colour, typography, buttons, and icons. The goal was to create something that felt more polished and atmospheric while keeping the overall layout relatively clean and easy to navigate.

Alongside the visual changes, I revisited the feedback from the first design review and made adjustments to address the main points raised by testers:

- **Timer clarity:** Added clearer visual indicators to help distinguish the in-game timer from the phone's actual time.
- **Text readability:** Adjusted text sizes and visual hierarchy to make important information easier to identify.
- **Thematic elements:** Introduced more visual styling to icons and interface elements to better reflect the game's gothic gala setting.
- **Device consistency:** Worked on making the mobile interface and shared room display feel more visually connected, rather than like two separate interfaces.

I also expanded the prototype beyond the initial Secret Action flow, developing more of the game's screens and interactions to give testers a better sense of the overall experience. This helped me consider how the visual identity would carry across different phases of the game, rather than designing each screen individually.

## Preparing for Design Review 2

With the updated prototype coming together, I started preparing the materials for the second design review. Compared to the first review, which focused more on the basic interactions and understanding of the gameplay, I wanted this round of testing to focus more on the visual design and how effectively it communicates information.

I put together a new user survey with questions addressing the overall aesthetic, visual hierarchy, readability, and consistency across screens. I also included open-ended questions to give testers the opportunity to point out anything that felt confusing or suggest improvements that I might not have considered.

I tried to make the survey more varied than the first one, using a combination of multiple-choice questions, rating scales, and short written responses. This should hopefully provide more useful feedback without making the survey too repetitive or unnecessarily long.

## Goals for Next Week

After completing the second design review, I want to:

- Review and organize the feedback collected from testers.
    
- Identify recurring comments and areas that still need improvement.
    
- Evaluate whether the updated visual identity improves readability and overall clarity.
    
- Make any necessary adjustments to the prototype based on the results.
    
- Continue refining the relationship between the mobile interface and shared room display.
    

The main goal is to evaluate whether the new visual direction successfully balances the atmosphere of the game with the practical needs of its interface.

# Week 7
## Design Review #2

**Prototype #2**

Editor view: https://www.figma.com/design/c0U4xGBZQ3LboJ6yuYjN33/Bitten-Ball-prototype-2?node-id=0-1&t=lnwKiHoAMx1wTlIn-1

Flow view: https://www.figma.com/proto/c0U4xGBZQ3LboJ6yuYjN33/Bitten-Ball-prototype-2?node-id=4-17545&t=DNu3JijEEHtNw19C-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=4%3A17545 

Google forms survey: https://docs.google.com/forms/d/e/1FAIpQLSfPgxUA0QuG_I2XnJnnB2fJioMLX_Hxjs6LJVmJXJFL7HVGag/viewform?usp=dialog 

# Week 8

Following the previous development stage, I started looking more closely at the overall gameplay experience and identifying areas where the interface could provide better support for players. While the existing prototype communicated the individual phases and actions, I realized that understanding each screen does not necessarily mean understanding how the entire game progresses.

One of the main concerns raised during discussions and feedback was that new players might struggle to understand the gameplay loop, particularly if they were unfamiliar with social deduction games. Players need to understand not only what they are currently doing, but also how each phase connects to the next and what they can expect throughout a round.

A few areas stood out as opportunities for improvement:

- **Phase transitions:** Players should have a clearer understanding of where they are in the overall game sequence and what comes next.
- **Onboarding:** New players may need additional guidance before starting, especially when learning the different roles and game mechanics.
- **Player identification:** Using generic player numbers can make it harder to follow interactions and remember who is who. Customizable names or thematic aliases could make the experience more engaging.
- **Visual communication:** The interface could rely more on visual indicators, icons, and other visual cues instead of depending entirely on written instructions.

## Feature Prioritization

After considering these points, I explored a few possible additions to the prototype. I wanted to prioritize features that would directly improve the player experience without introducing unnecessary complexity or changing the core gameplay.

Three improvements became the main focus:

**1. Phase Progression Indicator**

I decided to explore a visual indicator showing the different stages of the game. Although the current interface identifies the active phase, players do not necessarily have a clear overview of the full sequence. A progression indicator could help them understand where they are in the round, which phases have already happened, and what comes next.

**2. Tutorial / How to Play**

I also decided to introduce an optional tutorial for players who are unfamiliar with the game. Rather than relying on players to learn the rules while playing, a short introduction could explain the purpose of the game, the different phases, and the basic responsibilities of each role. This would hopefully reduce confusion once the actual game begins.

**3. Additional Special Role — The Knight**

Another possibility was to introduce a protective role to add another layer of strategy to the game. I decided to develop this idea further by introducing the Knight, a guest who can secretly protect another player from being converted during the night. This adds an additional interaction to the existing gameplay without requiring a major change to the overall game structure.

I also considered other possible additions, such as player nicknames and location-based mechanics. However, I wanted to avoid expanding the scope too much. In particular, introducing locations would require additional gameplay rules and interactions. I therefore decided to focus on the progression indicator, tutorial, and Knight role as the main improvements for the next iteration.

## Design Decisions

These three features address different aspects of the experience:

- The **phase progression indicator** focuses on helping players understand the structure and progression of the game.
- The **tutorial** focuses on making the game more accessible to new players and explaining the gameplay before they participate.
- The **Knight role** focuses on expanding the gameplay itself by introducing another secret action and creating additional strategic possibilities.

An important consideration was ensuring that these additions would work across the two interfaces without compromising their existing purposes. The mobile interface should continue to handle private information and individual actions, while the shared room display should communicate public information and support the group experience.

## Goals for Next Week

- Implement the phase progression indicator on both the mobile and shared room interfaces.
- Develop an optional tutorial explaining the main gameplay loop and different roles.
- Introduce the Knight as a new special role, including its private action and restrictions.
- Make sure the new features remain consistent with the existing visual identity and interface structure.
- Review the overall prototype to identify any smaller usability or visual improvements that could be made alongside these additions.
# Week 9

## Prototype Development — Major Feature Improvements

This week I focused on implementing the three main features identified during the previous design stage: the phase progression indicator, the tutorial, and the new special role, the Knight.

The main objective was to improve the overall understanding of the game while adding more depth to the experience. I wanted these additions to feel like natural extensions of the existing prototype rather than separate features that would make the interface more complicated.

### 1. Phase Progression Indicator

One of the main additions was a visual phase progression indicator, implemented on both the mobile interface and the shared room display.

Previously, the interface communicated the current phase, but players did not have a clear visual overview of how the different phases connected. I wanted to make the overall gameplay loop easier to understand without requiring players to remember the sequence themselves.

The indicator follows the main gameplay sequence:

- Night
- Morning
- Discussion
- Exile Vote
- Night (the beginning of the next round)

The current phase is highlighted, completed phases are visually subdued, and upcoming phases remain visible. This allows players to understand their position in the game at a glance.

I also wanted the indicator to remain consistent across both devices. Since the mobile interface and shared room display are part of the same experience, displaying the same progression information helps reinforce the connection between them.

An important design decision was to only display the progression indicator during the active gameplay phases. I excluded the role attribution, tutorial, recap, and end-game screens because these are separate moments rather than part of the repeating gameplay loop. This keeps the indicator relevant and prevents it from becoming unnecessary visual clutter.

### 2. Tutorial / How to Play

I also introduced an optional tutorial to help players understand the game before starting.

One of the problems I wanted to address was the possibility that inexperienced players might understand their individual actions but still feel uncertain about how the overall game works. The tutorial therefore introduces the main mechanics in a more structured way, breaking the information into smaller sections rather than presenting all the rules at once.

The tutorial covers:

- **Introduction:** Explains the general objective of the game.
- **Private Information:** Explains the purpose of the mobile interface and the importance of keeping role information secret.
- **Night:** Introduces the secret vampire action and the guest decoy interaction.
- **The Knight:** Explains the protective role and its special ability.
- **Morning & Discussion:** Explains how the outcome of the night is communicated and how players discuss possible suspects.
- **Exile Vote:** Explains how players privately vote and how the results are presented.
- **Game Progression:** Summarizes the repeating gameplay loop and the conditions that determine the end of the game.

I wanted the tutorial to be relatively short and easy to navigate. Players can move through the different sections at their own pace, rather than being forced to read a long explanation before playing.

The addition of the Knight also meant that the tutorial needed to explain this new role so that players could understand its purpose and limitations before encountering it during a game.

### 3. New Special Role — The Knight

The third major addition was the Knight, a protective role assigned secretly to one of the guests at the beginning of the game.

The Knight introduces a new nightly action: choosing one other player to protect from vampire conversion. The Knight cannot protect themselves or choose the same player two nights in a row.

If the vampires target the protected player, the conversion fails and nobody is turned that night. Otherwise, the normal conversion process continues.

I wanted to keep this interaction private, following the same design principles already established for the other special actions. The Knight performs their selection through their own mobile interface, and the shared room display does not reveal the Knight's identity or who was protected.

There were a few important considerations when integrating this role:

- The Knight needs a dedicated private role-reveal screen.
- Their protection action should only be available during the Night phase.
- The interface should prevent them from selecting themselves or protecting the same player on consecutive nights.
- Once submitted, their action should lock in the same way as the other secret actions.
- If the Knight is converted, they lose their protective ability and become a regular vampire.

I also wanted the role to fit naturally into the existing visual identity. I kept the same dark, elegant aesthetic and used the same general interaction patterns as the other roles so that the Knight would feel like part of the game rather than an entirely separate interface.

## Reflection

Overall, these additions helped move the prototype beyond simply demonstrating individual interactions. The interface now provides more support for understanding the game as a complete experience, from learning the rules before playing to following the progression of each round.

I think the phase progression indicator and tutorial are particularly important because they address two different aspects of the same problem: understanding what is happening now and understanding how the game works as a whole. The Knight, meanwhile, adds another layer to the gameplay while giving me an opportunity to explore how a new role and its secret interaction can be integrated into the existing interface.

One thing I had to keep in mind throughout development was avoiding unnecessary complexity. Each new feature needed to serve a clear purpose and remain consistent with the original design pillars, particularly clarity, privacy, and supporting the physical game.

# Week 10

## Design Review #3

**Prototype #3**

Editor view: https://www.figma.com/design/9I0OBNFs6BNhQ0A5hVuHTu/Bitten-Ball---prototype-3?node-id=0-1&t=TlwFFoJqTEaG9T4n-1

Flow view:

Prototype A: 
https://www.figma.com/proto/9I0OBNFs6BNhQ0A5hVuHTu/Bitten-Ball---prototype-3?node-id=1-2147&t=faWn3gLorWBNTcvm-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2147

Prototype B: 
https://www.figma.com/proto/9I0OBNFs6BNhQ0A5hVuHTu/Bitten-Ball---prototype-3?node-id=12-4020&t=uMhFtJWDZR063RJ5-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=12%3A4020&show-proto-sidebar=1

Google forms survey: https://docs.google.com/forms/d/e/1FAIpQLSeWLbi2f2H8rX8IPhItGkufran5K2P0C32wA1lIVwM1g3lxZg/viewform?usp=dialog 

## Feedback and Reflection

For the third design review, I presented two versions of the prototype. 
At this stage, the project included a much more complete gameplay experience, with the tutorial, phase progression indicator, and Knight role added to the original interactions.

The feedback was generally positive, particularly regarding the completeness of the prototype, the two different interface versions, and the overall visual identity. 
The feedback also helped me identify some areas that could still be improved:

- _More thematic elements:_ Some parts of the shared room display could use more visual details to better communicate the atmosphere and setting of the game.
- _Game identity:_ Although the interface was clear and organized, some elements still felt more like a standard application than an actual game experience.
- _Visual direction:_ Version B was noted as having more energy, which encouraged me to explore that direction further.

One thing I took away from this review was that having a consistent visual identity does not necessarily mean that the interface fully communicates the personality of the game. 
The mobile interface and shared display were becoming more cohesive, but I still wanted the overall experience to feel more immersive and connected to the gothic ball setting.

The feedback also encouraged me to think beyond the individual screens and consider how the interfaces work together as one experience. 
I decided to focus my final iteration on strengthening the atmosphere, especially on the shared room display, 
while keeping the interactions and information hierarchy that had already been established.

# Week 11

## Final Prototype Development 

Following the third design review, I focused on refining the prototype and bringing the different parts of the experience together. 
Rather than introducing several new gameplay features, I wanted to use this stage to improve the overall presentation, visual consistency, 
and connection between the mobile interface and shared room display.

### 1- Refining the visual direction

Based on the feedback from the previous review, I decided to continue developing Version B, which had a stronger visual direction and felt more energetic. 
I experimented further with its appearance, moving towards a darker red and burgundy palette to create a more distinctive gothic atmosphere.

I wanted the interface to feel less like a standard application and more like a game set during an elegant, eerie vampire ball. 
I therefore explored ways to introduce more atmosphere through colour, backgrounds, decorative details, and visual hierarchy, while keeping the text and interactive elements readable.

I also wanted to make sure that the visual direction remained consistent across the different screens rather than having the mobile interface and shared display feel like separate products.

### 2- Developing the shared room display

One of my main priorities was improving the large shared-screen interface. Since the mobile interface already handled private information and individual actions, 
I wanted the shared display to feel like the public-facing part of the same game world.

I explored a more atmospheric presentation using a castle background, darker colours, and stronger visual hierarchy. 
I also worked on making the information readable from a distance, particularly phase titles, instructions, timers, and important game results.

An important consideration was maintaining the separation between public and private information. 
The shared display should communicate the current phase and relevant outcomes without revealing secret roles, vampire selections, or the Knight's protection choice.

I also wanted the timers and phase information to feel consistent between the two interfaces. 
The goal was to make it clear that both screens were communicating the same game state, even though they serve different purposes.

### 3- Final interaction and presentation details

Alongside the visual refinements, I worked on a few smaller details to make the prototype feel more complete:

- Added a return-to-start option so the prototype could be restarted more easily.
- Added a final sign-off screen after the last game results to clearly communicate that the experience had ended.
- Explored subtle transitions and animations to make phase changes and important results feel more polished.
- Continued refining the relationship between the mobile screens and their corresponding shared-screen states.

I wanted these additions to improve the overall experience without changing the core gameplay or adding unnecessary interactions. 
The goal was to make the prototype feel more cohesive and complete, rather than simply adding more features.

## Reflection

This final development stage was mostly about finding the right balance between visual atmosphere and usability. 
The earlier versions had established the basic structure and interactions, 
but the feedback from the third review made me realize that the presentation could do more to communicate the identity of the game.

I also found that designing the shared display required a different approach from designing the mobile interface. 
The phone screens need to prioritize private information and quick interactions, while the shared display needs to communicate information clearly to an entire room. 
Making both interfaces feel connected without giving them identical layouts was an important part of the final refinement.

# Week 12

## Final Presentation

For the final presentation, I focused on showing the development of Bitten Ball throughout the project, 
from the initial low-fidelity prototype to the more complete final direction.

Rather than presenting every screen individually, I wanted to highlight the main design decisions and how they evolved through experimentation, testing, and feedback. 
I prepared a short walkthrough of the prototype to demonstrate how the mobile and shared room interfaces work together.

I also wanted to show some of the visual exploration that took place throughout the project, including the different colour palettes, typography choices, and changes to the overall aesthetic. 
Comparing the earlier grayscale prototype with the final gothic direction helped demonstrate how the visual identity developed over time.

## Final Outcome

The final prototype brings together the main features developed throughout the semester:

- A private mobile interface for role information, secret actions, and individual voting.
- A shared room display for public game phases, instructions, timers, and results.
- An optional tutorial to introduce the game and its mechanics.
- A phase progression indicator to help players follow the gameplay loop.
- The Knight role and its private protective action.
- A consistent visual identity inspired by the gothic vampire-ball setting.

One of the main goals throughout the project was to make sure that the two interfaces supported each other without compromising their different purposes. 
The mobile interface handles private interactions, while the shared display helps guide the group through the experience. 
I wanted the technology to support the physical and social aspects of the game rather than distract from them.

# Final Reflection

Looking back at the project, one of the biggest things I learned was how much a design can change through experimentation and feedback. 
My initial focus was mainly on getting the interactions and information hierarchy right. 
As the project developed, I spent more time exploring the visual identity, improving the overall gameplay flow, and thinking about how the different interfaces work together.

The design reviews were especially useful because they helped me identify problems that I might not have noticed while working on the prototype myself. 
Some changes were relatively small, such as improving timer clarity and text readability, while others led to larger additions 
like the tutorial, phase progression indicator, and Knight role.

I also enjoyed having the opportunity to experiment with different visual directions rather than settling on the first aesthetic I explored. 
This helped me understand how visual design can contribute to the identity and atmosphere of a game while still needing to serve practical usability goals.

Overall, Bitten Ball allowed me to explore the relationship between game design and interface design, 
particularly in a project where two different interfaces need to communicate with each other. 
I am happy with how the project evolved from a simple interaction-focused prototype into a more complete and visually developed game experience.

## Final Prototype

**Final figma prototype:** [Bitten Ball - flow start](https://www.figma.com/proto/JKyNmWv2yW6wt0I4uhbQ6K/Bitten-Ball---Final-Prototype?node-id=19-32&t=yx7ks1CaiQp6eHG7-1&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=19%3A32)

**Final figma prototype - editor view:** [Bitten Ball - editor](https://www.figma.com/design/JKyNmWv2yW6wt0I4uhbQ6K/Bitten-Ball---Final-Prototype?node-id=0-1&t=wWdtcJ23beMHR5To-1)

**Pitch slides:** [Bitten Ball - Pitch](https://docs.google.com/presentation/d/1EbhZVRg4MUXuLaEQo8ohXJ5CcEneN0Q8471jRwOxHjc/edit?usp=sharing)

