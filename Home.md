*the current page isn't finished and it' a WIP*

## What is TFT Comp Creator?

TFT Comp Creator is a program that was created by Dragitz. It allows the user to create, discover and find new unique compositions outside of the meta environment. The tool provides lots of customization options and can act as a middle-man between you and the game.

## Table of features:

### **Main Tab**

#### **Rules**
- ##### **Comp size**  
  Simply how many champions you want in your comp. Not a level, meaning a size of 6 can include level 5 units.

- ##### **Depth lvl.**  
  Based on the `Depth Level` value, the program identifies the most frequent traits. For example:
   - A `Depth Level` of 3 will prioritize the top 3 most frequent traits in the composition.
   - Note: Greater values will increase the quality of findings, but also time to compute
   
- ##### **Min Upgrades**

	The **Min Upgrades** feature calculates the total upgrade levels across all active traits in the composition. This helps users understand how well their traits have progressed toward stronger synergies.

	**How It Works**
	1. **Trait Progression Analysis**  
	   Each trait in the composition is evaluated against its predefined breakpoints, which represent specific thresholds for increasing the trait's power.

	2. **Upgrade Calculation**  
	   - For each active trait:
		 - The program checks which breakpoint the trait has currently reached.
		 - If the trait has progressed beyond its initial breakpoint, the program adds the progression level (upgrade count) to the total.

	3. **Result**  
	   The sum of all upgrade levels across all active traits is returned as the total upgrades for the composition.
	
	**Visual Example**
	
	All comps in the screenshot have an upgrade level of 2

	![image](https://github.com/user-attachments/assets/408413dc-f847-4f15-8cef-7a8b7c230b06)

- ##### **Min Upgrades on included traits**  
  This one is pretty similar to the "min upgrades" but it focuses on traits that have been specified in the "Include / Exclude" tab
  
- ##### **Min/Max active traits**  
   For a trait to be considered active it must meet or exceed its minimum breakpoint and is not a unique trait with no further progression possible
   
   For example, the following comp is considered to have 0 active traits
   
   ![image](https://github.com/user-attachments/assets/7de73433-b07f-4d1f-b192-cdec131773ba)

- ##### **Min/Max active traits**  
   This calculates the total inactive traits, which is the opposite of an active one.

   The above screenshot contains 3 inactive traits
