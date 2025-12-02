# Metroidvania-Game-Engine
A real-time 2D gameplay prototype featuring a custom-built combat system, personality-driven NPC negotiation, and dynamic AI behavior. Designed as an experimental engine to explore real-time action mechanics combined with branching dialogue and character interaction systems.
----TUTORIAL----
. BASIC CONTROLS
Action	Key
Move Left	A / ←
Move Right	D / →
Jump / Double Jump	Space
Look Up	W / ↑
Melee Attack	Left Mouse Button
Parry	Right Mouse Button
Tag Swap (if you have allies)	R
Start / Advance Negotiation	E
Select Dialogue Option	1, 2, 3
. ATTACK .
Click Left Mouse Button to swing your weapon.
Attacks:
Deal damage
Apply knockback
Can interrupt enemy behavior
Attacking while looking up triggers an upward strike.
. PARRY .
Click Right Mouse Button just before an enemy hits you.
A successful parry:
Blocks all damage
Deals posture damage to the enemy
Creates a stun window
Pushes the enemy back
. TAG PARRY .
If you press R to swap characters at the exact moment a lethal red attack lands, you trigger a Tag Parry. You cannot parry normal attacks with this.
Tag Parry bonuses:
Stronger posture damage
“COUNTER!” visual cue
Knockback on enemy
Instant defensive shield
Only way to defend against the lethal red attacks
. POSTURE SYSTEM .
Enemies have a hidden posture bar.
Parrying and Tag Parrying increase posture
When posture reaches max, the enemy becomes Swayed
A swayed enemy enters a stun state where they are vulnerable
Breaking posture opens up negotiation or execution.
. NEGOTIATION SYSTEM .
When an enemy is passive and you are close, press E to start a negotiation.
Dialogue is turn-based:
NPC speaks
You choose 1 of 3 replies
Replies affect the NPC’s impression score
Each NPC has a personality:
Hotheaded
Depressed
Lovestruck
Nihilist
Troll
Each personality reacts differently to:
Bold
Calm
Direct
Empathetic
Playful
Cynical
Your goal is to push their impression high enough to recruit them.
. MERCY AND EXECUTION .
If an enemy is defeated or their posture breaks, they may:
Beg for mercy
At this moment you get two options:
Spare (Recruit)
– Enemy becomes a party member
– You can swap to them with R
Kill (Execute)
– Enemy is permanently removed
– No recruitment
. Enemy AI Behavior .
Enemies transition through multiple states:
Passive – waits and observes
Hunting – actively chases you
Charging – preparing a strong attack
Cooldown – recovery after attacking
Swayed – posture broken, vulnerable
Negotiating – non-combat dialogue state

----OBJECTIVE----
This prototype does not have a final win condition.
Your goals are to:
Learn the combat system
Recruit enemies
Experiment with negotiation personalities
Practice combat techniques like parry and tag-parry
