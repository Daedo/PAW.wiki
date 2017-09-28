# The Preference Allocation Wizard

## About
PAW is a tool to create preference profiles and run the most common one-sided matching algorithms.
At this point in time it supports:  
 * Random Serial Dictatorship
 * (Extended) Probabilistic Serial
 * Naive Boston Mechanism
 * Adaptive Boston Mechanism
 * Popular Random Assignments

The tool was part of the Bachelor's Thesis ["A Tool for Random Assignments"](https://github.com/Daedo/PAW/blob/master/Webdata/Thesis.pdf).

## Installing
In order to use PAW you need to add some libraries (the software was tested with the given versions of those libraries):  
 * [EJML](http://ejml.org/wiki/index.php?title=Main_Page) (Version 0.3)
 * [SCPSolver](http://scpsolver.org/)
 * An LP Solver Pack ([GLPK](https://www.gnu.org/software/glpk/) or [lp_solve](http://lpsolve.sourceforge.net/5.5/))
 * [jFreechart](http://www.jfree.org/jfreechart/) (Version 1.0.9)

Please note the respective licenses of this project and the required libraries, when using, modifying, or redistributing the tool.