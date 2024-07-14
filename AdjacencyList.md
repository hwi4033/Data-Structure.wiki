그래프의 각 정점에 인접한 정접들을 연결 리스트로 표현하는 방법이다.  
그래프의 모든 간선의 수를 O(V + E)로 표현할 수 있다.  
단점은 두 정점을 연결하는 간선을 조회하거나 정점의 차수를 알기 위해서  
정점의 인접 리스트를 모두 탐색해야 하므로, 정점의 차수만큼의 시간이 필요하다.  


![AdjacencyList](https://github.com/user-attachments/assets/b5f5cb4f-64da-4048-85b9-c9c5c4433790)


```
public class AdjacencyList<T>
{
    private class Node
    {
        public T data;
        public Node next;

        public Node(T data, Node link = null)
        {
            this.data = data;
            next = link;
        }
    }

    private int size;       // 정점의 개수
    private int arraySize;

    private T[] vertex;     // 정점의 집합
    private Node[] list;    // 인접 리스트

    public AdjacencyList()
    {
        size = 0;
        arraySize = 10;

        vertex = new T[arraySize];
        list = new Node[arraySize];
    }
}
```

# Insert
```
public void Insert(T data)
{
    if (size >= arraySize)
    {
        Console.WriteLine("Adjacency List Overflow");
        return;
    }

    vertex[size++] = data;
}
```

# Connect
Connect 함수 호출 시 간선이 양방향으로 연결되도록 구현한다.

```
public void Connect(int u, int v)
{
    if (size <= 0)
    {
        Console.WriteLine("Adjacency List is Empty");
        return;
    }

    if (u >= size || v >= size)
    {
        Console.WriteLine("Index Out of Range");
        return;
    }

    list[u] = new Node(vertex[v], list[u]);
    list[v] = new Node(vertex[u], list[v]);
}
```

# Show
```
public void Show()
{
    for (int i = 0; i < size; i++)
    {
        Console.Write("[" + i + "]" + " : " + vertex[i]);

        Node currentNode = list[i];

        while (currentNode != null)
        {
            Console.Write(" -> " + currentNode.data);

            currentNode = currentNode.next;
        }

        Console.WriteLine();
    }
}
```