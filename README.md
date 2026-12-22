# StartHere
Start Here: Drosophila Drug Interaction Assay (DDIA)
The DDIA is an open-source device that records how individual fruit flies interact with a drug-containing liquid food over several days. We built it to study escalating amphetamine use in Drosophila melanogaster.

Each device has eight wells, with one fly per well. When a fly touches the liquid food, it completes a small electrical circuit, and the contact is recorded as a change in voltage. MATLAB scripts then measure how much, how often and how strongly each fly interacts with the food.

The signal reports contact with the food, not the volume swallowed.

Where to find things

Step,	What you need,	Where it is
1. Make the parts	CAD files, circuit board files, parts list	Fabrication
2. Assemble the device,	Assembly diagram and assembly guide,	This repository
3. Test it and run flies,	DDIA Operating Protocol,	This repository
4. Record and analyze	Arduino, Python and MATLAB code,	Programming-and-Analysis
Some files are on branches. The circuit board files and all of the code are not on the main branch of their repositories. Follow the links in each README, or use the branch menu at the top left of the file list.

Files in this repository
File,	Contents
AssemblyWorkflow.png	The 12 assembly steps on one page
Supplemental Information to Assembly Workflow.docx	How the device is designed, made and assembled
DDIA Operating Protocol.docx	Leak and signal tests, the 5-day amphetamine experiment, cleaning, exclusion rules, troubleshooting, and a printable daily run sheet
The experiment in brief
Before each session: flies are food-deprived on 1% agar for 17 hours.
Each session: every fly is recorded for 1 hour a day, for 5 days.
Days 1 and 2: all flies receive 500 mM sucrose.
Days 3 to 5: control flies receive 500 mM sucrose, and amphetamine flies receive 500 mM sucrose with 500 µM amphetamine.
Amphetamine is a controlled substance. Follow your institution's rules for handling, storage and disposal.

About the name
FLIXA and FLIEA are earlier names for this device. FLIXA still appears on the printed circuit board and in some code.

Full citation details will be added on publication.

A full video walkthrough of the system regarding construction and assembly, fine-tuning, troubleshooting, device cleaning, and fly loading and unloading is available here:
https://youtu.be/eCyWDmSdrSM

Contact
Please contact the corresponding author, Aurelio Galli, Department of Surgery, University of Alabama at Birmingham.
