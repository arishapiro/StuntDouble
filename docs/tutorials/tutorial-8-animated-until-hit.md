# Stunt Double Tutorial 8: Animated Until Hit

Nov 30, 2026 · @Ari

## Before you start

In Tutorial 7, everyone is simulated the whole time. Most games don't work that way. Their characters are **animated** (kinematics), and physics (dynamics) takes over only when something hits them. In this tutorial you throw balls at two robots that work like that. You'll see what happens as physics takes over, and how it gives a robot back to animation without a jump. It takes about 20 minutes and assumes you have done Tutorial 3 (the hybrid controller) and Tutorial 7 (the throwing).

1. Load **Scripts > tutorials > Tutorial\_51\_Animated\_Until\_Hit**.
2. Wait a few seconds while it loads everyone and their networks. You are behind the character, who has a volleyball in his right hand. The two robots are about 5 m in front of him.
3. Keep the command window where you can see it. It says what he loads, throws and hits, and when a robot is up again.

![Seen from behind the character, a ball in his right hand: two robots standing in front of him](images/tutorial-8-animated-until-hit/figure-01.png)

*Figure 1. The start: he and both robots are animated.*

## 1. Play

Press **Play**, then click once in the 3D view so that it has the keyboard.

| Key | What he does |
| --- | --- |
| W A S D, or the arrow keys | Walks, as the camera looks: W away from it, S toward it |
| Shift, with those | Goes faster |
| Q | Throws |
| E | Reloads: the next ball is put in his hand |
| 1 to 6 | How heavy the balls are, from 0.1 kg to 20 kg, from the next throw on |
| J, U, K, P | Jumps forward, jumps up, kicks, punches |

1. Walk about. The robots stroll about too, each near where it started, and stand for a while in between.
2. Walk toward a robot, and press **Q** without stopping. Press **E** to reload, and throw again.
3. Walk into a robot that is up. That knocks it down too.
4. Wait, and the robots that are down get up and stroll about again.

The robots don't block the balls here, as they do in Tutorial 7. Stop and Reset to start over.

## 2. Animated

Everyone moves by motion matching, as in Tutorials 5 and 7: many times a second, it picks what to do next from motion capture, to go where the keys (or a robot's stroll) ask. What is different is what happens to the pose it makes:

| | Tutorial 7 | This tutorial |
| --- | --- | --- |
| Who moves him | A trained network moves his joints, under physics, to follow the pose | A **HybridController** puts him exactly in the pose, every step of the simulation |
| Can he fall? | Yes: he can trip, or lose his balance | The character, no. A robot, only once physics has it |
| Walking speed | 0.8 m/s, or 1.2 m/s with Shift | 1.0 m/s, or 1.7 m/s with Shift (the fastest in the motion capture) |
| The pose is made | 0.4 s ahead, because the network looks ahead | 0.07 s ahead, so he answers the keys sooner |
| What pushes him | Anything that touches him | Nothing: he is as if infinitely heavy |

The HybridController is the one from Tutorial 3. There it played a recorded walk. Here its motion is **live**: the script sends it each frame as motion matching makes it.

Being animated has a price. Nothing that touches him moves him, and his feet can slide a little on the ground.

### Throwing as he walks

The throw is the one from Tutorial 7. It moves only his upper body: his legs stand still in it. The network had to stop him before he threw, so that he kept his balance. An animated character has none to lose, so the throw is played on his chest, neck and arms, **over whatever his legs are doing**. It blends in over 0.35 s and out over 0.4 s.

![Four moments of a throw as he walks: the ball in his hand, cocked, letting go, and the follow-through, his legs walking all the while](images/tutorial-8-animated-until-hit/figure-02.png)

*Figure 2. He throws with his upper body while his legs go on walking.*

So the throw starts about 0.1 s after you press Q, and the ball leaves his hand about 0.8 s after, whether he is standing or walking. Two things about aiming are different, too:

- He throws the way **he** faces as he lets go, not the way he faced when you pressed Q. As in Tutorial 7, he aims at the nearest robot that is up, within 12 m of the ball and 40 degrees of that way. If there is none, he throws straight ahead. The camera has nothing to do with it.
- If that robot is walking, he aims **ahead of it**, at where it will be.

The ball is welded to his palm, as in Tutorial 7. It passes through his own body until it is clear of him: his arm can't give way as it swings the ball into his leg, so otherwise his leg would push the ball out of his hand. That is why it can dip into his leg as he walks.

## 3. Hit: physics takes over

A robot's HybridController checks what touches the robot at every step. Something counts as a hit if it is moving at least 0.5 m/s where they touch. That includes a thrown ball, and you walking into the robot. A ball lying still doesn't count, so a robot can walk into one.

![Four moments: a ball about to hit a robot that is walking, the robot just after the hit, catching itself on its hands, and on its back](images/tutorial-8-animated-until-hit/figure-03.png)

*Figure 3. Walking (animated), just after the hit, breaking its fall, and on the ground (physics).*

Three things make the change hard to see:

1. **It starts from the animation's pose and speed.** Each part of the robot goes on moving as fast as it was in the animation, so a robot hit while it is walking falls the way it was going. In a test of 12 hits, no part of a robot moved faster than 4 m/s at the change. Its feet reach about 3 m/s as it walks.
2. **Parts that overlap pass through each other.** In the animation, an arm can be a little inside the robot's body. Physics would push the two apart at once: before this was dealt with, a forearm 2 cm inside the body sent the hand off at 19 m/s. So the parts that overlap at the change pass through each other until they are clear. They still collide with everything else.
3. **Its weight is its own again.** While a robot is animated, the simulation treats its joints as too heavy to move. As physics takes over, they are as they were.

As in Tutorial 7, a ball's own push is usually too small to knock a robot over, so a hit also **shoves** it the way the ball was going. At the ball's own weight, that is 700 N for 0.25 s, and it is more for a heavier ball. Walking into a robot shoves it with 250 N. Either way the robot falls, because nothing balances it any more.

You don't need a ball. While the simulation is playing, type this in the command window:

```python
people[0].knock_down()
```

The first robot goes to physics and falls, though nothing hit it or pushed it. `people[1]` is the other one.

## 4. Back to animation

From the hit on, the robot is in the hands of the controllers from Tutorial 7. Its MasterController hands it from one to the next:

| In charge | Until | Then |
| --- | --- | --- |
| HybridController (animated) | Something hits it | Fall controller (physics) |
| Fall controller | It lies still, face down | Get-up |
| Fall controller | It lies still, face up | Roll-over |
| Roll-over | It lies still, face down | Get-up |
| Get-up | It is upright | HybridController (animated) |

If a robot topples as it gets up, the fall controller has it again, and it tries again from however it lands. It also does if the get-up or the roll-over takes more than 9 s.

![Four moments: the robot bent over as it gets up, just before it is animated again, 0.6 s after, and 2.6 s after](images/tutorial-8-animated-until-hit/figure-04.png)

*Figure 4. Getting up (physics), just before the change, then animated again, 0.6 s and 2.6 s after it.*

A learned get-up doesn't end in exactly the pose the animation would start in. Simply starting the animation would make the robot jump to another pose, and perhaps another place. Instead:

1. Motion matching **takes the robot's pose, place and direction from physics**, as if it had made them itself.
2. It goes on from there to standing, and the **difference** between the two poses dies away. It does the same whenever it changes from one piece of motion capture to another, but more slowly here, because the difference is bigger.
3. The robot stands for 1.5 s while that happens, and then strolls off.

In a test of 35 hits with nobody near, 34 robots got up on their first try, and it took 13 s on average from the hit. Often it takes longer while you play: some get-ups fail, and the robot tries again.

### Passing through a robot that is down

An animated character is as if infinitely heavy. That is a problem when physics has the other one. Treading on a robot that lay on the ground shot it out from under his foot, at up to 20 m/s, and just brushing against one that was getting up knocked it over again.

So while physics has a robot, **animated characters pass through it**, and so does the ball in his hand. Once it is animated again, they touch again as soon as they are 1.2 m apart. Balls that have been thrown, or lie about, still hit it.

That is also why you can't kick a robot that is down.

## 5. See who is in control

While it plays, type this in the command window:

```python
print([p.state() for p in people])
```

It says **kinematic** for a robot that is animated, or the controller that has it, such as **fall\_skeleton0** or **getup\_skeleton0**. Knock one down, and type it again every few seconds.

To see each change and why it happened:

```python
dance.generic("master_skeleton0", "history")
```

The hit is listed as "switched by hand": the HybridController finds it, and the script then tells the MasterController. The command window says what the hit was, such as "Trunk\_comp hit by volleyball (11.4 m/s)", as it happens.

### Change what counts as a hit

```python
dance.actuator("hybrid_skeleton0", "min_speed", 20)
```

Now nothing slower than 20 m/s is a hit on the first robot, so your throws bounce off it. It is still animated, so they don't move it at all. Put it back with 0.5 when you have finished.

### Only the ball's push

```python
knock["force"] = 0
```

Throw a ball at its own weight (key 2). The robot still goes down, without the shove. Then press **6** and throw a 20 kg ball. Put it back to 700 when you have finished.

## 6. The settings

The scene's settings are at the top of **scripts/tutorials/Tutorial\_51\_Animated\_Until\_Hit.py**. Change one, save, and load the script again:

| Setting | Default | What it does |
| --- | --- | --- |
| robots | 2 robots | Where each starts: (m to his left, m ahead of him) |
| roam | 1.2 m | How far from there they stroll. 0: they stand still |
| hitSpeed | 0.5 m/s | How fast something must be moving to count as a hit |
| balls | 6 balls | His balls, in the order he gets them: "volleyball" or "soccerBall" |
| hand | "Right\_Hand" | The hand he throws with, or "Left\_Hand" |
| speed | 11 m/s | How fast he throws a ball at its own weight. A heavier ball is slower, but never much slower than 7 m/s |
| shove | 700 N | What a hit by a ball of its own weight adds, for 0.25 s. 0: no shove |
| weights | 6 keys, 0.1 to 20 kg | What each key has the balls weigh: (its name, kg). None is each ball's own weight |

## What next

Compare this scene with Tutorial\_50\_Throwing\_Things\_At\_People, which has the same throw and much the same robots, simulated all along. Each has its strengths:

| | Simulated all along | Animated until hit |
| --- | --- | --- |
| Control | Slower to answer. He stops before he throws | Quick. He throws as he walks |
| Balance | He can trip and fall | The character can't. A robot does only once it is hit |
| Contact | Everyone pushes and is pushed. The robots can block | Nothing moves an animated character, or stops it |
| Being hit | Only the controller changes | Physics has to take over, and give back, without a jump |

These can be typed in the command window while it plays:

| Command | What it does |
| --- | --- |
| `thrower.throw()` | Throws, as Q does |
| `reloader.reload()` | Reloads, as E does |
| `thrower.set_weight(15)` | Makes the balls weigh 15 kg from the next throw on (`None`: their own weight) |
| `thrower.score` | The score: [throws, hits] |
| `steer.walk = 0.6` | Walks slower without Shift |
| `dance.actuator("hybrid_skeleton0", "status")` | Whether the first robot's HybridController is kinematic or dynamic, and when it last became dynamic and why |

The scene is **learning/try\_hybrid.py**, built on the scripts listed at the end of Tutorial 7. To animate your own characters in a script, as it does, use **add\_walker(..., kinematic=True)**.
