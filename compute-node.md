Computation Nodes
====================

This page contains all the implimentation's details of the computation nodes.

Interface:

Interface | Port  | Type
--------- | ----- | ---------
LeftInput | Input | (Decoupled)
RightInput| Input | (Decoupled)
Result    | Output| (Decoupled)

The computation happens in __`Two Cycles`__.

The output valid signal gets true when both of the inputs (left and right) get valid.
In the first cycle each input gets latched. Next cycle ready singl for each input gets false and valid output signla gets true.
Cycle after that again both inputs get ready to accept new data. And output result is not valid.


![ComputeNode](./figure/computeNode.png)
