# Stunt Double Tutorial 7: Throwing Things at People

Nov 29, 2026 · @Ari

## Before you start

In this tutorial you throw balls at two robots, as in a game: throw, reload and throw again, from the keyboard. They try to knock the balls away, fall when they're hit, and then get up again. You can make the balls anything from 0.1 kg to 20 kg. Everyone is simulated the whole time. You'll see how the robots defend themselves and what changes when one is hit, and edit the throw itself. It takes about 25 minutes and assumes you have done Tutorial 3 (controllers) and Tutorial 5 (how the character walks).

1. Load **Scripts > tutorials > Tutorial\_50\_Throwing\_Things\_At\_People**.
2. Wait a few seconds while it loads everyone and their networks. You are behind the character, who has a volleyball in his right hand. The two robots stand about 5 m in front of him.
3. Keep the command window where you can see it. It says what he loads, throws and hits, and keeps score.

![Seen from behind the character: a volleyball in his right hand, and two robots standing in front of him](images/tutorial-7-throwing-things-at-people/figure-01.png)

*Figure 1. The start: a ball in his hand, and the two robots.*

## 1. Play

Press **Play**, then click once in the 3D view so that it has the keyboard. Nothing happens until the simulation is playing.

| Key | What he does |
| --- | --- |
| Q | Throws |
| E | Reloads: the next ball is put in his hand |
| 1 to 6 | How heavy the balls are, from light to 20 kg, from the next throw on |
| W A S D, or the arrow keys | Walks, as the camera looks: W away from it, S toward it |
| Shift, with those | Goes faster |
| J, U, K, P | Jumps forward, jumps up, kicks, punches |

1. Press **Q**. He throws at one of the robots. It may raise its hands and knock the ball away. If the ball gets past them, it knocks the robot down.
2. Press **E** to reload. You can press it while he is still throwing: he gets the ball as soon as he has finished.
3. Press **Q** again. Keep going: Q, E, Q, E. Pressed as soon as he is ready, that is a throw about every 2 s.
4. Press **6** for 20 kg balls, and throw a few. Then try **1** for light ones, and the weights in between.
5. Wait, and the robots that are down get up.

You don't have to walk anywhere: both robots are in range, and in front of him, from the start. Each throw shifts him a little, about 8 cm, so after a lot of them you'll see he has moved.

He has six balls, three volleyballs and three soccer balls, and uses them in turn. After the sixth he gets the first again, wherever it had rolled to.

Stop and Reset to start over, with the first ball in his hand and the score back to nothing. The weight you chose stays.

If the keys do nothing, click in the 3D view again. Keys don't control him while you are typing in the command window.

## 2. How he walks

He is the character from Tutorial 5. Motion matching picks what he should be doing from motion capture, and a trained network performs it under physics. There, a path on the ground told motion matching where to go. Here, the keys do:

- The keys give a direction, relative to the camera, and a speed: 0.8 m/s, or 1.2 m/s with Shift.
- He turns toward that direction at up to 3 radians a second. He slows down while he still has far to turn, because a sharp turn at speed is what trips him.
- The camera follows him. Drag in the view to turn it, and W still means "away from the camera".

He stops walking before he throws, so a throw takes about 3 s to leave his hand if you press Q while he is walking. He is simulated, so he can trip, and he has no get-up of his own. If he falls, Stop and Reset.

## 3. The ball in his hand

The ball is held against his palm by a weld, the kind of attachment you made in Tutorial 2. It still has its weight, and it moves with his hand. These balls weigh 0.27 and 0.43 kg, which hardly affects him.

![Close up: the volleyball held against the palm of his raised right hand, his other arm out in front of him](images/tutorial-7-throwing-things-at-people/figure-02.png)

*Figure 2. The ball is held against his palm.*

Reloading moves the next ball straight to his palm and welds it there. He doesn't reach for it. The balls he hasn't used yet wait in a row well behind him. They have to be there before you press Play, because that is when MuJoCo prepares the welds.

### Light and heavy

Keys 1 to 6 choose what the balls weigh, from the next throw on. The last column is how many of 12 throws hit in a test where the robots always defended themselves:

| Key | Weight | Speed | Hits |
| --- | --- | --- | --- |
| 1 | 0.1 kg (light) | 11.5 m/s | 0 |
| 2 | Each ball's own (normal) | 11 m/s | 0 |
| 3 | 2 kg (medium) | 8.5 m/s | 5 |
| 4 | 5 kg (heavy) | 7 m/s | 12 |
| 5 | 10 kg (very heavy) | 7 m/s | 12 |
| 6 | 20 kg (cannonball) | 7 m/s | 12 |

Light balls are easily knocked away. The heavier ones go through a block, and the heaviest can knock a robot over through its own hands. That counts as a hit too.

In his hand, every ball has its own weight. The network wasn't trained to swing a heavy ball, and the weight on the end of his arm pulls him over. With a 2 kg ball, he fell within a few throws in every test. So the weight changes 0.1 s after the ball leaves his hand, when it is clear of him. From then on it is a real weight in the simulation: it decides how hard the ball is to knock away, and how hard it pushes what it hits.

He throws a heavier ball slower, as if with the same effort, but never much slower than 7 m/s. Any slower, and he would have to lob it. The size of the ball doesn't change.

## 4. The throw

There was no throw in the motion capture, so this one is animated by hand. The network performs it under physics, like everything else he does.

![Four stages of the throw: holding the ball, cocked with his other arm out, his arm over the top, and the follow-through](images/tutorial-7-throwing-things-at-people/figure-03.png)

*Figure 3. The throw: holding the ball, the arm cocked, over the top, and the follow-through.*

When you press Q:

1. He stops, and stands still for a moment. If he is already standing, he starts at once.
2. He winds up and throws. Only his upper body throws. His legs stay as he stands, because the network wasn't trained on a throw, and a step or a shift of weight can topple him.
3. The weld comes off as his hand comes forward over his shoulder, about 1.2 s after Q if he was standing. At that moment the ball is given its speed and direction.

The ball's speed doesn't come from his arm. At its own weight, each kind of ball has its own speed:

| Ball | Weight | Speed |
| --- | --- | --- |
| Volleyball | 0.27 kg | 11 m/s |
| Soccer ball | 0.43 kg | 11 m/s |

![From the side: the volleyball in the air between the character and the two robots](images/tutorial-7-throwing-things-at-people/figure-04.png)

*Figure 4. On its way.*

### Who he throws at

He chooses **as the ball leaves his hand**, not when you press Q. Of all the robots, he considers those that are:

- **up**, with their middle at least 0.75 m off the ground, so none that is lying down;
- within **12 m** of the ball;
- within **40 degrees** to either side of the way he faced when you pressed Q.

He throws at whichever of those is **nearest the ball**. It isn't the one closest to straight ahead, and it has nothing to do with the camera or with whom he threw at last. If there are none, he throws straight ahead. So with both robots down, wait for one to get up. He aims a little high, so that gravity brings the ball down onto its chest.

A robot on its way up can be high enough to aim at before its ReachController is back in charge. Until then it doesn't defend itself, and a ball that hits it doesn't count as a hit.

## 5. Knocking it away

Each robot balances with a **ReachController**. That is a balance controller that can also reach for a point. Tutorial\_23\_Reach\_In\_Pain uses one to clutch where it hurts. Here it reaches for where the ball is going to be:

1. **As he winds up**, the robot he would throw at raises both hands in front of its chest. That takes it about 0.4 s.
2. **As the ball leaves his hand**, the robot works out where the ball will reach it, and moves the nearer hand there.
3. **As the ball arrives**, it sweeps that hand outward.

![Four moments: the robot with its hands up, the ball arriving, the ball at its hands, and the ball bouncing away](images/tutorial-7-throwing-things-at-people/figure-05.png)

*Figure 5. Hands up, and the ball is knocked away.*

Nothing decides beforehand whether it works. The hand and the ball collide, and the physics does the rest. In tests where the robots always defended themselves, they stopped every ball at its own weight (12 of 12), because their raised hands are in the way. At 2 kg, about half of the balls got through, and from 5 kg up, all of them did. Sometimes they block with the wrong part of the arm, and the ball goes anywhere.

So that they don't always win, a robot only sees half of the throws coming. The other half of the time, it doesn't defend itself. With that, about half of the throws hit (17 of 32 in a test, with each ball its own weight). The setting is **alert**: 1 is the hardest for you, and 0 the easiest. At 0.7, only 5 of 32 hit.

To see where a robot is reaching, type this in the command window (the hands are magenta, and the points they reach for are cyan):

```python
dance.actuator("balance_skeleton0", "show_reach", "on")
```

A hit on a robot's hands or forearms doesn't count as a hit: its MasterController is told to ignore them. Otherwise, every block would knock it down.

## 6. Being hit

The robots never switch from animation to simulation: they are simulated all along. What changes is **which controller is in charge**. Each robot has a MasterController, which hands it from one controller to the next:

| In charge | Until | Then |
| --- | --- | --- |
| ReachController (it balances, and blocks) | Something hits it with at least 50 N, other than on its hands and forearms, or it starts to fall | Fall controller |
| Fall controller | It lies still, face down | Get-up |
| Fall controller | It lies still, face up | Roll-over |
| Roll-over | It lies still, face down | Get-up |
| Get-up | 7 s have gone by | ReachController |

![Four moments: just after a ball hits a robot, the robot on its back propped on its hands, the robot on the ground, and the robot standing again](images/tutorial-7-throwing-things-at-people/figure-06.png)

*Figure 6. Hit, down, getting up, and standing again.*

A robot is usually back on its feet 12 to 16 s after a hit. Sometimes the first try fails, and it tries again, which takes longer. In a test of 70 hits with 5, 10 and 20 kg balls, 62 robots were up for good within 16 s, and all of them within 26 s.

To see what happened to a robot and why, type this in the command window:

```python
dance.generic("master_skeleton0", "history")
```

Each line is a change of controller, with its time and the reason, such as "Trunk\_comp hit by volleyball (374 N)". The other robot's is **master\_skeleton1**.

### Can a ball really knock a robot down?

At its own weight, it can't. A 0.27 kg volleyball at 11 m/s carries about 3 N s. The shove that knocks the character down in Tutorial\_49\_Fall\_And\_Get\_Up is 175 N s, nearly 60 times as much. A ball hits hard, at hundreds of newtons, but only for a few thousandths of a second.

At 20 kg it really can: that ball carries about 147 N s.

So at most weights, like the knockout in Tutorial 6, the hit is a stunt, in two parts:

1. **The switch.** The hit hands the robot from its ReachController to its fall controller, which doesn't try to keep it standing.
2. **The shove.** If the ball caused the switch by hitting it somewhere other than its hands and forearms, the robot is also shoved the way the ball was going, with 700 N for 0.25 s. That is the same 175 N s. For a lighter or heavier ball, the shove is in proportion to the ball's momentum, from 0.3 to 2 times that.

Try each part on its own. With the shove off, only the switch is left:

```python
knock["force"] = 0
```

Throw a ball. The robot still goes down, because nothing is balancing it. Then try `knock["force"] = 1500`, and put it back to 700 when you have finished.

## 7. Change the throw

The throw is a table of poses near the top of **learning/throw\_motion.py**. Each row is a time, and the angles of his joints then, in degrees, for a left-handed throw. The right-handed one is its mirror image. Stunt Double draws a smooth curve through the rows.

| Row | What it is |
| --- | --- |
| 0.00 | As he stands |
| 0.30 | The ball comes up in front of him |
| 0.56 | Cocked: his elbow up, his other arm pointing |
| 0.68 | His chest turns, with his arm left behind |
| 0.78 | His arm comes through |
| 0.88 to 1.38 | The follow-through |
| 1.75 | As he stands again |

Give him a bigger wind-up:

1. Open **learning/throw\_motion.py** in a text editor and find the row that starts with 0.56.
2. Its chest angles are **(-6, 30, -3)**. The middle one is how far his chest turns away from the target. Change 30 to **45**.
3. Save the file, load the scene again, and throw.

The notes above the table say which way each angle turns. Make small changes, and throw a few times after each one. The network can only follow so much: a bigger or faster movement may make him stumble. When all his chest's turns were about a quarter bigger than they are now (38 degrees in this row), he fell about once in 185 throws. His chest can turn 55 degrees at most. The ball leaves his hand only while the hand is above his shoulder and moving forward. If your throw never does that, the ball goes 2.5 s after the throw starts.

## 8. The settings

The scene's settings are at the top of **scripts/tutorials/Tutorial\_50\_Throwing\_Things\_At\_People.py**. Change one, save, and load the script again:

| Setting | Default | What it does |
| --- | --- | --- |
| people | 2 robots | Where each stands: (m to his left, m ahead of where he starts). Add a line for a third |
| balls | 6 balls | His balls, in the order he gets them: "volleyball" or "soccerBall", which are about the same size. One is enough: he gets it back each time |
| hand | "Right\_Hand" | The hand he throws with, or "Left\_Hand" |
| speeds | 11 m/s for both | How fast he throws each kind at its own weight |
| aim | True | False: always straight ahead, the way he faces |
| shove | 700 N | What a hit by a ball of its own weight adds, for 0.25 s. 0: no shove |
| hitForce | 50 N | The least that counts as a hit |
| weights | 6 keys, 0.1 to 20 kg | What each key has the balls weigh: (its name, kg). None is each ball's own weight. Add more keys, such as "7" |
| defend | True | False: the robots never try to knock the balls away |
| alert | 0.5 | The chance, each throw, that the robot he throws at sees it coming: 0 (never) to 1 (always) |

Three robots and six balls is about the most there can be. With more, MuJoCo doesn't prepare the welds that hold the balls, so the script stops and says so. Leave some space between the robots: things that start inside each other fly apart.

## What next

All of these can be typed in the command window while the scene is open. The ones that do something now need the simulation to be playing:

| Command | What it does |
| --- | --- |
| `thrower.throw()` | Throws, as Q does |
| `reloader.reload()` | Reloads, as E does |
| `thrower.speeds["volleyball"] = 18` | Throws the volleyballs at 18 m/s, at their own weight |
| `thrower.aim = False` | Throws straight ahead |
| `thrower.set_weight(15)` | Makes the balls weigh 15 kg from the next throw on (`None`: their own weight) |
| `thrower.guards[0].alert = 1.0` | Has the first robot always defend itself |
| `thrower.score` and `thrower.blocks` | The score: [throws, hits], and how many were knocked away |
| `steer.run = 1.4` | Goes faster with Shift, and less steadily |
| `dance.simulator("soccerBallsim", "launch", 0, 6, 0)` | Sends the first soccer ball straight up at 6 m/s (look behind him) |
| `dance.simulator("volleyballsim", "roll_time", 3.0)` | Lets the first volleyball roll farther: it takes 3 s, not 0.5 s, to slow to about a third of its speed |

The scene is built in layers, and each is a scene of its own that you can load and read:

- **learning/try\_steer.py**: walking him from the keyboard;
- **learning/try\_pickup.py**: holding things. On its own, it has a desk with balls on it: walk up to it, and E picks one up;
- **learning/try\_throw.py**: the throw, the aiming, the reloading and the robots. On its own, it uses the desk too, so he picks up each ball before he throws it.
