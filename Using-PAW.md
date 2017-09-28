# Using PAW
The user interface of PAW is split over several windows:

## The Main Frame
![The Main Frame](https://github.com/Daedo/PAW/blob/master/Webdata/Images/UI1.png)  

The main window consists of the main menus for preference creation, and editing and several panels for direct modification using drag and drop. 
If an allocation algorithm is called via the "Assign" menu, it opens a new window. This is either a static window or a live window. Their main difference is that static windows will not change on edits in the main frame and are more performant with bigger scenarios. Both have the same four possible views:

## The Allocation Main Frame
### The Allocation View
The allocation view just displays the allocation matrix provided by the given allocation rule.  

![The Allocation View](https://github.com/Daedo/PAW/blob/master/Webdata/Images/UI2.png)

### The Agents View
The agent view shows how much of their first, second, third etc. preference each agent received.  

![The Agents View](https://github.com/Daedo/PAW/blob/master/Webdata/Images/UI3.png)

### The Objects View
The object view shows how each of the objects was distributed among the agents.  

![The Objects View](https://github.com/Daedo/PAW/blob/master/Webdata/Images/UI4.png)

### Axiomatic Properties
The axiomatic properties view lists all violations of (weak) envy-freeness and also displays a dominating allocation if the allocation is not optimal.  

![The Axiomatic Properties View](https://github.com/Daedo/PAW/blob/master/Webdata/Images/UI5.png)