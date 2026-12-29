# Dominik Ilnicki

I am a co-founder of [Frame Robotics](https://framerobotics.ai). We help companies automate recurring work with robots. We take care of integration and testing on site, and operators get a single interface where they assign tasks in plain language and see how the robots are doing in every location.

Our first pilots are in agriculture and retail. On farms we are testing livestock monitoring and perimeter inspection. For retail we are preparing pilots for shelf replenishment and online order fulfillment. Each pilot has to show how much work the robots can reliably handle, how much staff time they save, and whether that justifies a wider rollout.

<table>
<tr>
<td width="50%"><a href="https://ilniczak.github.io/will-it-vacuum/"><img src="https://raw.githubusercontent.com/Ilniczak/will-it-vacuum/main/docs/media/film.webp" width="100%" alt="A drawing rises into a model of a flat. A robot vacuum maps it, cleans it and drives home."></a></td>
<td width="50%"><a href="https://ilniczak.github.io/will-it-carry/"><img src="https://raw.githubusercontent.com/Ilniczak/will-it-carry/main/media/robot.gif" width="100%" alt="A robot with two arms on a trolley grips a mug and puts it on the kitchen island."></a></td>
</tr>
<tr>
<td><b><a href="https://ilniczak.github.io/will-it-vacuum/">Will it vacuum?</a></b> Draw your flat and watch.</td>
<td><b><a href="https://ilniczak.github.io/will-it-carry/planner.html">Will it carry?</a></b> Set up your room and check.</td>
</tr>
</table>

These two are my own projects. Both are simulations and open in your browser.

I also study Management and AI at Kozminski University. I came to robotics from software, because it fascinates and excites me and I see huge potential there. I think the AI we know today is only the beginning of something bigger, and that the real breakthrough will come when it learns to work with its hands.

## Test a robot before you buy it

I have been learning robotics for some time now, and projects of my own are how I do it. These three ask what you would want to know before a robot arrives: does it fit, can it do the job, and what is it worth?

- [will-it-vacuum](https://github.com/Ilniczak/will-it-vacuum) is a robot vacuum simulator. The robot starts with an empty map, finds its way, cleans and drives home. If it does not fit, you learn what to move and how far. You can also [race your own cleaning algorithm](https://ilniczak.github.io/will-it-vacuum/arena.html) against mine.
- [will-it-carry](https://github.com/Ilniczak/will-it-carry) sends a robot with two arms to fetch a mug. With its arms at stock height it brought the mug to the kitchen in **0 of 60** trials, with the arms 13 cm higher in **59 of 60**.
- [worth-it](https://github.com/Ilniczak/worth-it) calculates the highest price a warehouse can pay for a picking robot. With my starting values the same robot is worth **more than twice as much** in Germany as in Poland. [Move the sliders](https://ilniczak.github.io/worth-it/).

## Mistakes that nobody notices

A robot can fail without knowing it, and so can the data it learns from.

- [second-try](https://github.com/Ilniczak/second-try) notices a failed grasp from the gripper and repeats it. On 500 new simulated scenes its success rate rose from 86.2% to **93.0%**.
- [ghost-grasps](https://github.com/Ilniczak/ghost-grasps) finds recordings where the hand grasps but the gripper sensor is dead, then reads the missing signal from the camera. One public dataset had **779** of them.
- [other-hand](https://github.com/Ilniczak/other-hand) checks from motion whether a dataset's cameras have the right names. Left and right were swapped in **38 of the 542** two-arm datasets with a clear answer. [Look up a dataset](https://huggingface.co/spaces/Ilniczak/wrist-camera-check).

The robot results come from simulation and public recordings. I have not tested them on a physical robot, and each README says what else the numbers leave open.

## Software

Four of my web apps are public. Three of them are about Warsaw.

- [SkillPath](https://www.skillpath.pl) turns "I want to learn the guitar" into a study plan made of YouTube videos. The AI plans the modules but is never asked for a link, because language models make links up. Every video comes from YouTube search. The live site is a demo in Polish with four plans prepared in advance ([code](https://github.com/Ilniczak/skillpath)).
- [gry.waw.pl](https://gry.waw.pl) is a set of ten short browser games about the city, in Polish and without a framework ([code](https://github.com/Ilniczak/gry-waw)).
- [stolik](https://stolik-lime.vercel.app) is a map of cafés, coworking spaces and libraries, rated for working on a laptop ([code](https://github.com/Ilniczak/stolik)).
- [Słońce na końcu ulicy](https://slonce-na-koncu-ulicy.vercel.app) calculates when the sun sets exactly at the end of ten Warsaw streets, and where to stand to see it ([code](https://github.com/Ilniczak/slonce-na-koncu-ulicy)).

[airpointer](https://github.com/Ilniczak/airpointer) turns an AirPods case into a mouse for the Mac. The original is by [Andy Gao](https://github.com/musubipapi/airpointer). I added a desk mode where you slide the case like a mouse, scrolling by twisting it, and a double flick to switch spaces.

I build with the help of AI tools. If you find a mistake in my numbers, please open an issue in that project.
