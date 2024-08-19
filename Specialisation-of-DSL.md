Our vision is to create a process that allow an end-user to leverage on the preexistence of a DSL addressing a large domain, like $GPFL$, to create a DSL that addresses a more specific activity with an abstraction close to the application domain, like $L^{EHO}$, relying only on their domain knowledge and basic SLE knowledge. This process should be iterative, allowing stepwise construction of the DSLs discussed in [the case study](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study#relationship-between-the-packet-filtering-dsls).

## Definition

Following figure gives an overview of the architecture we envision.
<p align="center">
    <img src="./img/archi_example.svg"> 
</p>
Schema (a) generalise an architecture of the creation of DSL with iteration.
Schema (b) gives an example of this architecture applied to the case study.  

Since this process consist in creating a DSL by iteration to address a more specialised problem, we call it the  **specialisation of DSL**:

> *(specialisation of DSL)* This process involves creating a new DSL $L^{S}$ from an existing DSL $L^{G}$ , where: (1) $L^{S}$ addresses a subset of the activities addressed by $L^{G}$ ; (2) the definition of $L^{S}$ relies heavily and mostly on $L^{G}$ .  
We call “specialised DSL” a DSL created by specialisation.

By (1), we mean that for every program in $L^{S}$, there exists a semantically equivalent program in $L^{G}$ (the denotational semantic range of $L^{S}$ is a subset of the denotational semantic range of $L^{G}$). 
However, the syntax of $L^{S}$ is not necessarily a subset of the syntax of $L^{G}$, and a program in $L^{S}$ is not necessarily a program in $L^{G}$. 
Concepts expressed by the syntax of $L^{S}$ are usually more abstract than those expressed by the syntax of $L^{G}$. 
A DSL created through specialisation allows addressing a subset of the activities that can be tackled by the original language, using a different syntax that includes new concepts designed to be more convenient to use for this specific subset of activities.
By (2), we mean that $L^{S}$ is composed of: concepts reused from $L^{G}$; and new concepts whose semantics have been defined by expressing semantic equivalences with patterns made of $L^{G}$'s concepts.

When discussing the specialisation of DSLs, it should not be confused with the reuse design pattern called \emph{specialisation} by Spinellis \cite{spinellisNotableDesignPatterns2001}. 
Spinellis' definition relies on a selection of constructs of the original DSL without the introduction of new ones. 
It implies that the resulting DSL is a syntactic subset of the original DSL, i.e. any program in the resulting DSL is also a program of the original DSL. 
Our definition of specialisation does not create a subset relationship between the specialised and original languages at the syntactic level, but rather at the (denotational) semantic level.

Stating that $L^{S}$ is a subset of $L^{G}$ at the denotational semantic level means that $L^{S}$ can only express entities or create effects in the end-user's domain that can be expressed or created by $L^{G}$. 
However, it does not mean that $L^{S}$ contains only a subset of $L^{G}$'s concepts. 
New concepts can be introduced by $L^{S}$. 
Indeed, $L^{EHO}$ contains the concept of IPv6 packet with its associated headers, which are not part of $GPFL$. 
However, those new concepts in $L^{S}$ do have an equivalent in $L^{G}$, though less direct and more complex to use. 
For example, any instance of a $L^{EHO}$'s IPv6 packet concept (a kind of record) can be represented by an instance of $GPFL$'s packet concept (a simple sequence of bits).
New elements in $L^{S}$ support these concepts, with syntax and semantics defined using $L^{G}$ concepts to facilitate end-user definition.

These notions with regard to the DSLs of the case study are shown in following figure.
<p align="center">
    <img src="./img/vision.svg"> 
</p>

Not to be forgotten, the specialisation process has to maintain tool support, as it is nowadays a feature expected by users. Thus tools have to adapt to the language specialisation. However, since developing such tooling is complex, and end-users do not have time and resources to learn how to do it, the tooling have to somewhat automatically adapt to the specialisation.

The vision outlines the requirements that must be met for our specialisation approach to work effectively.
No matter the method used to define a specialisation, it has to be accessible to a domain expert with no knowledge of SLE.
The specialisation of tooling should be automatic and require only minimal additional information that is accessible to domain experts.
Lastly, a specialised DSL has to allow iteration of the specialisation process on the newly created specialised DSLs.

## Challenges

Our vision raises five challenges that are illustrated in the first figure of the architecture and explained through this section.

### Challenge 1 (C1): End-user artifact.
The initial consideration pertains to the end-user task.
According to the vision, a specialised language can contain a subset of concepts from the original language, plus new specialised concepts. 
We can add that the concepts coming from the original language are reused as they are, using well-known techniques ([Melange](http://melange.inria.fr/), [Neverlang](https://neverlang.di.unimi.it/), [Monticore](https://monticore.github.io/monticore/)). 
The question is: ***keeping a low-code approach, how will the end-user describe a specialisation that involves the specialisation of concepts and the reuse of others?***
To enable domain experts with minimal SLE knowledge to specialise DSLs, the definition of specialisation must rely on an ad hoc metalanguage of our creation. 
This metalanguage allows defining the semantics of a specialised DSL by leveraging the concrete syntax of the DSL being specialised. 
This is achieved by associating the syntax of the specialised DSL with a pattern consisting of statements from the original DSL.
In our [case study](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study), when creating $L^{EHO}$, end-users should be able to define the semantics of the concept used in [this script](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study#gpfl-expe-testing) by expressing an equivalence with the pattern in [this script](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study#leho-expe-testing). 
This metalanguage must follow a low-code approach to remain as user-friendly as possible for domain experts. Domain experts should only need to understand the syntax and concepts of the DSL they want to specialise, as well as the basic use of our metalanguage.

### Challenge 2 (C2): Promotion of concepts. 
According to the vision, a specialised language can contain a subset of concepts from the original language but also new concepts. These new concepts are a more specific form of the original one, so we can talk about specialised concepts.
These specialised concepts being defined from original one and a language being conforming to a metalanguage, original concepts have to be part of the metalanguage of the specialised language. 
Therefore, the first challenge arises: ***how can a general-purpose metalanguage be augmented with DSL constructs?*** 
In other words, how to promote DSL concepts into an existing metalanguage according to this definition?
> *(Promotion of concepts from a DSL)*
    Integration of concepts from a DSL into a metalanguage.

The process of promoting concepts of a DSL involves several stages. 
Firstly, the DSL to be specialised is sliced on concepts not used in the semantic definition provided by the end-users. 
This slice is then merged to the metalanguage of the specialised language to form a specialised metalanguage, effectively promoting concepts of the original DSL.
As illustrated in Figure TODO, the language L1 is sliced on concept b and c. This slice is then merged to create the new metalanguage ML2. In the specialised language L2, created from L1, the new concepts e and f can be defined thanks to the promoted concepts b and c, referred to as b' and c'.

### Challenge 3 (C3): Composition of a specialised metalanguage.
A generic metalanguage like ML1 contains numerous concepts. 
When promoting concepts from L1 to ML2 as explained in Challenge~\ref{ch:promotion}, ML2 gains domain-specific concepts, making it a specialised metalanguage.
However, not all concepts from a generic metalanguage like ML1 are useful in a specialised metalanguage like ML2. 
We want to avoid creating a bloated metalanguage that includes many unnecessary concepts. 
Therefore, we need to determine ***which concepts are needed in a specialised metalanguage?***
In other words, which concepts are reused between ML1 and ML2, and what kind of concept can be considered useful? We envision two possibilities:
- All concepts used to define L1: These are the concepts from ML1 necessary for defining the original DSL. For example, in [the case study](https://github.com/diverse-project/5Lang_GPFL/wiki/Case-Study), defining $GPFL$ did not require multithreading, so the concepts related to multithreading are not used in \leho.
- Only structural concepts for semantic definition: These are the essential concepts needed to structure the semantics of the specialised language. Other concepts would not be useful, since all concepts of the specialised language are defined based on the promoted ones from the generic metalanguage or directly reused from the original language.

By identifying and slicing out only the useful concepts, we aim to create a lean and efficient specialised metalanguage.

### Challenge 4 (C4): Specialisation of tooling.
During the specialisation process, it is essential that the tooling be automatically specialised for the task at hand in a meaningful way that correlates with the abstraction lift. 
This raises a new challenge: ***how can we transform a general tooling to a tooling that is more specialised?*** 
Applied to Figure TODO, how do we transform a tooling supporting the set of concepts of L1 (b, c, d) into a tooling supporting the set of concepts of L2 (e, f, d) based on minimal information in complement to the one already provided by domain experts for addressing previous challenges?
A possible approach to address this challenge is to rely on work proposed by Jeanjean et al. [IDE as code](https://dl.acm.org/doi/fullHtml/10.1145/3452383.3452406).

### Challenge 5 (C5): Ability to iterate.
In order to accomplish a promotion and merge a DSL with a metalanguage, we assume that the DSL has to possess a specific structure that is compatible with the metalanguage.
Therefore, to allow multiple iteration as envisioned there are two research questions: firstly, ***what interface a DSL have to possess in order to be merged with a metalanguage to create a promotion***; and secondly, ***how this interface can be maintained during a specialisation***. 
Since it is unlikely that the concepts to merge are perfectly compatible, we assume that a promoted concept will slightly change during the process. 
That is why the language-level concepts b and c becomes the metalanguage-level concepts b' and c' after promotion.
