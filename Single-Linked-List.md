연결 리스트는 연결 형식에 따라 아래와 같이 세분화할 수 있다.  
1. 단일 연결 리스트  
2. 이중 연결 리스트
3. 원형 연결 리스트  

연결 리스트는 노드로 이루어져 있으며 각 노드엔 데이터와 다음 노드를 가리키는 형태를 가지며  
제일 첫 번째 노드를 헤드(head)라고 한다.    
단일 연결 리스트는 한 방향으로만 연결되어 있다.  
리스트의 경우 배열과 달리 연속적인 메모리 공간을 가지고 있지 않고  
각 노드들을 참조하는 형태이기 때문에 새로운 노드를 추가, 삭제하는 과정이 상대적으로 빠르다.  

![Single Linked List](https://github.com/hwi4033/Data-Structure/assets/163123100/a3a390b5-8131-489f-b38f-1bce48500760)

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


