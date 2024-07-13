리스트의 마지막 노드가 첫 번째 노드를 가리키는 형태로 각 노드는 data와 next를 가진다.  
head는 마지막 노드를 가리킨다.  

```
public class CircleLinkedList<T>
{
    public class Node
    {
        public T data;
        public Node next;
    }

    private int size;
    private Node head;

    public CircleLinkedList()
    {
        size = 0;
        head = null;
    }

    public int Size
    {
        get { return size; }
    }
}
```


# PushFront
head가 null일 때 새로운 노드를 생성한 후 head가 새로운 노드를 가리키게 하며  
새로운 노드의 next가 head를 가리키게 한다.  

head가 null이 아닐 떄 새로운 노드를 생성한 후 새로운 노드의 next가 head의 next를 가리키게 한 후  
head의 next를 새로운 노드를 가리키게 한다.  


![Circle Linked List-PushFront](https://github.com/user-attachments/assets/14c43157-b415-4237-b1fc-2522529d3172)


```
public void PushFront(T data)
{
    Node newNode = new Node();
    newNode.data = data;

    if (head == null)
    {
        head = newNode;
        newNode.next = head;
    }
    else
    {
        newNode.next = head.next;
        head.next = newNode;
    }

    size++;
}
```


# PushBack
head가 null일 때 새로운 노드를 생성한 후 head가 새로운 노드를 가리키고 새로운 노드의 next가 head를 가리키게 한다.  

head가 null이 아닐 때 새로운 노드를 생성한 후  
새로운 노드의 next가 head의 next를 가리키게 한 후 head의 next가 새로운 노드를 가리키게 한다.  
그리고 head가 새로운 노드를 가리키게 한다.  


![Circle Linked List-PushBack](https://github.com/user-attachments/assets/a33931c5-dad3-401a-bf57-5036c0474eab)



```
public void PushBack(T data)
{
    Node newNode = new Node();
    newNode.data = data;

    if (head == null)
    {
        head = newNode;
        newNode.next = head;
    }
    else
    {
        newNode.next = head.next;
        head.next = newNode;
        head = newNode;
    }

    size++;
}
```

# RemoveFront
head가 null이면 예외 처리한다.  

노드가 하나 있으면 head가 null을 가리키게 한다.  

노드가 두 개 이상 있으면 head의 next가 head의 next.next를 가리키게 한다.  


![Circle Linked List-RemoveFront](https://github.com/user-attachments/assets/f3982ebf-f055-4b99-90a3-bc83bd862930)



```
public void RemoveFront()
{
    if (head == null)
    {
        Console.WriteLine("No Data Exists");
    }
    else
    {
        if (head == head.next)
        {
            head = null;
        }
        else
        {
            head.next = head.next.next;
        }

        size--;
    }
}
```

# RemoveBack
head가 null일 때 예외 처리한다.  

노드가 하나 있으면 head가 null을 가리키게 한다.  

노드가 두 개 이상 있으면 순회용 포인터를 생성해 size - 1만큼 반복해 head 이전 노드를 가리키게 한다.  
순회용 포인터의 next가 head의 next를 가리키게 한 후 head가 순회용 포인터를 가리키게 한다.    


![Circle Linked List-RemoveBack](https://github.com/user-attachments/assets/b9dc8b09-ba57-425d-9880-6b9b1168e43a)



```
public void RemoveBack()
{
    if (head == null)
    {
        Console.WriteLine("No Data Exists");
    }
    else
    {
        if (head == head.next)
        {
            head = null;
        }
        else
        {
            Node currentNode = head;

            for (int i = 0; i < size - 1; i++)
            {
                currentNode = currentNode.next;
            }

            currentNode.next = head.next;
            head = currentNode;
        }

        size--;
    }
}
```


# Show
순회용 포인터를 생성해 head.next를 가리키게 한 후 반복문을 통해  
각 노드의 data 값을 출력한다.  

```
public void Show()
{
    if (head != null)
    {
        Node currentNode = head.next;

        for (int i = 0; i < size; i++)
        {
            Console.WriteLine(currentNode.data);

            currentNode = currentNode.next;
        }
    }
}
```