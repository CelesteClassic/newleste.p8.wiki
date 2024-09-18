# Reflection Level Jam How-To's

Make sure to check the jam page on the [To-do List](https://docs.google.com/spreadsheets/d/1z7RCmGUmP8TGbfi5XJWio7TTJ4il9PwIJaaA_k9O60I/edit?usp=sharing) to make sure you aren't making a level that someone else already made!

## The basics

### The editor.

You will need to use [Newlestehorn](https://github.com/gonengazit/newlestehorn) to create maps for the jam. You can read a tutorial for the editor [Here](https://github.com/CelesteClassic/newleste.p8/wiki/Working-with-newlestehorn). 

Download the editor from the Newlestehorn github, linked above. Key shortcuts are shown there as well.

### The cartridge itself

There are a few specifics to mapping using newleste.p8's Reflection cart:

* Crystal spinners extend in their facing direction.
* Badeline markers can be placed using tiles 224-256 (numbered in hexadecimal order, red and blue)
* Decoration objects are in the shared map space, so you will have to either keep levels small, or use hex level loading. (check in with anti first cause I don't remember if I managed to fit that back in)
* Since deco is in the shared space, you will need to use the pico-8 editor to place decoration objects. If you cannot, that is okay.
* Anti or any other map consolidators can do decoration for you if you don't want to / cant.
* Try to keep decoration in a similar style to newleste's reflection. A deco template is available in the 2 built in levels.
* Try to keep your amount of camera triggers to a minimum, we are very low on tokens.

## The not-so-basics

### In-Depth mapping guide (With screenshots)

[Tiling Guide - Reflection](https://github.com/CelesteClassic/newleste.p8/wiki/Tiling-Guide-%E2%80%90-Reflection)

### In-Depth mapping guide, Badeline bossfight rooms (With screenshots)

[Mapping Guide - Reflection - Badeline Boss](https://github.com/CelesteClassic/newleste.p8/wiki/Mapping-Guide-%E2%80%90-Reflection-%E2%80%90-Badeline-Boss)
