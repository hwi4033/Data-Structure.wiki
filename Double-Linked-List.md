이중 연결 리스트는 첫 번째 노드의 주소를 참조하는 head와 마지막 노드의 주소를 참조하는 tail이 있다.  
여기서 각 노드는 자신 다음 노드를 가리키는 next와 자신 이전의 노드를 가리키는 previous를 가진다.  


![Double Linked List](https://github.com/user-attachments/assets/287e4089-c098-4f99-ac25-79b2c4a0feab)



```
public class DoubleLinkedList<T>
{
    public class Node
    {
        public T data;
        public Node previous;
        public Node next;
    }

    private int size;
    private Node head;
    private Node tail;

    public DoubleLinkedList()
    {
        size = 0;
        head = null;
        tail = null;
    }

    public int Size
    {
        get { return size; }
    }

    public Node First()
    {
        return head;
    }

    public Node Last()
    {
        return tail;
    }
}
```


# PushFront
head가 null일 때 새로운 노드를 생성한 후 head와 tail이 새로운 노드를 가리키게 한다.  


![Double Linked List01](https://github.com/user-attachments/assets/cce5366a-753e-43d7-85aa-35b5b31e2a84)


head가 null이 아닐 때 새로운 노드를 생성한 후 새로운 노드의 next가 head를 가리키게 한다.    
head의 previous가 새로운 노드를 가리키게 한 후 head를 새로운 노드를 가리키게 한다.  


![Double Linked List-PushFront](https://github.com/user-attachments/assets/ee097369-3b96-4612-bd24-1f53c15145c5)


```
public void PushFront(T data)
{
    if (head == null)
    {
        head = new Node();
        tail = head;

        head.data = data;
        head.next = null;
        head.previous = null;
    }
    else
    {
        Node newNode = new Node();
        newNode.next = head;

        head.previous = newNode;
        head = newNode;

        newNode.data = data;
        newNode.previous = null;
    }

    size++;
}
```

# PushBack
tail이 null일 때 새로운 노드를 생성한 후 head와 tail이 새로운 노드를 가리키게 한다.  


tail이 null이 아닐 때 새로운 노드를 생성한 후 새로운 노드의 prev가 tail을 가리키게 한다.  
tail.next가 새로운 노드를 가리키게 한 후 tail이 새로운 노드를 가리키게 한다.  


![Double Linked List-PushBack](https://github.com/user-attachments/assets/c36c62b3-8ae0-4401-ba58-97faa758ca15)


```
public void PushBack(T data)
{
    Node newNode = new Node();

    if (tail == null)
    {
        head = newNode;
        tail = newNode;

        newNode.data = data;
        newNode.next = null;
        newNode.previous = head;
    }
    else
    {
        tail.next = newNode;
        newNode.previous = tail;

        tail = newNode;

        newNode.data = data;
        newNode.next = null;
    }

    size++;
}
```