1. [Introduction](#introduction)
1. [Parts](wiki/parts)
1. [Resources](wiki/Resources)
1. [Technology](wiki/Technology)
1. [Guides and Frequently Asked Questions?](wiki/Guides-and-Frequently-Asked-Questions)


## Introduction

KSP Interstellar is a plugin for Kerbal Space Program, designed to encourage bootstrapping toward ever more advanced levels of technology as well as utilizing In-Situ resources to expand the reach of Kerbal civilization.

Players will first gain access to contemporary technologies that have not been widely applied to real space programs such as nuclear reactors, electrical generators and thermal rockets.  By continuing down the tech tree and performing more research, these parts can be upgraded and later surpassed by novel new technologies such as fusion and even antimatter power.

We attempt to portray both the tremendous power of these technologies as well as their drawbacks, including the tremendous difficulty of obtaining resources like antimatter and the difficulties associated with storing it safely.  The goal being to reward players who develop advanced infrastructure on other planets with new, novel and powerful technologies capable of helping Kerbals explore planets in new and exciting ways.

The principal goal of KSP Interstellar is to expand Kerbal Space Program with interesting technologies and to provide a logical and compelling technological progression beginning with technologies that could have been available in the 1970s/1980s, then technologies that could be available within the next few years, progressing to technologies that may not be available for many decades, all the way out to speculative technologies that are physically reasonably but may or may not ever be realizable in practice.

## Parts

### Conventional Propulsion
* [Aluminum Hybrid Rocket](wiki/Aluminum-Hybrid-Rocket) - Hybrid solid/liquid oxygen rocket that is easy to refuel but has moderate thrust and low specific impulse, easy to refuel
* [Deinonychus 1D Liquid Methane/Oxygen Engine](wiki/Deinonychus-1D-Liquid-Methane-Oxygen-Engine) - Advanced Liquid Rocket Engine that uses dense but non-toxic fuel.
* [DT Vista Inertial Fusion Engine](wiki/DT-Vista-Inertial-Fusion-Engine) - A laser pumped inertial fusion engine
* [Thermal Rocket Nozzle / Thermal Turbojet](wiki/Thermal-Rocket-Nozzle-and-Thermal-Turbojet) - Uses the thermal power of a reactor to heat propellant and produce thrust
* [Plasma Engine](wiki/Plasma-Engine) - Uses electrical power to expel an exhaust plasma
* [Solar Sail](wiki/Solar Sails) - Uses light to propel your craft
* [[ATTILA Thruster]] - An electrical engine that produces more thrust than the plasma engine, but at lower efficiency.

### Energy Production
* [Reactors](wiki/Reactors) - Uses special fuel to generate energy long-term. Can be Fission, Fusion or Antimatter.
* [Electrical Generators](wiki/Electrical-Generators) - Takes power from a reactor and produces electrical energy.

### FTL Propulsion
* [Alcubierre Drive](wiki/Alcubierre-Drive) - Translates a spacecraft through space without altering its physical momentum

### Resource Detection
* [Dual Technique Magnetometer](wiki/Dual-Technique-Magnetometer) - Survey planetary magnetic fields and look for Antimatter in radiation belts
* [Gamma-Ray Spectrometer](wiki/Gamma-Ray Spectrometer) - Survey planets for Uranium and Thorium deposits
* [[Liquid Chromatograph Mass Spectrometer]] - Determine the composition of oceans.

### Resource Gathering
* [[Antimatter Collectors]] - Gather Antimatter from radiation belts
* [[Atmospheric Scoop]] - Scoop resources from the local atmosphere
* [[ISRU Refinery]] (and Inline Refinery) - Resource gathering from planetary surfaces
* [[Microwave Power Transceivers]] - Transmit or receive microwave beamed power
* [[Science Lab]] - Perform science research, produce antimatter or centrifuge deuterium

### Resource Storage
* [[Ammonia Storage Tank]]
* [[Antimatter Containment Device]] - Store Antimatter
* [[Deuterium Tritium Tank]] - Store Deuterium and Tritium
* [[Deuterium Tritium Cryostat]] - Store Liquid Deuterium/Tritium at cryogenic temperatures
* [[Lithium Tank]] - Store Lithium
* [[Helium-3 Tank]] - Store Helium-3
* [[Helium Cryostat]] - holds [[Liquid Helium]] for cooling scientific instruments
* [[Small Antimatter Bottle]] - Store small amounts of Antimatter
* [[UF4 Tank]], [[ThF4 Tank]], or [[Uranium Nitride Tank]] - Store fission fuels
* [[Water Storage Tank]]

### Science
* [[IR Telescope]] - explore the [distant reaches of the universe](https://en.wikipedia.org/wiki/Hubble_deep_field) with this Infra-red Telescope
* [[Computer Core]] - Computerized control part that can become artificially intelligent and perform its own science research.
* [[Science Lab]] - Perform science research, produce antimatter or centrifuge deuterium
* [[Double-C Seismic Accelerometer]] - Preform impactor type experiments.  Replaces stock accelerometer function.

### Thermal Management
* [[Radiators]] - Dissipate waste heat into space
* [[Intake Pre-cooler]] - A modification to the stock part.  Now it cools intake air to reduce engine overheating at high speeds.

## Resources 

### Propellants
* [[Lithium]] - Used in the production of [tritium](Tritium), and also as an alternative propellant for Electric Engines.
* [[Argon]] - Alternate noble gas propellant for ion drives. It offers superior specific impulse but lower thrust to the heavier Xenon.

### Fuels
* [[Antimatter]] - Each unit represents 1mg of Anti-Hydrogen.  When combined with matter it violently annihilates, producing lots of energy to power your reactors if done in a controlled fashion or exploding with cataclysmic results if handled improperly.
* [[Deuterium]] - Used in fusion engines and fusion reactors, produced via centrifuge at the [[Science Lab]].
* [[Tritium]] - Used in fusion engines and fusion reactors, produced in nuclear reactors via tritium breeding, which consumes [[Lithium]].
* [[Helium-3]] - Used in fusion reactors, produced via the natural decay of [[Tritium]].
* [[UF4]] - Uranium Tetraflouride, fuel for powering nuclear reactors
* [[ThF4]] - Thorium Tetraflouride, alternative fuel for powering nuclear reactors
* [[Uranium Nitride]] - Used in particle bed fission reactors.
* [[Aluminum]] - fuel component of the [[Aluminum Hybrid Rocket]]

### Other Resources

* [[Liquid Helium]] - this is ordinary He4, used for cryogenic cooling of scientific instruments
* [[Actinides]] - Heavy actinide wastes produced by fission reactors.  This stuff is the nasty nuclear waste; it cannot be removed from reactors, so the only way to get rid of it is to reprocess it into fresh nuclear fuel ([UF4](Uranium Tetraflouride) or [[ThF4]]) and [[Depleted Fuels]].
* [[Depleted Fuels]] - Waste containing some highly radioactive but short lived fission products and non-fissionable heavy elements
* [[Exotic Matter]] - Produced and required by the [[Alcubierre Drive]] and consumed on every jump.
* [[Thermal Power]] - All reactors produce heat, which you can then use in several ways
* [[MegaJoules]] - Electrical generators consume Thermal Power to produce electricity. This resource represents large amounts of power produced by large power plants, all of which also produce ElectricCharge. (This unit is odd because electricity is already in the game, but it's actually a technical way of hooking into the game engine to improve the way some components consume energy, allowing very thirsty items like the [[Alcubierre Drive]] to consume as much energy as you want to feed it without starving other components.)
* [[Waste Heat]] - Nothing is 100% efficient; much of the heat produced by a reactor is simply wasted. In space, this heat must be dissipated or it will lead it to overheating, causing ship malfunction and death.  Once the [[Waste Heat]] bar reaches 95%, reactors, solar panels and microwave receivers will shut down to prevent further heat buildup.  At 100%, components may explode.
* [[Ammonia]] - a colorless gas which can be used to enhance [UF4](Uranium Tetraflouride) for use in particle bed fission reactors.
* [[Water]] - Used in refinery processes to create various other products.

## Technology

![Tech Tree](http://i.imgur.com/55xVHqY.png)

Current upgradeable parts and the Technologies which unlock upgrades (More soon!)

* **Experimental Electrics**
  * Electric Generator: Brayton Turbine → KTEC Thermoelectric/Direct Conversion (better efficiency)
  * Heat Radiator: Mo Li Heat Pipe → Graphene Radiator (better efficiency)
* **Fusion Power**
  * Nuclear Reactor: Solid Core Reactor → Gas Core Reactor (3x power output)
  * Thermal Turbojet: Atmospheric Thermal Jet → Hybrid Thermal Rocket (Basic version can only work in atmosphere, Upgraded version can toggle over to internal fuel)
* **Antimatter Power**
  * D-T Inertial Fusion Reactor → High-Q Intertial Fusion Reactor
* **Ultra-High Energy Physics**
  * Antimatter Reactor: Solid/Liquid Core Reactor → Liquid/Plasma Core Reactor (3x power output)
  * Plasma Thruster: Magnetoplasdynamic → Quantum Vacuum Plasma Thruster (uses no fuel)

Note that technology upgrades only apply to newly launched parts; parts on existing ship will need to be upgraded individually.

Some parts are only ever upgraded individually:

* Alcubierre Drive: Standard Field Geometry → Advanced Field Geometry (Faster charging times and higher maximum speeds)
* Computer Core: Standard Mainframe → Artificial General Intelligence (AGI) Core (Guaranteed to open the pod bay doors while within warranty period!)

## Guides

This is a fairly large and complicated mod, with a lot of interlocking subsystems. As such, it may be helpful to take a guided tour or two. These could be considered spoilers; you should perhaps attempt these yourself as the exploration of these systems is highly satisfying.

(editor's note: we haven't written any guides yet, so I've just thought up some titles off the top of my head; feel free to pitch in and elaborate on them.)

* [[Long-duration nuclear airplanes]]
* [[Fusion SSTO spaceplanes]]
* [[Waste heat management]]
* [[Basic microwave-powered plasma spacecraft]]
* [[Ultra-light beamed-thermal launch craft]]
* [[Antimatter infrastructure]]
* [[Basic warp navigation]]
* [[Advanced warp navigation]]
* [[IR Telescope Science Platform]]

## Have a Question?
Check out the [FAQ](wiki/Frequently Asked Questions).  If that doesn't help, either I or another player will be happy to help on the [forum thread](http://forum.kerbalspaceprogram.com/threads/43839-0-23-KSP-Interstellar-%28Tweakables-New-ISRU-Preecoolers%29-Version-0-9-%28Beta%29).  Don't be overwhelmed by the hundreds of pages of forum posts for this mod.  Use the "search thread" tool near the upper right corner to find your particular issue.