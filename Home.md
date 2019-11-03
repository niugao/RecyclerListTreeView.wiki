# Gradle Dependency：
'implementation 'com.niuedu:recyclerlisttreeview:xxx'

## Exampe:

### First ,create a tree: 
`private ListTree tree = new ListTree();`

### Then add root nodes(parament _parent_ shuoud be **null**):
`ListTree.TreeNode node0 = tree.addNode(null, "0", R.layout.item_layout_id);`<br/>
`ListTree.TreeNode node1 = tree.addNode(null, "1", R.layout.item_layout_id);`<br/>
`ListTree.TreeNode node2 = tree.addNode(null, "2", R.layout.item_layout_id);`

### Add child nodes to root node1: 
`ListTree.TreeNode node10 = tree.addNode(node1, "1-0", R.layout.contacts_contact_item);`<br/>
`ListTree.TreeNode node11 = tree.addNode(node1, "1-1", R.layout.contacts_contact_item);`<br/>
`ListTree.TreeNode node12 = tree.addNode(node1, "1-2", R.layout.contacts_contact_item);`

### Add child nodes to  node12:
`ListTree.TreeNode node120 = tree.addNode(node1, "1-2-0", R.layout.contacts_contact_item);`<br/>
`ListTree.TreeNode node121 = tree.addNode(node1, "1-2-1", R.layout.contacts_contact_item);`<br/>
`ListTree.TreeNode node122 = tree.addNode(node1, "1-2-2", R.layout.contacts_contact_item);`

### Insert a node to node12 as it`s first child:
`tree.insertNode(node12,0,"1-2-new",0);`

### You can print all tree to check if it is right by calling forEach method:
`tree.forEach(node -> {`<br/>
    `System.out.println(node.getData().toString());`<br/>
`});`

### Get a node12`s sibling:
`ListTree.TreeNode prevSibling = tree.getPrevSibling(node12); //return node11`<br/>
`ListTree.TreeNode nextSibling = tree.getNextSibling(node10); //return node11`<br/>
`ListTree.TreeNode prevSibling = tree.getPrevSibling(node1); //return null`<br/>

### Get a node`s rank:
`int rank = tree.getNodeRank(node122);//return 2`

### Enum all child of node 12:
`ListTree.TreeNode child = tree.getFirstChild(node12);`<br/>
`while (child!=null){`<br/>
    `System.out.println(child.getData().toString());`<br/>
    `child = tree.getNextSibling(child);`<br/>
`}`



