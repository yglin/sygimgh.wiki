# DAG - Directed Acyclic Graph
Flow controller, holding and manipulating nodes, manuals, screws.

# Node
Data provider, just holding data and its source.

# Attribute
Defines a data item. How to process or display it.

# Manual
Defines a **Node**. A **Node**'s relationship, what attributes of a **Node**, and how to **Screw** it.
## Properties
|    NAME    |  TYPE  |             DESCRIPTION             | DEFAULT |
|:----------:|:------:|:-----------------------------------:|:-------:|
|     id     | string |        An UUID of this manual       |   UUID  |
|    title   | string |     Display title of this manual    |    ""   |
| attributes | object | Collection of **Attributes**        |    {}   |
|   screws   | object |      Collection of **Screw** rules  |    {}   |

