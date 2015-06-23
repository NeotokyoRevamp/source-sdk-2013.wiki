# Neotokyo:Revamp Design Reference (SDK2013)

## Project early goals and scope: 

* Recreate Neotokyo mechanics in Source 2013 engine, along with some obvious bug fixing. 

* Create dependencies to Neotokyo art assets instead of directly copying them to the project, thus keeping it completely open source. 

* Keep modified assets separate (if any) and make an installer (compressed file) to import them / link them, thus avoiding potential copyright issues if they arise before we manage to get into contact with the original Radi-8 team. 

* Release the engine modification as open-source.

##### Possible extra goals: 

* Move the NT:R project to Source2 (or some promising engine) when the time arises. 

* Start a follow-up project further modifying Neotokyo gameplay.
 

## Project phases ##

1) Early phase of development: very basic stage where we figure out how to handle decompiling, recompiling, editing art assets, etc.

2) Middle phase of development: porting is mostly possible without too much of a hassle. With flexibility in mind, we can look for ways to tweak things and make them prettier than they used to, but not change anything drastically. 

3) Late phase of development:  we can add new assets to existing ones, add modified versions as potential candidates for default ones, add long term flexibility features.

## 1. Early stage:

**Main menu**:
It can be exactly the same for now, no problem. Same background, same font (if necessary).


**Game mechanics:** 

* Capture the ghost only. 

**Maps:** the reference maps we'll be working on first will be
* nt_subsurface_ctg 
* nt_rise_ctg

See if we can decompile and recompile for SDK2013 and have too many missing elements or anything really broken.

**Materials:**

**Player Models:**

**Weapon models:**

**Sounds effects:** 

**Team selection menu**

**Class selection menu**

**Weapon selection menu**

** Most obvious bug fixes:**

**Game mechanics to be worked on**
* Bunny hopping for Recons
* Higher friction after sprinting, less sliding after a power jump

**Server side:**

**HUD**: 
* Keep the same layout and looks for now. 
* We can get rid of squads, the general consensus is that they are useless. 
* Remove the red icon warning when aiming at a team mate
* Switch the default crosshair for a custom one made
* Scoreboard! just keep the default one for now, whatever.

## 2. Middle phase :

**Main menu**: 
* Add customization menu where ea



**Game mechanics:** Death match + Custom mode (in which rules could be scripted easily through LUA scripts if possible). 

## 3. Late phase, long term scope: 
###### **Map design**: we need to rework maps and add physics based / destructible elements. 
###### **









