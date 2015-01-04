# Welcome to the EvoSim wiki!

## What is EvoSim?
**EvoSim**, short for Evolution Simulator, is a program that is able to simulate the genotype of the offsprings generated from two parent creatures. EvoSim currently supports monohybrid crossing.

## What are the current features?
EvoSim currently offers the user the ability to provide the genotype of two parents. Based on this info, it predicts a basic monohybrid cross for the provided number of generations.

## What features will it offer?
* EvoSim project will offer a phenotypic representation of the genotype(s) predicted.
* It is also going to extend to the functionality of developing a dihybrid cross.
* A visual application (based on JavaFX) and an android application for easy and anytime crossing.

## Known bugs and issues
### High priority:
* While reaching the third generation, the program rather mysteriously creates thousands of new creatures. Most probably due to some fault in the `generate `method.

### Medium/Low priority:
* Need to remove debugging messages and obsolete methods.