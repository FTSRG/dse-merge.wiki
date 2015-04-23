Welcome to the dse-merge wiki!

Core Project: org.eclipse.viatra.dse.merge 
_Note: (open model/merge.genmodel and model/scope.genmodel, then the model for both of them)_

##### How to use it:
1. Currently, all classes in metamodels have to contain an identifier ('id') attribute which has to be ELong tpyed. Each instance of any classes has to have unique identifier.
1. Currently, each models consists of only one root object.
1. Create a new IncQuery-project
1. Create an EMF-IncQuery Query Definition file
1. Create a "goal", "id2object" and operation based patterns
   * _Note: Copy from org.eclipse.viatra.dse.merge.train/org.eclipse.viatra.dse.merge.train/patterns.eiq and replace "RailwayElement" with your EClass that contains the identifier attribute_
   * "goal" pattern describes that there isn't anymore operation that can be executed
   * "id2object" pattern is a helper pattern to search for an object or identifier based on each other.
1. Create operations which are inherited form "PatternName"Processor class. The "process" method can use the default operations defined in org.eclipse.viatra.dse.merge/org.eclipse.viatra.dse.merge.operations
1. Execute compare and search


##### Usage
####### EMF-Compare
https://github.com/FTSRG/dse-merge/blob/master/hu.bme.mit.model.compare.test/src/hu/bme/mit/model/compare/test/EMFCompareTest.java

####### EMF Diff/Merge
Currently, this way has several bugs, and the models have to contain UUIDs too.
https://github.com/FTSRG/dse-merge/blob/master/hu.bme.mit.model.diffmerge.test/src/hu/bme/mit/model/diffmerge/test/EMFDiffMergeTest.java

##### Dependencies:
VIATRA-DSE can downloaded from http://git.eclipse.org/c/viatra/org.eclipse.viatra.git/ 
EMF-IncQuery: https://www.eclipse.org/incquery/download.php (can be installed also from Eclipse Marketplace)

VIATRA-DSE also requires:
xtext 2.8 https://eclipse.org/Xtext/

##### Examples:
Based on train benchmark - https://github.com/FTSRG/trainbenchmark


It requires https://github.com/FTSRG/trainbenchmark/tree/master/hu.bme.mit.trainbenchmark.emf.model project. (Generate model code, from .genmodel)

- DSE operations: org.eclipse.viatra.dse.merge.train
- EMF-Compare: hu.bme.mit.model.compare.test
- EMF Diff/Merge: hu.bme.mit.model.diffmerge.test
