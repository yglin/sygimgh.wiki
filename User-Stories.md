# Chapter 1

Try to make a 10 sec animation about Will Ferrel gets a ball hit in his crotch.

1. Create an **Animation Manual**, include these attributes: progress, contributor, start date, end date, target date.
  * A **Manual** component(view + editor).
  * A **Manual Service**(model), holding manuals.
  * An **Attribute Component**(view + editor).
  * An **Attribute Service**, attribute CRUD.
1. Open the home page, see an initial **Root** node, change its title to "Will Ferrel Balls 10s", edit its description, apply the **Animation Manual** to it.
  * A **DAG** component(view + controller)
  * A **DAG Sevice**(model) holding all nodes
  * A single **Node** component(view + editor).
  * A **Manual** component(view + editor).
  * A **Manual Service**(model), holding manuals.
1. add a child node to **Root**, titled "Will Ferrel Animation"
  * **DAG Service** - createNode()
  * **DAG Service** - addChild(parent, child)
  * **Node** component(view + editor).
1. add a child node to **Root**, titled "Ball Animation"
  * As above
1. add a child node to **Root**, titled "Background"
  * As above
1. add a child node to **Root**, titled "Will Ferrel Crotch Simulation"
  * As above
1. As "Will Ferrel Crotch Simulation" depends on "Will Ferrel and Ball Anmation", connect node "Will Ferrel Crotch Simulation" to both of them.
  * **DAG Service** - addChild(parent, child)
1. Realize that "Will Ferrel Animation" need additional composition, add a node titled "Will Ferrel Comp" to the Root, and connect from "Will Ferrel Comp" to "Will Ferrel Animation"
  * **DAG Service** - createNode()
  * **DAG Service** - addChild(parent, child)
1. Create a housekeeping rule to find redundant dependency, attach it to **Animation Manual** and turn it on, run housekeeping against **Root**, the result should suggests removing 2 redundant dependencies of **Root** to "Will Ferrel Animation" and **Root** to "Ball Animation".
  * **Housekeeping Component**(view + editor)
  * **Housekeeping Service**(model, CRUD), holding housekeeping rules.
  * **Manual Service** - addHousekeeping(manual, housekeeping).
  * **DAG service** - runHousekeeping(node).

