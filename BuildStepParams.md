```rst

===========#### ======================#### ======================#### =======================### ========#### Step Result     warn[[OnWarnings]]  warn[[OnFailure]]   flunk[[OnWarnings]] flunk[[OnFailure]]  halt[[OnFailure]]   Step Status     Build Status=======####===================#### ======================#### ========================== ============
SUCCESS         *any*           *any*           *any*           *any*           *any*           SUCCESS         Continues
SKIPPED         *any*           *any*           *any*           *any*           *any*           SKIPPED         Continues
EXCEPTION       *any*           *any*           *any*           *any*           *any*           EXCEPTION       Stops
RETRY           *any*           *any*           *any*           *any*           *any*           RETRY           Stops
CANCELLED       *any*           *any*           *any*           *any*           *any*           CANCELLED       Stops
--------------- --------------- --------------- --------------- --------------- --------------- --------------- ------------
WARNINGS        *any*           *any*           True            *any*           *any*           FAILURE         Continues
WARNINGS        False           *any*           False           *any*           *any*           SUCCESS         Continues
WARNINGS        True            *any*           False           *any*           *any*           WARNINGS        Continues
--------------- --------------- --------------- --------------- --------------- --------------- --------------- ------------
FAILURE         *any*           False           *any*           False           True            SUCCESS         Stops
FAILURE         *any*           True            *any*           False           True            WARNINGS        Stops
FAILURE         *any*           *any*           *any*           True            True            FAILURE         Stops
FAILURE         *any*           False           *any*           False           False           SUCCESS         Continues
FAILURE         *any*           True            *any*           False           False           WARNINGS        Continues
FAILURE         *any*           *any*           *any*           True            False           FAILURE         Continues
===========#### ======================#### ======================#### ========================== ============


```
