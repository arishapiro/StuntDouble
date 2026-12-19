# Stunt Double Tutorial 9: Stunt Playground

Dec 18, 2026 · @Ari

## Before you start

In this tutorial you walk the **21-body character** about from the keyboard, shove him over and watch him get up, and have him lie down and roll on the floor. Nothing is keyed: it all happens under physics. Two trained networks move his joints. One walks him and plays his actions, and the other has him lie down, roll and get up. It takes about 20 minutes and assumes you have done Tutorial 5 (paths and actions) and Tutorial 7 (keyboard control).

1. Load **Scripts > tutorials > Tutorial\_53\_Stunt\_Playground**.
2. Wait a few seconds while it loads him and his networks. You are behind him, a little above.
3. Keep the command window where you can see it. It says when he is down, how he gets up, and when he walks on.

![Seen from behind and a little above: the character standing on the checkered ground](images/tutorial-9-stunt-playground/figure-01.png)

*Figure 1. The start.*

## 1. Play

Press **Play**, then click once in the 3D view so that it has the keyboard.

| Key | What he does |
| --- | --- |
| W A S D, or the arrow keys | Walks, as the camera looks: W away from it, S toward it |
| Shift, with those | Goes faster |
| B | A hard shove from a side picked at random: he goes down, lies still, gets up and walks on |
| N | Lies down on his back, then gets up |
| O | Lies down, rolls onto his front, then gets up |
| J, U, K, P | Jumps forward, jumps up, kicks, punches |
| R, F, G, M | A mimed throw, picks something up, a golf swing, the Macarena |

1. Walk about. Let go of the keys, and he slows to a stop.
2. Press **B**. He goes down, lies still for a moment, gets up and walks on when you ask him to.
3. Press **N**, and then, once he is up again, **O**.
4. Try the actions. He stops before each one, then plays it.

The camera follows him. Drag in the view to turn it, as usual: W still means "away from the camera". Stop and Reset to start over.

## 2. The 21-body character

The robots in Tutorials 5 to 8 have 16 bodies. This character has a lower back, a collarbone on each side and toes as well (**scripts/basics/Create\_Character21.py**). He can bend and twist his back in two places, shrug and reach with his shoulders, and kneel on his toes. Getting up from the floor needs all three.

He wears the human skin here. Set `skin = "robot"` in the settings (section 6) for the robot's.

## 3. Shoved over

**B** pushes his chest with 1300 N for 0.3 s, from in front, behind, his left or his right. That is enough to put him down wherever he is in his stride. Then:

1. **Down.** Once his pelvis is 0.45 m lower than when he stands, the walking network lets go. His joints hold the pose he is in as he comes to rest.
2. **Still.** He waits until his pelvis has stopped moving and turning for 0.5 s. A get-up started while he still tumbles mostly fails. If he hasn't stopped after 4 s, he starts anyway.
3. **Up.** The get-up network takes over. It eases in over 1 s, from however he lies, and follows a get-up from motion capture that suits it:

| How he lies | The get-up he follows |
| --- | --- |
| Face down | Pushes up onto his hands and knees, then stands |
| On his back | Rolls onto his front first, then as from face down |
| On his side | Starts partway into that roll, where it lies as far over as he does |

**Then he walks on.** Half a second after the get-up ends, if he is upright, the walking network takes him back from where he stands, facing the way he faces. If he isn't, he is down again, and tries again from however he lies.

![Five moments: shoved off his feet, lying on his back, rolling over, on his hands and knees, and standing up](images/tutorial-9-stunt-playground/figure-02.png)

*Figure 2. Shoved, still, rolling onto his front, pushing up, and standing.*

From the shove to walking on takes about 15 s. In a test of 40 shoves he got up at his first try 35 times. Falls are chaotic, so now and then a get-up fails, and he lies back down and tries again.

The command window says what happens, with the simulation's time:

```
7.3 s: skeleton is down
9.1 s: skeleton gets up (getup_face_up.anim, forward y +0.58, side y -0.82)
21.5 s: skeleton is up and walks on
```

"forward y" and "side y" are how far his pelvis's forward and side axes point up (+1) or down (−1). They decide which get-up he follows: getup\_face\_down.anim, getup\_face\_up.anim (the roll first), or for his side, part of that roll cut from it.

You don't need B. While it plays, type this in the command window:

```python
path_shove(0, 1300)
```

That shoves him from his right toward his left (newtons forward, then newtons to his left; a third number is how many seconds, 0.3 if you leave it out). Try `path_shove(-1300)` to push him backward, or a smaller push such as `path_shove(0, 400)`: he staggers, and the walking network keeps him up.

## 4. Lying down and rolling

N and O are **floor moves**. The get-up network plays them too, following motion capture of a person lying down and rolling over.

- **N**: he stops, then lies down on his back. Lying still, he gets up as after a shove: he rolls onto his front, pushes up and stands.
- **O**: he stops, lies down, and rolls from his back onto his front straight away. Then he gets up from face down.

![Five moments: crouching to lie down, lying on his back, rolling onto his front, on his hands and knees, and rising](images/tutorial-9-stunt-playground/figure-03.png)

*Figure 3. N: down onto his back, then up by way of his front.*

![Five moments: going down onto his hands, lying on his back, lying face down, on his hands and knees, and rising](images/tutorial-9-stunt-playground/figure-04.png)

*Figure 4. O: down, rolled onto his front, and up from there.*

Each takes about 20 s from the key to walking on. The command window shows each step, here for O:

```
45.7 s: skeleton lie_down
50.2 s: skeleton roll_over
55.9 s: skeleton is still down
56.4 s: skeleton gets up (getup_face_down.anim, forward y -0.97, side y +0.00)
64.3 s: skeleton is up and walks on
```

"is still down" means the floor move has ended with him lying, so he gets up as after a shove. As for any action, he first slows down and stands still for 1 s (or 4 s goes by): going into one mid-step, with a foot still coming down, is where he falls. Press **O** while he is already lying down after a shove, and he rolls at once.

From the command window:

```python
path_act("lie_down")
path_act("roll_over")
```

`path_act` plays the actions too, such as `path_act("kick")`.

## 5. Who is in control

| In charge | Until | Then |
| --- | --- | --- |
| Walking network (learning/policies/track\_path21.txt) | He is down, or you press N or O | Holding still, or a floor move |
| Holding still | He has lain still 0.5 s | Get-up network |
| Get-up network (learning/policies/getup21.txt) | The get-up ends, and 0.5 s more | Walking network, or holding still if he isn't up |

Both networks are trackers, as in Tutorial 5: they don't decide what he does. Each moment, they are given a pose to follow, and they move his joints, under physics, to follow it as well as they can while he keeps his balance:

- **Walking and the actions:** motion matching makes the pose from motion capture, as the keys ask. The network looks 1 s ahead, so it can prepare for what comes.
- **Lying down, rolling and getting up:** the pose is the motion capture itself, played from the start.

Because he is simulated all the time, a shove, a stumble or a hand that slips plays out as it would for a person. That is also why he sometimes falls when you didn't mean him to.

## 6. The settings

The scene's settings are at the top of **scripts/tutorials/Tutorial\_53\_Stunt\_Playground.py**. Change one, save, and load the script again:

| Setting | Default | What it does |
| --- | --- | --- |
| shove | 1300 N | B's push, for 0.3 s. Much less, and he stays on his feet |
| walk, run | 0.8 m/s, 1.2 m/s | How fast he walks, and with Shift held. He is steadiest up to about 1 m/s |
| skin | "human" | How he looks: "human" or "robot" |

## What next

These can be typed in the command window while it plays:

| Command | What it does |
| --- | --- |
| `path_shove(0, 1300)` | Shoves him: newtons forward, newtons to his left, and how many seconds (0.3 if left out) |
| `path_act("lie_down")` | Lies him down. Also "roll\_over", or an action: "kick", "punch", "jump", "jump\_forward", "throw", "pick\_up", "golf\_swing", "macarena" |
| `steer.walk = 0.6` | Walks slower without Shift. `steer.run` is the speed with it |
| `steer.follow = False` | The camera stays where it is |
| `steer_off()` | He follows a path instead: Shift and drag on the ground to paint one, as in Tutorial 5 |
| `steer_on()` | The keyboard again |

Tutorial\_52\_Throwing\_Things\_With\_The\_21\_Body\_Character is Tutorial 8's scene with this character: animated until hit, then down and up with the same get-up network.

The scene is **learning/try\_steer.py** (the keyboard) on **learning/try\_path.py** (the walking, the shoves, lying down and getting up). The motion capture is from the CMU Graphics Lab Motion Capture Database (mocap.cs.cmu.edu); the database was created with funding from NSF EIA-0196217.
