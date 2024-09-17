$GPFL$ is a DSL that allows to express policies that accept or drop packets at the entry of a network depending on generic conditions related to the packet content or external information.  
It is part of a set of five DSLs addressing different abstraction of the problem of filtering packets. Each of these DSLs have their own repo but this wiki is the reference for all of them.

## Context
Identifying the best abstractions to integrate to a Domain-Specific Language (DSL) for a task and context dependent activity is typically a continuous process. 
In practice, it is often the result of usage of a more generic DSL and the identification over time of recurring patterns to be abstracted and integrated in a more specific DSL. 
While collaboration between domain experts and language engineers is essential to initiate the development of a DSL and its associated tools, in many contexts it is impractical to keep the language engineers continuously involved to find the best abstraction. 
Therefore, it becomes crucial for domain experts to be able to independently and incrementally refine their DSL and its tooling. 
However, current Software Language Engineering (SLE) tools and methods demand extensive expertise in language engineering, which domain experts often lack. 

The overall goal is to create a novel approach enabling domain experts to specialise their own DSLs and associated tooling. The five filtering DSLs are part of [The case study](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study) that is used as a motivating example.

What we envision for this project of specialisation is detailed in [The vision of the specialisation](https://github.com/diverse-project/5Lang_GPFL/wiki/Specialisation-of-DSL).
