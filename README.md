[README.md](https://github.com/user-attachments/files/36988392/README.md)
# Bolt Boxing

A 2D retro robot boxing game. The default display uses a small set of bright Game Boy Color-style colors, and Bolt is the yellow robot. In **Settings / Controls**, you can also choose the classic green Game Boy display or the previous retro color display.

## Open on Windows

1. Copy `index.html` to your computer.
2. Double-click `index.html` to open it in Edge, Chrome, or another modern web browser.
3. If it opens in another program, right-click the file and choose **Open with**, then choose your browser.
4. Choose a mode, difficulty, and ring size. If the keyboard does not respond, click the game area first.

Only this one HTML file is needed. The game works offline on Windows, macOS, and Linux. Music starts after the first click or key press, as required by browsers.

## Controls

Movement is relative to your opponent. Each movement has its own key; no key combinations are required.

| Action | Default keys |
| --- | --- |
| Sidestep to Bolt's left | A or Left arrow |
| Sidestep to Bolt's right | D or Right arrow |
| Move forward toward the opponent | W or Up arrow |
| Move backward away from the opponent | X |
| Jump | Z |
| Crouch | Hold C |
| Jab to the head | J |
| Heavy punch to the head | K |
| Jab to the body | U |
| Heavy punch to the body | I |
| Hook to the head | H |
| Hook to the body | O |
| Power mode on / off | Caps Lock on / off, or the on-screen **Power mode** button |
| Switch between orthodox and southpaw | G, or the on-screen **Switch stance** button |
| Special: jab-cross and one block | 1 |
| Special: triple block | 2 |
| Special: jab-cross-hook to the body | 3 |
| High guard | Hold L |
| Low guard | Hold S or Down arrow |
| Philly shell | Hold F |
| Dodge backward | Space |
| Start / continue / resume | Enter |
| Restart / continue | R |
| Pause / resume | P or Esc |
| Mute / unmute all sound | M |
| Touch controls | Buttons appear on touch-screen devices |

Bolt always turns toward its opponent. A and D circle around the opponent to Bolt's left and right, rather than always moving left and right on the screen. Forward, backward, and sideways movement can be used together if you want, but each works on its own.

Jumping avoids body punches, and crouching avoids head punches. Dodge avoids any punch while the dodge lasts. Press each punch key separately; holding it does not repeat the punch.

### Mouse controls and changing controls

Open **Settings / Controls** to assign an action to the left, middle, right, back, or forward mouse button.

- Left click: head jab
- Right click: head heavy
- Middle click: hold Philly shell
- Back and forward: unassigned by default

Each mouse button can perform any of the six punches (jabs, heavy punches, and hooks), any of the three special moves, hold any of the three guards, switch stance, dodge, or do nothing. Several buttons may use the same action. Movement, jumping, and crouching stay on the keyboard and cannot be assigned to the mouse.

Mouse actions only trigger when you click inside the fighting area. Release a mouse button to release its guard. Keyboard keys can also be changed in the same settings screen. Choosing a key already used by another action swaps the two actions. **Restore default controls** resets both keyboard and mouse controls. Settings are saved in the browser. Caps Lock is reserved for power mode. Previously saved custom controls are retained when updating.

## Stances, punch modes, and timing

Every time you start a match, continue to another fight, or restart, a **Before the match** screen lets you choose your stance, starting punch mode, number of rounds, and round length.

- **Orthodox:** right hand is the power hand; left hand is the lead hand.
- **Southpaw:** left hand is the power hand; right hand is the lead hand.
- Stance changes only the power side and the corresponding animation. You can switch during a fight with **G**.
- Notices above the ring tell you when you or your opponent changes stance or punch mode.

Pressing Caps Lock normally sets the game to the keyboard's Caps Lock state: **on = power mode**, **off = speed mode**. The starting choice on the pre-match screen is used even if it differs from the keyboard's current state. The on-screen button also toggles the mode independently and works if your keyboard or browser does not report Caps Lock reliably. If a Caps Lock press does not change the state reported by the browser, that press toggles the game's mode.

| Mode | Time to hit and recover | Damage |
| --- | --- | --- |
| Speed mode, power off | Divided by 1.5 (50% faster) | × 0.5 |
| Power mode, power on | × 1.5 | × 1.5 |

Jabs are the fastest punches. Head hooks are based on head jabs, and body hooks are based on body jabs: a hook deals **1.79 times** the corresponding jab's damage and takes **1.79 times** as long. The punch-mode multipliers apply on top of this. For example, a head jab has base damage 6 and base hit time 0.070 seconds:

| Punch | Speed mode | Power mode |
| --- | --- | --- |
| Head jab | 3 damage, 0.047 seconds | 9 damage, 0.105 seconds |
| Head hook | 5.37 damage, 0.084 seconds | 16.11 damage, 0.188 seconds |

In Story, country traits, weight classes, and upgrades multiply these values as well. A punch keeps the timing and damage determined when it starts. Opponents also use speed and power modes, with their existing difficulty adjustments.

### Special moves

You can use **each** of the three special moves once per round. The counters above the ring show what remains. All three become available again at the start of the next round or a replayed draw.

1. **Jab-cross + block (1):** throws a head jab and a head cross, and blocks one incoming opponent punch. Costs 12 stamina.
2. **Triple block (2):** instantly prepares three automatic blocks. Costs 8 stamina.
3. **Jab-cross-hook to the body (3):** throws a body jab, body cross, and body hook. Costs 18 stamina.

If an opponent's punch is already coming and is in range and aimed at you, activating a blocking special immediately stops that punch and uses one of its blocks. Otherwise, the automatic blocks wait for the next punches that would connect. Unused automatic blocks disappear at the end of the round. Automatic blocks do not drain normal guard health. Getting hit during an attacking special interrupts the rest of that combination unless a special block stops the hit.

## Difficulties and rings

There are seven difficulties, in order: **Extra Easy, Easy, Easy-Medium, Medium, Hard-Medium, Hard, Extra Hard**. Harder opponents move and turn faster, react sooner, attack and defend more often, and deal more damage.

Choose **9×9, 16×16, 20×20, or 32×32**. These are square rings measured in game units. Larger rings look larger and give both robots more room to move. **Event** uses the ring listed for each story or career fight, and 16×16 for AI Versus. Changes apply when the next match starts or when you restart.

## Modes

### Story

At the beginning of Story, choose a region and country. Each region has its own fictional major promoter. Each country gives one 10% boost and two 5% penalties. These are game traits only.

| Region | Promoter | Country | +10% | −5% |
| --- | --- | --- | --- | --- |
| Asia | Lantern League Promotions | Philippines | Jab power | Guard health; health |
| Asia | Lantern League Promotions | Japan | Punch speed | Punch power; guard health |
| Asia | Lantern League Promotions | China | Sidestep speed | Maximum stamina; hook power |
| Americas | Liberty Bell Boxing | America | Punch power | Punch speed; maximum stamina |
| Americas | Liberty Bell Boxing | Mexico | Hook power | Sidestep speed; guard health |
| Americas | Liberty Bell Boxing | Canada | Guard health | Punch power; dodge speed |
| Europe | Crown Circuit Promotions | UK | Maximum stamina | Punch power; movement speed |
| Europe | Crown Circuit Promotions | Germany | Health | Punch speed; sidestep speed |
| Europe | Crown Circuit Promotions | Russia | Guard health | Jab power; maximum stamina |
| Europe | Crown Circuit Promotions | Ukraine | Movement speed | Health; hook power |
| Oceania | Southern Cross Fight Co. | Australia | Stamina recovery | Guard health; punch power |
| Oceania | Southern Cross Fight Co. | New Zealand | Dodge speed | Jab power; health |
| Africa | Sunrise Arena Promotions | Nigeria | Punch power | Dodge speed; guard health |
| Africa | Sunrise Arena Promotions | Cameroon | Punch speed | Health; punch power |
| Africa | Sunrise Arena Promotions | South Africa | Dodge speed | Punch power; stamina recovery |
| Africa | Sunrise Arena Promotions | Morocco | Sidestep speed | Punch power; maximum stamina |
| Africa | Sunrise Arena Promotions | Egypt | Jab power | Hook power; movement speed |
| Middle East | Golden Horizon Events | Saudi Arabia | Health | Movement speed; jab power |
| Middle East | Golden Horizon Events | UAE | Guard health | Punch speed; stamina recovery |
| South America | Libertad Ring Promotions | Brazil | Sidestep speed | Health; punch power |
| South America | Libertad Ring Promotions | Argentina | Hook power | Dodge speed; stamina recovery |

**No country** gives no country boost and no country penalty. An independent promoter, Independent Ring Promotions, is shown for this choice. Weight-class effects and purchased upgrades still apply.

Next, choose Bolt's weight class and the story length:

- **Short:** 8 fights
- **Classic:** 15 fights
- **Long:** 30 fights
- **Epic:** 60 fights
- **Custom:** any whole number from 8 to 200
- **Endless:** the first 15 fights, followed by continuing world-tour chapters

Bolt starts in Coach Circuit's garage. Every length progresses through early regional fights, the national championship, the intercontinental championship, the world championship, and world title defenses. **Super fights** are interspersed along the way; super-fight opponents deal 5% more damage. After completing a finite story, you can continue with unlimited bonus world title defenses. Losing a fight lets you retry it.

Country, starting weight class, and story length stay fixed for that story. **New story** on the Story screen lets you make different choices and replaces the old Story progress only after you confirm the new setup. If you had Story progress from before this update, choose a country and weight class to continue that progress with the original 15-fight length.

#### Promoter deals

The last setup step lets you sign a contract for **1, 3, or 5 fights**. You can sign with your region's promoter or with a visiting promoter from another region. All amounts below are paid **per win**.

| Promoter | 1-fight deal | 3-fight deal | 5-fight deal |
| --- | --- | --- | --- |
| Lantern League Promotions (Asia) | $120 | $105 | $95 |
| Liberty Bell Boxing (Americas) | $100 | $115 | $130 |
| Crown Circuit Promotions (Europe) | $110 | $120 | $110 |
| Southern Cross Fight Co. (Oceania) | $90 | $100 | $125 |
| Sunrise Arena Promotions (Africa) | $130 | $110 | $100 |
| Golden Horizon Events (Middle East) | $95 | $125 | $120 |
| Libertad Ring Promotions (South America) | $105 | $95 | $135 |
| Independent Ring Promotions (No country) | $100 | $100 | $100 |

A loss pays nothing and does not use up a contracted fight. When the contract ends, choose another deal before the next Story fight.

#### Weight classes and Story upgrades

There are 17 weight classes: Minimumweight, Light flyweight, Flyweight, Super flyweight, Bantamweight, Super bantamweight, Featherweight, Super featherweight, Lightweight, Super lightweight, Welterweight, Super welterweight, Middleweight, Super middleweight, Light heavyweight, Cruiserweight, and Heavyweight.

Choose Bolt's own class at Story setup. Before each Story fight, you can fight at that class, up to two classes above it, or up to two classes below it, within the lightest and heaviest limits. The pre-match screen shows both classes and the resulting modifiers.

The class you fight at has its own baseline. Heavier classes punch harder but punch and move more slowly. Welterweight is the 100% reference. For each class above Welterweight, baseline punch power is multiplied by another 1.07, while baseline punch speed and all movement speeds decrease by 2.5% of the reference value. Classes below Welterweight change in the opposite direction.

Moving away from your chosen class adds these effects:

| Change | Dodge and sidestep speed | Punch power | Punch speed |
| --- | --- | --- | --- |
| Down 1 | −10% | +10% | No change |
| Down 2 | −20% | +20% | No change |
| Up 1 | +10% | −20% | −10% |
| Up 2 | +20% | −40% | −20% |

The requested effects for moving up were ambiguous. This implements moving up as 20% less punch power and 10% less punch speed **per class**, in addition to 10% more dodge and sidestep speed per class; this can be adjusted. The separate baseline of the fought class still applies.

Country, weight, and Story upgrade effects apply only in Story mode. Career and AI Versus keep their own behavior.

Story starts with $0 and level 1 in every upgrade. Spend cash earned from promoter deals on **Story upgrades**, available on the Story screen and before Story matches. You can upgrade punch power, punch speed, movement speed, dodge speed, sidestep speed, maximum stamina, guard health, health, jab power, hook power, and stamina recovery. Each purchase adds **5% of that stat's base value**. The maximum is **level 27**, which is a total of +130%. The first purchase for a stat costs $80, and each next purchase costs $40 more than the previous one: $80, $120, $160, and so on, up to $1,080 for level 27. Purchases take effect in the next Story match.

### Career

Career is a separate, longer progression of 24 fights. Bolt starts ranked **#40**, and wins move Bolt up the rankings toward **#1**. The career screen records wins and losses, credits, and titles.

Career stages are Rookie, Regional, National, Intercontinental, World, and World Defense, with super fights along the way. Each stage has four fights. Earn credits to buy up to three levels of armor, punch power, stamina, and guard health. These upgrades apply only in Career. A loss costs one ranking place; retry the same fight to continue.

### AI Versus

Choose any of ten robots: **Sparky, Pip, Clank, Gears, Nova, Brick, Dynamo, Comet, Titan, and Omega**. Each has its own fighting style. Every robot is available immediately. AI Versus keeps a separate record against each robot and does not change Story or Career progress. **Quick match** on the main menu, or Enter when no main-menu button is focused, opens the pre-match screen for an AI Versus match against the selected robot.

Story, Career, and AI Versus save separately in the browser. If browser storage is disabled, the game still works, but progress lasts only until the page closes.

## Fighting and guards

On the **Before the match** screen, choose **3, 5, 7, 9, 11, 13, or 15 rounds**. Three is the minimum and the default. Also choose the length of each round: **15 seconds, 30 seconds, 45 seconds, 1 minute, 1 minute 15 seconds (1:15), or 1 minute 30 seconds (1:30)**. The default is 1 minute. These choices apply to Story, Career, and AI Versus and are saved for your next match.

| Scheduled rounds | Round wins needed to win the match |
| --- | --- |
| 3 | 2 |
| 5 | 3 |
| 7 | 4 |
| 9 | 5 |
| 11 | 6 |
| 13 | 7 |
| 15 | 8 |

The robot that wins more rounds wins the match. Once one robot wins a majority, the other robot can no longer catch up, so the match ends. Otherwise, the match continues through the last scheduled round. The default 3-round match therefore works as before.

A round ends by knockout or when its timer runs out. A knockout wins that round, which ends the match only if it gives that robot a majority. If time runs out, the robot with the higher percentage of health wins the round. A drawn round, including a double knockout, is replayed and does not count toward the scheduled rounds. The next round and a replayed round both start with the full selected round time.

The display above and inside the ring shows the current round and the selected maximum, for example **Round 1 of 5**. Each robot's **ROUNDS** score shows how many rounds it has won out of the number needed to win the match.

- **High guard:** hold to block all head and body punches.
- **Low guard:** hold to block all head and body punches.
- **Philly shell:** blocks nothing when you are in front of the opponent. If you are at least 40 degrees to the left or right of the direction the opponent is facing, it blocks all head and body punches. Arrows on the floor show where each robot is facing. The darker floor area directly in front of the opponent is its front. When the opponent turns to face you again, the Philly shell stops working.
- Punches that pass behind an opponent can miss.

Every punch costs stamina. Every guard drains both stamina and a separate guard-health bar while held, and each blocked punch drains more of both. If either runs out, the guard breaks and the robot is briefly stunned. Release the guard and wait for some recovery before guarding again. Rest to recover stamina and guard health.

Watch for the **! HEAD** or **! BODY** warning above the opponent when it prepares a punch. Release your guard before throwing a punch. The active guard is shown above the opponent or below Bolt, and in the top display.

At the end of a Story or Career match, Enter or R continues to the next fight after a win, or retries after a loss. After an AI Versus match, they start a rematch. Restarting or leaving an unfinished match does not record a result. The game pauses automatically if you switch away from the window.

## Music

The browser generates 12 different chiptune songs with no external audio files: main menu, Story screen, Career screen, AI Versus screen, settings, Story fights, Career fights, AI Versus fights, super fights, title fights, victory, and defeat. Turn music off separately in **Settings / Controls**, or press **M** to mute everything.

## Customize the game

Right-click `index.html` and open it with Notepad, VS Code, or another text editor. Find `const SETTINGS` near the beginning of the `<script>` section (line 191).

- `playerSpeed`: how fast you move.
- `jab`, `heavy`, `bodyJab`, and `bodyHeavy`: change damage, range, timing, or stamina cost.
- `hookMultiplier`: hook damage and time relative to the corresponding jab (1.79 by default).
- `speedMode` and `powerMode`: change the time and damage multipliers for the two punch modes.
- `blockStaminaDrain`, `blockGuardDrain`, `blockCost`, and `blockGuardCost`: change the cost of guarding.
- `phillyAngle`: change the angle needed for the Philly shell.
- `colors`: change colors in the classic display. The default Game Boy Color display uses a limited set of bright colors.
- `maxHealth`, `roundSeconds`, and `defaultRounds`: change health and the default match length. Set `defaultRounds` to 3, 5, 7, 9, 11, 13, or 15. Set `roundSeconds` to a positive whole number; a custom value is added to the round-length choices. Choices already saved in the browser take priority over these defaults.
- `difficulty`: change each difficulty's speed, reactions, aggression, defense, damage, and turning speed.

Save the file and refresh your browser to see your changes. Keep the punctuation the same when editing.
