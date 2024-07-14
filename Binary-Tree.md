각 노드는 data와 left, right 포인터를 갖는다.  


![Binary Tree](https://github.com/user-attachments/assets/536a2ca9-d973-4e57-a484-15ef2125c0f1)


```
public class Node
{
    public int data;

    public Node left;
    public Node right;

    public Node(int data)
    {
        this.data = data;
        left = null;
        right = null;
    }
}
```


# CreateNode

```
static Node CreateNode(int data, Node left, Node rigth)
{
    Node newNode = new Node(data);
    newNode.left = left;
    newNode.right = rigth;

    return newNode;
}

static void Main(string[] args)
{
    Node node7 = new Node(7);
    Node node6 = new Node(6);
    Node node5 = new Node(5);
    Node node4 = new Node(4);

    Node node3 = CreateNode(3, node6, node7);
    Node node2 = CreateNode(2, node4, node5);

    Node node1 = CreateNode(1, node2, node3);
}
```

# Preorder
전위 순회이다.  


![Binary Tree-Preorder](https://github.com/user-attachments/assets/1111c8e5-d10e-4a0b-84b2-4f0b05e5b165)



```
static void Preorder(Node root)
{
    if (root != null)
    {
        Console.Write(root.data + " ");

        Preorder(root.left);

        Preorder(root.right);
    }
}
```

# Inorder
중위 순회이다.  


![Binary Tree-Inorder](https://github.com/user-attachments/assets/ef94c921-429d-4b59-8bc2-14a745189ef8)



```
static void Inorder(Node root)
{
    if (root != null)
    {
        Inorder(root.left);

        Console.Write(root.data + " ");

        Inorder(root.right);
    }
}
```

# Postorder
후위 순위이다.  


![Binary Tree-Postorder](https://github.com/user-attachments/assets/e53ba585-fbe4-4b7c-8c7c-6df985eef607)



```
static void Postorder(Node root)
{
    if (root != null)
    {
        Postorder(root.left);

        Postorder(root.right);

        Console.Write(root.data + " ");
    }
}
```