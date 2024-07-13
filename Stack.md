```
public class Stack<T>
{
    private int top;
    private T error;
    private T[] array;
    private readonly int arraySize;
    private int count;

    public Stack()
    {
        top = -1;
        arraySize = 10;
        array = new T[arraySize];
        count = 0;
    }

    public int Count()
    {
        return count;
    }
}
```

# Push
배열의 사이즈만큼 요소가 쌓여 있으면 예외 처리한다.  

여유 공간이 있으면 데이터를 넣는다.  

```
public void Push(T data)
{
    if (top >= arraySize - 1)
    {
        Console.WriteLine("Stack Overflow");
    }
    else
    {
        count++;
        array[++top] = data;
    }
}
```

# Pop
요소가 하나도 없으면 예외 처리한다.  

요소가 하나라도 있으면 최상단의 데이터만 빼낸다.  

```
public T Pop()
{
    if (top <= -1)
    {
        Console.WriteLine("Stack is Empty");
        return error;
    }
    else
    {
        count--;
        return array[top--];
    }
}
```

# Peek
요소가 하나도 없으면 예외 처리한다.  

요소가 하나라도 있으면 최상단의 데이터 값만 반환하며 요소 개수의 변화는 없다.  

```
public T Peek()
{
    if (top <= -1)
    {
        Console.WriteLine("Stack is Empty");
        return error;
    }
    else
    {
        return array[top];
    }
}
```

# Contains
반복문을 통해 찾고차 하는 데이터를 인덱스로 접근해 비교하여  
있으면 true, 없으면 false를 반환한다.  

```
public bool Constains(T data)
{
    for (int i = 0; i <= top; i++)
    {
        if (array[i].ToString() == data.ToString())
        {
            return true;
        }
    }

    return false;
}
```