# Dominik Ilnicki

I am a co-founder of [Frame Robotics](https://framerobotics.ai). We help companies automate recurring work with robots. We take care of integration and testing on site, and operators get a single interface where they assign tasks in plain language and see how the robots are doing in every location.

Our first pilots are in agriculture and retail. On farms we are testing livestock monitoring and perimeter inspection. For retail we are preparing pilots for shelf replenishment and online order fulfillment. Each pilot has to show how much work the robots can reliably handle, how much staff time they save, and whether that justifies a wider rollout.

[![Two simulated robots with the same task. The left one misses the cube and carries on with an empty hand. The right one goes back and picks it up.](https://raw.githubusercontent.com/Ilniczak/second-try/main/media/second-try.gif)](https://github.com/Ilniczak/second-try)

This is my own experiment, second-try. The robot on the left misses the cube and carries on with an empty hand. The one on the right feels that nothing is there and tries again. Both run the same trained policy.

I also study Management and AI at Kozminski University. I came to robotics from software, because it fascinates and excites me and I see huge potential there. I think the AI we know today is only the beginning of something bigger, and that the real breakthrough will come when it learns to work with its hands.

## Robotics

I have been learning robotics for some time now, and these projects of my own are how I do it. Most of them look for mistakes that nobody notices, in robots or in the data they are trained on.

- [second-try](https://github.com/Ilniczak/second-try) notices a failed grasp from the gripper and repeats it. On 500 new simulated scenes its success rate rose from 86.2% to **93.0%**.
- [flatbot-sim](https://github.com/Ilniczak/flatbot-sim) checks in simulation whether a home robot could cope with a flat before anyone buys the robot. With its arms at stock height it carried a mug to the kitchen in **0 of 60** trials, with the arms 13 cm higher in **59 of 60**. [Try your own flat](https://ilniczak.github.io/flatbot-sim/planner.html) in the browser.
- [ghost-grasps](https://github.com/Ilniczak/ghost-grasps) finds recordings where the hand grasps but the gripper sensor is dead, then reads the missing signal from the camera. One public dataset had **779** of them.
- [other-hand](https://github.com/Ilniczak/other-hand) checks from motion whether a dataset's cameras have the right names. Left and right were swapped in **38 of the 542** two-arm datasets with a clear answer. [Look up a dataset](https://huggingface.co/spaces/Ilniczak/wrist-camera-check) in the browser.
- [worth-it](https://github.com/Ilniczak/worth-it) calculates the highest price a warehouse can pay for a picking robot. With my starting values the same robot is worth **more than twice as much** in Germany as in Poland. [Move the sliders](https://ilniczak.github.io/worth-it/) in the browser.

The robot results come from simulation and public recordings. I have not tested them on a physical robot, and each README says what else the numbers leave open.

## Software

Three of my web apps are public, all about Warsaw.

- [gry.waw.pl](https://gry.waw.pl) is a set of ten short browser games about the city, in Polish and without a framework ([code](https://github.com/Ilniczak/gry-waw)).
- [stolik](https://stolik-lime.vercel.app) is a map of cafés, coworking spaces and libraries, rated for working on a laptop ([code](https://github.com/Ilniczak/stolik)).
- [Słońce na końcu ulicy](https://slonce-na-koncu-ulicy.vercel.app) calculates when the sun sets exactly at the end of ten Warsaw streets, and where to stand to see it ([code](https://github.com/Ilniczak/slonce-na-koncu-ulicy)).

I build with the help of AI tools. If you find a mistake in my numbers, please open an issue in that project.
