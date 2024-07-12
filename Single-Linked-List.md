연결 리스트는 연결 형식에 따라 아래와 같이 세분화할 수 있다.  
1. 단일 연결 리스트  
2. 이중 연결 리스트
3. 원형 연결 리스트  

연결 리스트는 노드로 이루어져 있으며 각 노드엔 데이터와 다음 노드를 가리키는 형태를 가지며  
제일 첫 번째 노드를 헤드(head)라고 한다.    
단일 연결 리스트는 한 방향으로만 연결되어 있다.  
리스트의 경우 배열과 달리 연속적인 메모리 공간을 가지고 있지 않고  
각 노드들을 참조하는 형태이기 때문에 새로운 노드를 추가, 삭제하는 과정이 상대적으로 빠르다.  


![Single Linked List](https://github.com/hwi4033/Data-Structure/assets/163123100/3fca74c9-6b6f-457d-be63-d9f7336a7e52)



```
public class SingleLinkedList<T>
{
    private class Node
    {
        public T data;
        public Node next;
    }

    private Node head;
    private int size;

    public SingleLinkedList()
    {
        size = 0;
        head = null;
    }

    public int Size
    {
        get { return size; }
    }
}

// 노드는 data와 next 값을 가지며, 단일 연결 리스트는 head와 노드의 갯수인 size를 가진다.
```

# PushFront
head가 null일 때 head의 다음에 새로운 노드를 생성하고 head.next를 새로운 노드를 가리키게 한다.  


![Single Linked List-FrontPush](https://github.com/hwi4033/Data-Structure/assets/163123100/8c45c264-c2fe-4dfc-932a-33ede3c10af4)  
  
head가 null이 아닐 때 head의 다음에 새로운 노드를 추가하고 새로운 노드의 next를 head.next를 가리키게 하고   
head.next를 새로운 노드를 가리키게 한다.  

![Single Linked List-FrontPush02](https://github.com/hwi4033/Data-Structure/assets/163123100/773d18f9-2fbe-48b3-8869-e9f863acf7ad)  


```
public void PushFront(T data)
{
    if (head == null)
    {
        head = new Node();
        head.data = data;
        head.next = null;
    }
    else
    {
        Node newNode = new Node();
        newNode.data = data;
        newNode.next = head;
        head = newNode;
    }

    size++;
}
```


# PushBack
head가 null일 때 head의 다음에 새로운 노드를 생성하고 head.next를 새로운 노드를 가리키게 한다.  

head가 null이 아닐 떄 순회용 포인터를 생성하여 head부터 각 노드를 탐색하도록 한 후,  
next가 null을 가리키면 다음에 새로운 노드를 생성하고 순회용 포인터의 next를 새로운 노드를 가리키게 한다.  


![Single Linked List-PushBack](https://github.com/user-attachments/assets/3aaac6f6-795e-4e0d-9dac-fcbb9bcd1526)



```
public void PushBack(T data)
{
    if (head == null)
    {
        head = new Node();
        head.data = data;
        head.next = null;
    }
    else
    {
        Node currentNode = head;

        if (currentNode.next == null)
        {
            Node newNode = new Node();

            newNode.data = data;
            currentNode.next = newNode;
        }
        else
        {
            while (currentNode.next != null)
            {
                currentNode = currentNode.next;
            }

            Node newNode = new Node();
            newNode.data = data;
            currentNode.next = newNode;
        }
    }

    size++;
}
```


# RemoveFront
head가 null일 때 예외 처리한다.  

head가 null이 아닐 때 head에 head.next를 가리키게 하여 기존 head.next의 노드의 참조를 끊는다.


![Single Linked List-RemoveFront](https://github.com/user-attachments/assets/d9a73938-d6a6-4721-8756-d2cd5d6dbc9b)



```
public void RemoveFront()
{
    if (head == null)
    {
        Console.WriteLine("Linked List is Empty");
    }
    else
    {
        head = head.next;

        size--;
    }
}
```

# RemoveBack
head가 null일 때 예외 처리한다.  


head.next.next(노드가 하나 존재)가 null일 때 head가 null을 가리키게 한다.  


순회용 포인터와 순회 이전 포인터를 생성해 각 노드를 순회해 순회용 포인터의 next가 null이면  
순회 이전 포인터의 next가 순회용 포인터의 next를 가리키게 한다.  


![Single Linked List-RemoveBack](https://github.com/user-attachments/assets/41978031-25a7-44d7-ad74-e86840e0f2fe)



```
public void RemoveBack()
{
    if (head == null)
    {
        Console.WriteLine("Linked List is Empty");
    }
    else
    {
        if (size == 1)
        {
            head = null;
        }
        else
        {
            Node currentNode = head;
            Node previousNode = currentNode;

            while (currentNode.next != null)
            {
                previousNode = currentNode;
                currentNode = currentNode.next;
            }

            previousNode.next = currentNode.next;
        }

        size--;
    }
}
```

# Show
순회용 포인터를 만들어 head부터 데이터 값을 출력하고 순회용 포인터의 next 값에 현재 노드의 next 값을 넣는다.  
노드의 next 값이 null이 나오면 종료한다.  


```
public void Show()
{
    Node currentNode = head;
    while (currentNode != null)
    {
        Console.WriteLine(currentNode.data);

        currentNode = currentNode.next;
    }
}

// currentNode에 head를 대입한 후 반복문을 통해 data 값을 출력한 후 currentNode에 currentNode.next를 대입한다.  
```


# 