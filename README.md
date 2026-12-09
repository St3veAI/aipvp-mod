# AI PvP v1.2 (Fabric, Minecraft 1.21.4)

Client-side sword-PvP mod with three layers:
- Combat script (CombatScript.java): aim smoothing, spacing, strafing, crit jumps, cooldown-timed swings, W-tapping.
- Neural network (python/model.py): actor-critic MLP, 12 observations -> 6 actions.
- Reinforcement learning (python/rl_server.py): online PPO. Reward = damage dealt - damage taken, small aim/engagement shaping, +5 win / -5 loss.

Use in singleplayer, your own server, or servers that allow it.

## Build the .jar
Needs Java 21 and Gradle 8.12+.
    gradle wrapper
    ./gradlew build          (Windows: gradlew.bat build)
Output: build/libs/aipvp-1.2.0.jar -> .minecraft/mods (with Fabric Loader 0.16.10+ and Fabric API for 1.21.4).

## Keys
O = open the settings menu.   K = cycle mode OFF -> SCRIPT -> RL.   J = toggle recording.

## Settings menu (O)
- Mode and recording toggles.
- Difficulty presets: EASY (slow, wobbly aim, 0.3 s reaction, no strafing/crits), MEDIUM, SWEAT (fast aim, no delay,
  full reach, crit jumps, strafing, W-tap, near-full sword charge). Moving any slider switches to CUSTOM.
- Sliders: aim speed, aim wobble, reaction delay, reach, swing charge. Toggles: strafing, crit jumps, W-tap, sprint.
- Settings save to .minecraft/config/aipvp.json. They apply to both the combat script and the RL network
  (RL still learns at whatever handicap you set, so train it on SWEAT for the best result).
- OFF + J: records other players' fights (behavior cloning data).
- SCRIPT + J: records the script's own play as demonstrations.
- RL: neural net plays; needs rl_server.py running.

## Recommended pipeline
    pip install torch numpy        (run everything below inside the python/ folder)
1. Collect data: fight in SCRIPT mode with J on (or watch real duels in OFF mode).
   Copy .minecraft/aipvp_data.txt into python/.
2. python pretrain.py            (behavior cloning -> rl_policy.pt)
3. python rl_server.py           (starts PPO training)
4. In game press K until it says Mode: RL. It fights, gets rewarded, and updates every 1024 steps
   (a brief pause while it trains). Progress saves to rl_policy.pt automatically.
5. python rl_server.py --eval    to play with the trained policy without learning.

## Training opponent
RL needs someone to fight. Easiest: open the world to LAN, launch a second Minecraft client,
and put that one in SCRIPT mode as a sparring partner. Expect hours of fights before the RL
policy beats the script.

## No Java/Gradle on your PC? Build it online
Create a free GitHub repo, upload the contents of this folder (including the hidden .github folder),
open the Actions tab, run "Build mod", and download the "aipvp-mod-jar" artifact. That zip contains the finished .jar.
