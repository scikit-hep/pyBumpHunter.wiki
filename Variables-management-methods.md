In order to manage the numerous inner variables of the pyBumpHunter classes, a few methods are proposed.  
These methods allow for example to export/import the parameters and results of the last scan method using a python dict format.

[More about BumpHunter inner variables](https://github.com/scikit-hep/pyBumpHunter/wiki/Inner-variables)

## `save_state`

This method save all the parameters and results currently stored in a BumpHunter1D or BumpHunter2D instance into a python dict.  
Each inner variable has a dedicated key entry in this python dict.

Returns: 
* `state` :  
    The python dict containing all the parameter and results stored in a BumpHunter1D or BumpHunter2D instance.  
    The keys are identical to their corresponding inner variable names.

## `import_state`

Method that import all the parameters and results of a previous BumpHunter1D or BumpHunter2D instance in a new one.  
This method can use the `state` dict returned by the `save_state` method to perform this operation.

Arguments:
* `state` :  
    Python dict that follow the same specification than the one returned by the save_state` method.
    All the inner variables of this BumpHunter1D or BumpHunter2D instance are overwritten by their corresponding dict entries.
    **Note:** If a entry is missing, its corresponding inner variable will be set to its default value.

## `reset`

Method used to reset all the results stored in a BumpHunter1D or BUmpHunter2D instance.  
**Use with caution !**  
It is advised to save the results with the `save_state` method before you erase them (unless you don't mind loosing them).