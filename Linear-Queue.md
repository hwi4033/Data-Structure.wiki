큐는 First-In First-Out 구조이다.  
rear(뒤쪽)에서 데이터가 삽입되고 front(앞쪽)에서 데이터가 삭제된다.  
데이터의 삽입과 삭제가 각각 다른 방향에서 이루어져 구현이 간단하고, 데이터 관리가 쉽다.  

선형 큐는 데이터를 삭제할 시 생기는 빈 공간을 재활용하지 못하는 단점이 있다.  
이로 인해 메모리 사용이 비효율적이다.  


![Linear Queue](https://github.com/user-attachments/assets/c569e2a3-c205-44fc-b194-9457bdc95fc8)


```
public class LinearQueue<T>
{
    private int count;
    private int front;
    private int rear;
    private int arraySize;
    private T[] array;
    private T error;

    public LinearQueue()
    {
        count = 0;
        front = 0;
        rear = 0;
        arraySize = 5;
        array = new T[arraySize];
    }

    public int Front
    {
        get { return front; }
    }

    public int Rear
    {
        get { return rear; }
    }

    public int Count()
    {
        return count;
    }
}
```

# Enqueue
rear가 배열 사이즈보다 크거나 같으면 예외 처리한다.  

rear가 배열 사이즈보다 작으면 데이터를 넣고 rear의 값을 증가시킨다.  

```
public void Enqueue(T data)
{
    if (rear < arraySize)
    {
        count++;
        array[rear++] = data;
    }
    else
    {
        Console.WriteLine("Linear Queue is Full");
    }
}
```

# Dequeue
요소가 하나도 없으면 예외 처리한다.  

요소가 하나라도 있으면 임시 변수를 생성하여 front의 데이터를 대입한다.  
front의 데이터를 초기화한 후 front의 값을 1 증가시킨다.  
임시 변수에 저장된 (삭제된) 데이터를 반환한다.  

```
public T Dequeue()
{
    if (front == rear)
    {
        Console.WriteLine("Linear Queue is Empty");
        return error;
    }
    else
    {
        T data = array[front];

        array[front++] = default;
        count--;

        return data;
    }
}
```

# Peek
요소가 없으면 예외 처리한다.  

요소가 하나라도 있으면 front가 가리키는 데이터의 값을 반환한다.  

```
public T Peek()
{
    if (front == rear)
    {
        Console.WriteLine("Linear Queue is Empty");
        return error;
    }
    else
    {
        return array[front];
    }
}
```