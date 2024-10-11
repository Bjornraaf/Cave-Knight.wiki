# Gitflow

## Feature branches
Each new ```feature``` should reside in its branch, which can be pushed to the central repository for backup/collaboration. But, instead of branching off of ```main```, feature branches use ```develop``` as their parent branch. When a feature is complete, it gets merged back into ```develop```. Features should never interact directly with ```main```. 

## Hotfix branches
Maintenance or ```“hotfix”``` branches are used to quickly patch issues. ```Hotfix``` branches are a lot like ```feature``` branches except they're based on ```main``` instead of develop. This is the only branch that should fork directly off of ```main```. As soon as the fix is complete, it should be merged into ```main``` and ```develop```.
<br><br>
Having a dedicated line of development for bug fixes lets your team address issues without interrupting the rest of the workflow or waiting for the next release cycle.

### The overall flow of Gitflow is:

1. A ```develop``` branch is created from ```main```.
2. Feature branches are created from ```develop```.
3. When a ```feature``` is complete it is merged into the ```develop``` branch.
4. If an issue in ```main``` is detected a ```hotfix``` branch is created from ```main```.
5. Once the ```hotfix``` is complete it is merged to both ```develop``` and ```main```.

