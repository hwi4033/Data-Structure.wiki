front와 rear가 있으며 FIFO 구조이다.  
선형 큐의 비효율적인 메모리 사용을 해결하기 위해 사용한다.  

![Circle Queue](https://github.com/user-attachments/assets/9a5a867b-a34d-49c0-857d-d72523250eac)


```
public class CircleQueue<T>
{
    private int count;
    private int arraySize;
    private T[] array;
    private int front;
    private int rear;
    private T error;

    public CircleQueue()
    {
        count = 0;
        arraySize = 5;
        front = arraySize - 1;
        rear = arraySize - 1;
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
요소가 배열 사이즈만큼 차 있으면 예외 처리한다.  

rear의 위치를 이동시키고 rear의 위치에 데이터를 삽입한다.  


![Circle Queue-Enqueue](https://github.com/user-attachments/assets/5b12cf86-ca37-4874-911b-fd12453449aa)



```
public void Enqueue(T data)
{
    if (front == (rear + 1) % arraySize)
    {
        Console.WriteLine("Circle Queue is Full");
    }
    else
    {
        rear = (rear + 1) % arraySize;
        array[rear] = data;
        count++;
    }
}
```

# Dequeue
요소가 하나도 없으면 예외 처리한다.  

요소가 하나라도 있으면 front의 위치를 이동시키고 count 값을 1 감소시켜 데이터를 삭제한 후  
front가 가리키는 요소의 data 값을 반환한다.  


![Circle Queue-Dequeue](https://github.com/user-attachments/assets/84e21847-be07-4f00-a854-3dd8a1e4afea)



```
public T Dequeue()
{
    if (front == rear)
    {
        Console.WriteLine("Circle Queue is Empty");
        return error;
    }
    else
    {
        front = (front + 1) % arraySize;
        count--;
        return array[front];
    }
}
```

# Peek
요소가 하나라도 없으면 예외 처리한다.  

요소가 하나라도 있으면 front의 값을 이용해 가장 먼저 들어온 데이터를 반환한다.  


```
public T Peek()
{
    if (front == rear)
    {
        Console.WriteLine("Circle Queue is Empty");
        return error;
    }
    else
    {
        return array[(front + 1) % arraySize];
    }
}
```