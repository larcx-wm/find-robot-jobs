# What was found: Find robot jobs

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Indirect but real. AIChamp charges for the one-job version, and Agility has built a formal screening programme because some customer workflows do not suit a humanoid. No survey was found saying that picking the first task is the main obstacle. A news report on PwC's survey of over 1,000 US decision-makers says 78% prefer to wait and see how others fare with new automation, which points to caution more than to not knowing where to start (https://www.techtarget.com/news/physical-ai-ambitions-outpace-manufacturing-readiness/886721/).

## Who might pay
Operations heads at mid-size factories and warehouses, robot installers who must price a job before a trial, and robot makers screening customers.

## What the second check changed
The first answer said nobody finds and ranks a site's jobs for robots. That is only true if it must be done from video. HowToRobot's AI turns a plain-language description of an operation into a prioritised list of automation candidates, its free plan includes unlimited candidates, and it sells an on-site walk-through to find opportunities. Fraunhofer IPA sells a workshop that identifies and rates possible humanoid uses inside a company. So the ranking step is cheap or free, and the simulation step is on sale. The only part that needs a world model is predicting speed and failure rate, and the best evidence is against it: in 419 paired real trials a world model could rank robot policies correctly while getting 46% of verdicts wrong and underestimating success by 43 points. I lowered promise from 3 to 2 because the simple alternative covers most of the job and the world-model part is the weakest link.

## Closest matches
- [HowToRobot](https://howtorobot.com/) (company, near): Its AI works through a described operation and builds a list of automation candidates ranked by potential, then helps define the project and collect supplier quotes; the pages I opened do not mention analysing video or using a world model.
- [HowToRobot Automation Feasibility Assessment](https://howtorobot.com/uncover-potential) (company, near): Sells an on-site walk-through of a factory to find workable automation opportunities and help put them in order of priority.
- [HowToRobot pricing](https://howtorobot.com/pricing) (company, near): Shows a free plan with unlimited automation candidates, a $299 one-time starter package and plans at $399 and $799 a month.
- [Fraunhofer IPA humanoid robot services](https://www.ipa.fraunhofer.de/en/business-solutions/automated-intralogistics-manufacturing-and-assembly-systems/humanoid-robots-at-Fraunhofer-IPA.html) (other, near): A research institute offering workshops that identify possible humanoid robot uses in a company, rate their value and check which manual processes are suitable; people do this, with no video analysis described.
- [Invisible AI](https://www.invisible.ai/) (company, loose): Cameras record every work cycle on factory lines and software shows what to fix next; its home page does not offer ranking of jobs for robots.
- [Almetra home page](https://almetra.ai/) (company, loose): Sells cameras and AI that find slow steps and lost capacity on factory lines at firms such as Bosch and Grundfos; the part of the page I read pitches improving existing lines, not choosing robot tasks.
- [AIChamp](https://aichamp.com/) (company, near): For $4,870 per project, a factory sends video of one manual job and in two weeks gets people, programmed robots and learning robots compared in a 3D simulation, with cycle time, changeover and payback; the page does not mention a world model and its report figures are labelled as samples.
- [DoDAO Robotics](https://dodao.io/robotics/simulation) (company, near): Takes a description or phone video of a task, models the robot cell in a simulator and reports success rates before hardware is used; it lists learned dynamics or world models as one possible method and says results must still be confirmed on hardware.
- [Almetra (formerly Deltia)](https://thenextweb.com/news/berlins-almetra-raises-e16-3m-to-turn-factory-video-into-live-data) (company, near): Puts cameras above assembly lines at firms including Bosch and ABB and analyses each work step to find lost output; it raised 16.3 million euros and plans robotics applications, but the article does not say it ranks jobs for robots.
- [Agility Robotics Customer Acceleration Program](https://agilityrobotics.com/content/agilitys-humanoid-deployment-process) (in house, near): Agility screens a customer's workflows for fit, then recreates the chosen one in simulation and at its own site before an on-site pilot; this is done for its own robot sales and the page does not mention video analysis.
- [Microagi (Atlas)](https://siliconangle.com/2026/07/16/microagi-nabs-55m-teach-factory-robots-work/) (company, loose): Records work on customers' factory floors and uses the data to adapt existing robot models to that plant; it teaches robots chosen tasks and the article does not describe choosing them.
- [Correlation Is Not Agreement (TwinTrial)](https://arxiv.org/abs/2612.26425) (paper, loose): Compares world-model predictions with 419 real robot trials and finds a model can rank robot policies correctly while getting 46% of single verdicts wrong and underestimating success by 43 points.

## Turned out not to match
- Almetra: its own site sells finding lost capacity on existing lines; robotics appears in the funding article only as a future plan, so it is loose and not near.
- DoDAO Robotics: a software development shop that builds simulated robot cells for client projects, not a service that finds or ranks jobs, so it is weak support.
- Microagi: teaches robots chosen tasks on site and does not choose them, as the first answer said.
- AIChamp is real and priced, but its report figures are labelled samples and the company logos are under 'expert network', so they do not show paying customers.

## World model companies whose pages mention it
- [RLWRLD](https://www.rlwrld.ai/en/business/rx) (sells it, partly): It sells a study that breaks a customer's operation into tasks, judges which can be automated and ranks them by business impact; this is consulting, with no video watching or world-model prediction mentioned.

## LLM companies it came from
Skan AI, BaseFrame, Cofia, Autostep, Duvo, Reflow, Quotr, Uptool
