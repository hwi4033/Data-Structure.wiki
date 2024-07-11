이중 연결 리스트는 첫 번째 노드의 주소를 참조하는 head와 마지막 노드의 주소를 참조하는 tail이 있다.  
여기서 각 노드는 자신 다음 노드를 가리키는 next와 자신 이전의 노드를 가리키는 previous를 가진다.  


// 그림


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
 