# Digital Wellbeing

**A first-person Android game about healthier digital habits at work, built with Unreal Engine 5 and Blueprints.** The player moves around an office, talks with colleagues and chooses what to answer, in seven stages and eight languages. I designed and developed the game for Innovation Hive, which published it on Google Play as part of the European project DigiWell.

<p align="center">
  <img src="docs/images/dialogue.webp" width="100%" alt="First-person view of an office where Margaret talks about stress from constant notifications">
</p>

[My contribution](#my-programming-contribution) · [The Blueprints](#the-blueprints-and-their-tasks) · [A conversation as a behaviour tree](#a-conversation-as-a-behaviour-tree) · [States of the game](#the-states-of-the-game)

<table>
  <tr><th align="left" scope="row">Role</th><td>Game Developer, for Innovation Hive</td></tr>
  <tr><th align="left" scope="row">Period</th><td>February to August 2023, last update in August 2024</td></tr>
  <tr><th align="left" scope="row">Built with</th><td>Unreal Engine 5.3, Blueprints, behaviour trees</td></tr>
  <tr><th align="left" scope="row">Platform</th><td>Android</td></tr>
  <tr><th align="left" scope="row">Languages</th><td>Bulgarian, Danish, English, French, Greek, Italian, Spanish, Swedish</td></tr>
  <tr><th align="left" scope="row">Status</th><td>Completed, published on Google Play, more than 1,000 downloads</td></tr>
</table>

> [!NOTE]
> This repository is a case study. The project files are not included, because the game was developed for Innovation Hive and contains commercial packs that may not be passed on. The game was built entirely with Blueprints, the visual programming language of Unreal Engine. This page describes their structure, their logic and the flow of the data.

## The game

DigiWell is a European vocational training project about the healthy use of technology at work. The game had to run on the phone, the device it refers to, so I developed it for Android. It takes place in an office, among colleagues, where digital habits at work are formed.

A colleague speaks, the player chooses one of three answers and the conversation continues accordingly. Each of the seven stages has its own conversation and its own ending. An answer gives 10, 20 or 30 points, and after the seventh conversation a feedback screen shows the total with a text that depends on it.

A short introduction with a moving camera shows the office before the game begins, and icons on the screen show what the player has completed.

<p align="center">
  <img src="docs/images/corridor.webp" width="49%" alt="The 3D corridor with doors, wall lamps and an armchair">
  <img src="docs/images/progress.webp" width="49%" alt="Achievement list with the progress of each topic">
</p>

## My programming contribution

| Part of the game | What I developed | Technical implementation |
|---|---|---|
| Dialogue system | Lines, questions, choices and the outcome of each answer | Behaviour trees with four types of steps and one type of condition, and a blackboard for the data of the conversation |
| Seven stages | A conversation and an ending for each stage | One tree for each colleague, with the same types of steps in all of them |
| Interaction | The start of a conversation with a colleague | A box trace in front of the player, a Blueprint interface and a message on the HUD |
| Interface | HUD, achievements, pause menu and language selection | Widgets that react to events, and a game instance that keeps the total of all conversations |
| Languages | The game in eight languages | The localisation system of the engine, with a string table and one file for each language |
| Android | The optimisation of the graphics for phones and the version for Android | Rendering settings for mobile devices, a virtual joystick and touch input |

The characters, the sky and most of the scenery are third-party assets. The achievement system and the component that keeps the score are ready-made plugins. The educational project on which the game is based belongs to the partners of DigiWell.

## The Blueprints and their tasks

```mermaid
flowchart LR
    subgraph office["The office"]
        direction TB
        player["Player character"] -->|"message<br>“Interact”"| colleague["Colleague<br>one of seven"]
    end
    subgraph conversation["The conversation"]
        direction TB
        controller["AI controller"] -->|"runs"| tree["Behaviour tree"]
        tree <-->|"answer"| board[("Blackboard")]
    end
    subgraph screen["The screen"]
        direction TB
        box["Dialogue box<br>and answers"]
        feedback["Feedback"]
    end
    total[("Game instance<br>total points")]
    colleague -->|"its own tree"| controller
    tree <-->|"lines, question,<br>choice"| box
    tree -->|"points"| total
    total --> feedback
```

| Blueprint | Task |
|---|---|
| Player character | Moves through the office, looks for a person in front of it and sends the message “Interact” |
| Interaction interface | The only connection between the player and a colleague. The player does not need to know what kind of object receives the message |
| Colleague | Holds a conversation, passes it to its AI controller and starts it once |
| AI controller | Runs the behaviour tree and stops it at the end |
| Behaviour tree | Contains the order of the lines, the question and the replies |
| Blackboard | Holds the data of the current conversation, such as the dialogue box and the answer |
| Widgets | Show the HUD, the dialogue box, the answers, the menus and the feedback |
| Game instance | Keeps the total of all conversations for as long as the game runs |

## A conversation as a behaviour tree

In Unreal Engine, behaviour trees usually control the decisions of computer opponents. A conversation has similar needs: steps in a fixed order, a wait until something happens, and a branch that depends on a condition. For this reason I built every conversation as a tree.

```mermaid
%%{init: {"flowchart": {"rankSpacing": 70}}}%%
flowchart TB
    root["Sequence"] --> start["1. Start dialogue"]
    root --> lines["2. Show the lines"]
    root --> ask["3. Ask question"]
    root --> select{"4. Selector"}
    select --> check1{{"First answer?<br>add its points"}} --> reply1["Show the reply"] --> end1["End dialogue"]
    select --> check2{{"Second answer?<br>add its points"}} --> reply2["Show the reply"] --> end2["End dialogue"]
    select --> check3{{"Third answer?<br>add its points"}} --> reply3["Show the reply"] --> end3["End dialogue"]
```

The sequence runs its steps from left to right. The selector tries its branches in the same order and enters the first one whose condition is true.

| Step | Type | What it does | When it ends |
|---|---|---|---|
| Start dialogue | Task | Hides the joystick, stops the movement, shows the name of the speaker and opens the dialogue box | At once |
| Show a line | Task | Writes a line into the dialogue box | When the player touches the screen |
| Ask question | Task | Shows the question and creates one button for each answer | When the player has chosen. The answer is then on the blackboard |
| Check answer | Decorator | Opens its branch only for its own answer, and adds the points of this answer | It is a condition and not a step |
| End dialogue | Task | Closes the box, gives the control back to the player and unlocks the achievement of the stage | At once |

A task stays active until it reports that it has finished. A line can therefore wait for the player as long as necessary, while the rest of the game continues to run. **All seven stages use the same types of steps**, so a new conversation needs a new tree but no new system.

## From the first touch to the points

```mermaid
sequenceDiagram
    actor P as Player
    participant C as Player character
    participant N as Colleague
    participant T as Behaviour tree
    participant D as Dialogue box
    participant G as Game instance
    loop While the player walks
        C->>C: Look for a person<br>(box trace)
    end
    C-->>P: Message on the HUD: “Press to talk”
    P->>C: Touch
    C->>N: Interact
    N->>T: Start through the AI controller
    T->>D: Open the box, show the lines
    T->>D: Show the question and its answers
    P->>D: Choose an answer
    D-->>T: The answer, stored on the blackboard
    T->>G: Add the points of this answer
    T->>D: Show the reply, close the box
    Note over P,G: After seven conversations, the feedback screen<br>reads the total and selects its text
```

## The states of the game

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Menu
    Menu --> Introduction: play
    Introduction --> Walk: the camera has shown the office
    Walk --> Meeting: a colleague is in front
    Meeting --> Walk: the player walks on
    Meeting --> Conversation: touch
    Conversation --> Walk: achievement unlocked
    Walk --> Feedback: seven conversations completed
    Feedback --> Menu
```

The input changes with the state. While the player walks, the virtual joystick and the camera are active. During a conversation both are switched off, so a touch can only continue the dialogue or choose an answer.

## Eight languages

```mermaid
flowchart LR
    texts[("Texts of the Blueprints<br>and the string table")] --> tool["Localisation tool<br>of the engine"] --> files["One file for<br>each language"] --> game["Texts in the<br>selected language"]
    menu["Language menu"] -->|"changes the language<br>of the engine"| game
```

The localisation tool of the engine collects the texts and creates one file for each language. The menu has a button for each of them. It changes the language of the engine, and all the visible texts follow at once, without a restart.

## Unreal Engine 5 on a phone

The lighting of Unreal Engine 5 is demanding, even for a computer. For phones I changed the following settings:

| Effect | On phones |
|---|---|
| Virtual shadows | Off |
| Bloom | Off |
| Ambient occlusion | Off |
| Automatic exposure | Off |
| Reflections | Very low resolution |
| Quality settings | Adapt to the device |

<p align="center">
  <img src="docs/images/introduction.webp" width="80%" alt="A character in front of a desk introduces the purpose of the app">
</p>

## A decision and its cost

The answer of the player is stored as text. This makes a tree easy to read in the editor, because every branch shows the answer to which it belongs. In return, a change of a text is made in two places. For a larger number of texts, an identifier for each answer is the better choice, as the [C# sample of Revive 5.0](https://github.com/IliasPis/revive-5-0-quiz/tree/main/code-sample) shows.

## Credits and funding

- **Development of the game:** [Innovation Hive](https://innovationhive.eu/innohive-projects/digiwell/), as a partner in DigiWell
- **Partners of the project:** BGE Ile Conseil (France), Innovation Hive (Greece), STANDO (Cyprus), GESEME 1996 (Spain), Sosiaalipedagogiikan säätiö (Finland), Igor Vitale International (Italy), SOSU Østjylland (Denmark) and PNEVMA (Bulgaria)
- **Characters:** Scanned 3D People Pack
- **Sky:** Good Sky
- **Plugins:** C3_SSS for the score and Achievement System for the achievements

DigiWell: Digital Wellbeing as a crucial element to excelling at the workplace in a healthful and sustainable way, co-funded by the European Union (Erasmus+ 2022-1-FR01-KA220-VET-000088097).

Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Education and Culture Executive Agency (EACEA). Neither the European Union nor EACEA can be held responsible for them.

Text © 2026 Ilias Pisanos. The game, its content, its graphics and the logos belong to their respective owners.
