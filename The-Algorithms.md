# The Algorithms
PAW supports the following algorithms:

## Random Serial Dictatorship
RSD is the most straightforward method:
The agents are put into an random order and pick their most preferred of the remaining objects.
The tool calculates all possible orderings and weights them equally to get the exact chances of any agent getting any specific object.

## (Extended) Probabilistic Serial
EPS simulates an "eating competition" between the agents. Every agent tries to eat as much of his most preferred object as he can. If an object is fully consumed the agents move on to their next most preferred objects that isn't yet fully eaten. The agents are then rewarded with a chance to win any given object equal to the amount they have eaten.

## The Boston Mechanisms
The Boston Mechanisms solve the problem in turn. In every turn every can agent pick an object. Ties get randomly broken until all objects are assigned.  
**Naive vs. Adaptive**  
In Naive Boston Mechanism every agent picks his nth most preferred object in turn n. If the object was already assigned the agent passes the turn. In the Adaptive Boston Mechanism every agent picks his most preferred object that isn't yet assigned to anyone.  
**Path Equal vs. Tie Equal**  
The Path Equal and Tie Equal variations of the BM differ in the way they are weighting the results:
Path Equal BMs weight every possible outcome equally. That means that the chances of winning are relative to the number of possible outcomes in which an agent has a given object. 

Tie Equal BMs weight ties equally. This means in a tie everyone has an equal chance to win no matter how the remaining objects are distributed. Usually this is the way BMs are implemented.

## Popular Random Assignments
PRA are assignments that satisfy the condition that the PRA would win or at least tie in an election against any other random assignment.
The tool uses an Linear Program to calculate an PRA that also satisfies Equal Treatment of Equals.

### The Popular Convex Set
The set of all PRA is a convex set. This means any PRA is a convex combination of the corner points of the set. The tool has a method to compute all corner points of the Popular Convex Set.