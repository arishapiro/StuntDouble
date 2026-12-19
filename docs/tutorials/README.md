# Stunt Double tutorials

Step-by-step guides to Stunt Double's interface, each with screenshots. Work through them in
order: each builds on the one before. Each is here as Markdown (read it on GitHub, or in any
Markdown viewer) and as a PDF (to read offline or print).

| | Tutorial | What you do | |
| --- | --- | --- | --- |
| 1 | [The Basics](tutorial-1-the-basics.md) | Drop a ragdoll, pose it (joints and IK), launch it, measure the damage, hang it by one hand | [PDF](tutorial-1-the-basics.pdf) |
| 2 | [Objects and Collisions](tutorial-2-objects-and-collisions.md) | Add a ball and a wall: shoot the ball at him, fall onto it, hold and throw it | [PDF](tutorial-2-objects-and-collisions.pdf) |
| 3 | [Controllers and the Timeline](tutorial-3-controllers-and-the-timeline.md) | Balance, pose, jump and hybrid controllers, and timed events on the timeline | [PDF](tutorial-3-controllers-and-the-timeline.pdf) |
| 4 | [IK, Motion Capture and Rendering](tutorial-4-ik-motion-capture-and-rendering.md) | Keep an IK pose, play motion capture, render a video and its control passes | [PDF](tutorial-4-ik-motion-capture-and-rendering.pdf) |
| 5 | [Paths and Actions](tutorial-5-paths-and-actions.md) | A learned robot walks an obstacle course: steer it with a path, script its actions on the timeline, kick a ball into a goal | [PDF](tutorial-5-paths-and-actions.pdf) |
| 6 | [Robot Fight](tutorial-6-robot-fight.md) | Two robots walk up to each other and trade punches; choreograph the fight and stage a knockout | [PDF](tutorial-6-robot-fight.pdf) |
| 7 | [Throwing Things at People](tutorial-7-throwing-things-at-people.md) | Throw light and heavy balls at robots from the keyboard; they try to knock them away, fall when hit and get up again; edit the throw | [PDF](tutorial-7-throwing-things-at-people.pdf) |
| 8 | [Animated Until Hit](tutorial-8-animated-until-hit.md) | Throw as you walk, at robots that are animated until something hits them: physics takes over, they fall and get up, and are animated again | [PDF](tutorial-8-animated-until-hit.pdf) |
| 9 | [Stunt Playground](tutorial-9-stunt-playground.md) | Walk the 21-body character about from the keyboard, shove him over and watch him get up, have him lie down and roll | [PDF](tutorial-9-stunt-playground.pdf) |

The scenes they use are in the Scripts menu (`scripts/tutorials/`); the numbered tutorial
scripts there (Tutorial_01 to Tutorial_53) are separate example scenes, explained at the top of
each script. Tutorials 5 to 9 use five of them: Tutorial_47_Obstacle_Course,
Tutorial_48_Robot_Fight, Tutorial_50_Throwing_Things_At_People,
Tutorial_51_Animated_Until_Hit and Tutorial_53_Stunt_Playground.

## Updating them

Tutorials 1 to 6 are exports of the guides as written in Claude Docs, where they are edited:
[1](https://claude.ai/artifact/4vFdsfr6uKy9BWHReK5DMX),
[2](https://claude.ai/artifact/FRfC3vF1oFnh69Fge1WhVi),
[3](https://claude.ai/artifact/4eveA6uCrNUhMwVzB4Awne),
[4](https://claude.ai/artifact/PmkLWJDuxKduLcu1vcgsSJ),
[5](https://claude.ai/artifact/W5nhLu8GGqgQXX2JJirAGL),
[6](https://claude.ai/artifact/TwuSeQR2xzf3NvLuowiqVT).
After changing one, export it again (Markdown and PDF), and its screenshots to
`images/<tutorial>/figure-NN.png` in the order the figures appear; the Markdown export leaves a
placeholder where each picture goes, to be replaced with a link to its screenshot.
(Tutorials 5 and 6's PDFs were printed from their Markdown with Chrome, in the same layout;
they can be exported from Claude Docs instead, like the others.)

Tutorials 7 to 9 were written here, as Markdown: edit that, then print the PDF again (with
Chrome, in the same layout) with, for example,

    python3 docs/tutorials/make_pdf.py docs/tutorials/tutorial-7-throwing-things-at-people.md
