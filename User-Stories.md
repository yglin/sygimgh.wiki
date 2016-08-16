# Chapter 1

Try to make a 10 sec animation about Will Ferrel gets a ball hit in his crotch.

1. Create an **Animation Manual**, include these attributes: progress, contributor, start date, end date, target date.
  * **Manual**
    * title
    * collection of **Attribute**
  * **Attribute**
    * title
    * type
1. Open the home page, see an initial **Root** node, change its title to "Will Ferrel Balls 10s", edit its description, attach the **Animation Manual** to it.
  * **Node**
    * title, description
    * manual
    * array of references to child nodes
    * array of references to parent nodes
    * attachManual()
  * **DAG**
    * collection of **Node**
    * createNode()
1. add a child node to **Root**, titled "Will Ferrel Animation"
  * **DAG**
    * createNode(), addChild(parent, child)
1. add a child node to **Root**, titled "Ball Animation"
  * As above
1. add a child node to **Root**, titled "Background"
  * As above
1. add a child node to **Root**, titled "Will Ferrel Crotch Simulation"
  * As above
1. As "Will Ferrel Crotch Simulation" depends on "Will Ferrel and Ball Anmation", connect node "Will Ferrel Crotch Simulation" to both of them.
  * **DAG Service**
    * addChild(parent, child)
1. Realize that "Will Ferrel Animation" need additional composition, add a node titled "Will Ferrel Comp" to the Root, and connect from "Will Ferrel Comp" to "Will Ferrel Animation"
  * **DAG Service**
    * createNode()
    * addChild(parent, child)
1. Create a housekeeping rule to find redundant dependency, attach it to **Animation Manual** and turn it on, run housekeeping against **Root**, the result should suggests removing 2 redundant dependencies of **Root** to "Will Ferrel Animation" and **Root** to "Ball Animation".
  * **Housekeeping Rule**
    * type(against single node or against whole graph)
    * check(Node)
  * **Manual**
    * createHKPRule(), toggleHKPRule()

