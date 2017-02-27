ANC4

Input format

The expected input format for the system is a text file which describes a set of links and nodes as a space-seperated format where each line represents a device (Node or Link), with the following format for each line:
- Node: "node <name>"
- Link: "link <name> <first_node> <second_node> <cost>"

Note that only nodes with no links (i.e. no vertices) explicitly need to described, since describing a link implicitly defines a node.
