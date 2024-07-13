배열의 요소 사이즈와 별개로 배열의 메모리 크기를 잡아주는 capacity가 있다.  

```
public class Vector<T>
{
    private int size;
    private int capacity;

    private T[] array;

    public Vector()
    {
        size = 0;
        capacity = 0;

        array = null;
    }

    public T this[int index]
    {
        get { return array[index]; }
    }

    public int Count()
    {
        return size;
    }
}
```

인덱서를 활용해 인덱스 접근을 가능하게 한다.  

# Resize
배열의 메모리 크기를 재정의 해주는 함수이다.  
배열을 동적 할당해 새로운 메모리 공간을 생성한 후  
기존 배열의 요소를 반복문을 통해 새로운 배열에 대입한다.  

```
public void Resize(int newSize)
{
    capacity = newSize;
    T[] newArray = new T[capacity];

    for (int i = 0; i < size; i++)
    {
        newArray[i] = array[i];
    }

    array = newArray;
}
```

# Reserve
배열의 크기를 설정하는 함수이다.  
기존 배열의 메모기 크기보다 새로 할당할 배열의 크기가 작으면 예외 처리한다.  

```
public void Reserve(int newSize)
{
    if (capacity > newSize)
    {
        return;
    }
    else
    {
        Resize(newSize);
    }
}
```

# Add
배열의 메모기 크기가 0이라면 메모리 공간을 하나 생성한다.  

배열의 메모리 크기보다 배열 요소의 개수가 많거나 같아지면 
기존 메모리 크기의 2배 크기의 메모리 공간을 생성하게 한다.  

조건문이 끝나면 배열에 data를 삽입한다.  

```
public void Add(T data)
{
    if (capacity <= 0)
    {
        Resize(1);
    }
    else if (size >= capacity)
    {
        Resize(capacity * 2);
    }

    array[size++] = data;
}
```

# RemoveAt
매개 변수로 인덱스의 값을 받아 원하는 인덱스의 값을 삭제하는 함수이다.  

배열 요소가 하나도 없을 때 예외 처리한다.  

해당 인덱스의 배열 요소가 있을 경우 반복문을 통해 전달받은 인수의 인덱스부터  
한 칸 씩 data를 덮어씌우는 식으로 data를 삭제한다.  

```
public void RemoveAt(int index)
{
    if (index > size)
    {
        Console.WriteLine("Error");
    }
    else
    {
        for (int i = index; i < size; i++)
        {
            if (i == size - 1)
            {
                array[i] = default;
                size--;
                break;
            }

            array[i] = array[i + 1];
        }
    }
}
```