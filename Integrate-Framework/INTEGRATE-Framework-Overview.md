## INTEGRATE Framework - Overview

INTEGRATE is a collection of tools that provide functionalities needed for various advanced eMoflon::IBeX features like concurrent synchronization, and higher-order repair. It comprises the following tools:

* Precedence Graph
* Match Classifier
* Multiplicity Counter
* Conflict Detector
* Conflict Resolver
* Revoker

As well as the following noticable helper tools:

* Match Util
* Match Analyser
* Model Change Protocol

Together with the *sequential synchronization Framework* and *local consistency check framework*, all these tools are utilized by INTEGRATE to form a synchronization tool kit. Fragments are used to compose a custom synchronization flow. INTEGRATE provides a set of predefined Fragments:

* Fragment Provider
