## Overview

* **Genre** - Choice-based Simulation
* **Codename** - Slipstream
* **Theme** - Sci-Fi
* **Setting** - Space
* **Platform** - Desktop PC / Mobile Phone
* **Engine** - Rez

## Purpose
This project is an effort to showcase Rez, an interactive fiction game authoring system. Rez's strength lies in separating content, logic and presentation.

## Scope
The game's initial scope will be purposefully small and limited. Minimum features will be determined with support for future, complex mechanics.

## Inspiration
* [Space Trader](https://en.wikipedia.org/wiki/Space_Trader_(Palm_OS))
* [Wing Commander: Privateer](https://en.wikipedia.org/wiki/Wing_Commander:_Privateer)
* [SPAZ](https://en.wikipedia.org/wiki/Space_Pirates_and_Zombies)
* [EVE Online](https://en.wikipedia.org/wiki/Eve_Online)

## Campaign
You are a Terran (human) in the Sol System (Earth) with a small ship, modest equipment and a handful of credits. There is one alien species we have met and formed an alliance with. Relations are peaceful, though formal.

## Gameplay
You pilot a ship in a choice-based manner. Available actions may include: attack, scan, mine, navigate, buy/sell, communicate, upgrade, recruit/dismiss, research, build, salvage, disable, evade, eject, dock/depart, etc. Story specific actions may also present themselves in related activities or dialog choices.

> _Note: Project scope will dictate available actions, ship components and content._

## Player Goal
The main goal is to grow in power/ability in order to explore the galaxy and experience the story. As you upgrade your ship, new gameplay experiences reveal themselves.

## Universe
* **Galaxy** - The explorable map is a galaxy broken up into star systems.
* **Star Systems** - Each system consists of points of interest including: stars (rare binary), planets, moons, asteroids, stations, beacons, jump gates (fast travel to receiving gate), shipyards, debris, derelict craft, comets (rare), etc.
* **Destinations** - Each location offers some form of interactivity and content.

## Ship
* **Hull** - Each hull features fore, mid, aft sections with hardpoints for modules.
* **Reactor** - Power output limits the modules that can be use/installed.
* **Modules** - Types of components include: reactors, guns (beam/particle), turrets, launchers (missile, torpedo), shields, armour, scanners, engines/propulsion, cargo/ship/drone bays, crew quarters, cloaking device, tractor beams, mining/refining, repair droids, etc.
* **Statistics** - General ship properties may include: mass, acceleration, maneuverability, speed, hull integrity, armour, shield strength, power output, cargo capacity, fuel, weapon power, crew capacity, etc.

## Acquiring Wealth
* Different jobs will be available from most locations, such as: retrieval, escorting, bounty hunting, assassination, transporting , etc. and rewards are given upon completion.
* How you conduct yourself forms a profession of sorts: merchant, pirate, bounty hunter, security, miner, manufacturer, explorer, scavenger, etc. (The game understands these activities and content will change based on your activity.)

> _Note: Betting and casino gambling is also a possibility, but tends to degrade gameplay so might be left out or simply limit bets/winning._

## Encounters
* Travelling between locations (and sometimes at destinations) you will encounter: pirates, security patrols, distress signals, convoys, comets (rare), etc. with their own set of choices to make.

## ⚠️ Alien Species
While life on other planets exists, I'm not sure if other space fairing species are needed for this game. If aliens are introduced, it would be a major plot device and not for variety's sake.
  
## v0.1 Implementation
* The map is generated with a small number of systems forming a rudimentary galaxy.
* At the center lies a massive black hole (dangerous amounts or radiation and matter), beyond that are arms that slightly spiral out containing solar systems. Each arm is considered a region with inner (core), middle (main) and outer (rim). _(I think dispersing stars in a pattern close to the Milky Way will be interesting visually.)_
* Each system contains orbiting bodies around a star.
* These bodies can be visited. If in the populated middle region, each system will have a station for refueling. Inner and outer region systems are sparsely populated and may not have stations.
* The player's ship will have 3 jumps worth of fuel capacity.
* The player has a fixed number of credits for fuel costs.
* At this point, the game provides no method of earning money nor interacting with anything beyond navigating the galaxy.
* This will be a good exercise for building a user interface and creating a base framework for the game.