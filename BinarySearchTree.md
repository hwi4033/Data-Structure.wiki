이진 탐색 트리는 각 노드가 최대 두 개의 자식 노드를 가지는 구조이다.  
최상단의 노드를 root라 하며 root를 기준으로 각 노드는 다음의 조건을 가진다.  
1. 왼쪽 자식 노드의 값은 부모 노드의 값보다 작다.  
2. 오른쪽 자식 노드의 값은 부모 노드의 값보다 크다.  

```
public class BinarySearchTree
{
    public class Node
    {
        public int data;

        public Node left;
        public Node right;
    }

    public Node root;

    public BinarySearchTree()
    {
        root = null;
    }
}
```

# CreateNode

```
private Node CreateNode(int data)
{
    Node newNode = new Node();

    newNode.data = data;

    newNode.left = null;
    newNode.right = null;

    return newNode;
}
```

# Insert
트리의 최상단이 비어있으면 root에 새로운 노드를 생성한다.  

root에 노드가 있다면 순회용 포인터를 생성해 root의 값을 대입한다.  
순회용 포인터의 data 값과 새로 만들 노드의 data 값을 비교해 왼쪽 또는 오른쪽 옮겨간다.  
옮겨 갈 노드가 없다면 (null 이라면) 새로운 노드를 생성한다.  

```
public void Insert(int data)
{
    if (root == null)
    {
        root = CreateNode(data);
        return;
    }

    Node currentNode = root;

    while (currentNode != null)
    {
        if (currentNode.data > data)
        {
            if (currentNode.left == null)
            {
                currentNode.left = CreateNode(data);
                break;
            }
            else
            {
                currentNode = currentNode.left;
            }
        }
        else if (currentNode.data < data)
        {
            if (currentNode.right == null)
            {
                currentNode.right = CreateNode(data);
                break;
            }
            else
            {
                currentNode = currentNode.right;
            }
        }
        else
        {
            return;
        }
    }
}
```

# Remove
root가 null이라면 예외 처리한다.  

순회용 포인터와 순회용 포인터의 부모를 가리키는 부모 포인터를 생성한다.  

반복문을 통해 삭제하고자 하는 data가 존재하지 않을 경우 예외 처리한다.  

순회용 포인터의 자식 노드가 하나도 없을 시와 하나라도 있을 시, 둘 다 있을 시  
세 가지 경우의 상황을 고려해 자식 포인터 또는 삭제할 값을 찾을 찾는 포인터와 추적 포인터를 생성한다.  

```
public void Remove(int data)
{
    Node currentNode = root;
    Node parentNode = null;

    if (root == null)
    {
        Console.WriteLine("Binary Search Tree is Empty");
    }
    else
    {
        while (currentNode.data != data)
        {
            parentNode = currentNode;

            if (currentNode.data > data)
            {
                currentNode = currentNode.left;
            }
            else
            {
                currentNode = currentNode.right;
            }

            if (currentNode == null)
            {
                Console.WriteLine("Data not found is the Binary Search Tree");
                return;
            }
        }
    }

    if (currentNode.left == null && currentNode.right == null)
    {
        if (parentNode != null)
        {
            if (parentNode.left == currentNode)
            {
                parentNode.left = null;
            }
            else
            {
                parentNode.right = null;
            }
        }
        else
        {
            root = null;
        }
    }
    else if (currentNode.left == null || currentNode.right == null)
    {
        Node childNode = null;

        if (currentNode.left != null)
        {
            childNode = currentNode.left;
        }
        else
        {
            childNode = currentNode.right;
        }

        if (parentNode != null)
        {
            if (parentNode.left == currentNode)
            {
                parentNode.left = childNode;
            }
            else
            {
                parentNode.right = childNode;
            }
        }
    }
    else
    {
        if (root.data > data)
        {
            Node findNode = currentNode.left;
            Node traceNode = findNode;

            while (findNode.right != null)
            {
                traceNode = findNode;
                findNode = findNode.right;
            }

            currentNode.data = findNode.data;

            traceNode.right = findNode.left;
        }
        else
        {
            Node findNode = currentNode.right;
            Node traceNode = findNode;

            while (findNode.left != null)
            {
                traceNode = findNode;
                findNode = findNode.left;
            }

            currentNode.data = findNode.data;

            traceNode.left = findNode.right;
        }
    }
}
```

# Find
root가 null이라면 예외 처리한다.  

순회용 포인터를 생성해 root를 가리키게 한다.  
반복문을 통해 자식 노드로 옮겨가며 값을 찾는다.  

```
public bool Find(int data)
{
    if (root == null)
    {
        Console.WriteLine("Binary Search Tree is Empty");
        return false;
    }

    Node currentNode = root;

    while (currentNode != null)
    {
        if (currentNode.data == data)
        {
            return true;
        }
        else if (currentNode.data > data)
        {
            currentNode = currentNode.left;
        }
        else
        {
            currentNode = currentNode.right;
        }
    }

    return false;
}
```

# Inorder
```
public void Inorder(Node root)
{
    if (root != null)
    {
        Inorder(root.left);

        Console.Write(root.data + " ");

        Inorder(root.right);
    }
}
```