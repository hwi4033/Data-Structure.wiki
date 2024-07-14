Heap을 저장하는 자료구조는 배열로 Heap의 배열의 첫 번째 인덱스는 사용하지 않는다.  
Heap에서의 부모 노드와 자식 노드의 관계는  
* 왼쪽 자식의 인덱스 = (부모 인덱스) * 2
* 오른쪽 자식의 인덱스 = (부모의 인덱스) * 2 + 1
* 오른쪽 자식의 인덱스 = (부모의 인덱스) * 2 + 1

```
public class Heap
{
    private int size;
    private int arraySize;
    private int[] array;

    public Heap()
    {
        size = 0;
        arraySize = 8;

        array = new int[arraySize];
    }

    private void Swap(ref int x, ref int y)
    {
        int temp = x;
        x = y;
        y = temp;
    }
}
```

# Insert
Heap이 다 찼다면 예외 처리한다.  

Heap에 여유 공간이 있다면 우선 데이터를 삽입하고 반복문을 통해  
부모 노드와 값을 비교해 부모 노드보다 자식 노드의 값이 크다면 값을 교환한다.  

```
public void Insert(int data)
{
    if (size >= arraySize - 1)
    {
        Console.WriteLine("Heap is Full");
    }
    else
    {
        array[++size] = data;

        int child = size;
        int parent = size / 2;

        while (child > 1)
        {
            if (array[child] > array[parent])
            {
                Swap(ref array[child], ref array[parent]);
            }

            child = parent;
            parent = child / 2;
        }
    }
}
```

# Remove
Heap이 비어 있다면 예외 처리한다.  

아니라면 임시 변수를 생성한 다음 삭제될 부모 노드의 값을 저장한다.  
삭제된 인덱스의 값에 Heap의 마지막 노드 값을 대입하고 마지막 노드는 0으로 초기화한다.  
반복문을 통해 부모 노드와 자식 노드 간의 값을 비교해 정렬한다.  

```
public int Remove()
{
    if (size <= 0)
    {
        Console.WriteLine("Heap is Empty");
        return -99999;
    }

    int temp = array[1];
    array[1] = array[size];
    array[size--] = 0;

    int parent = 1;

    while (parent * 2 <= size)
    {
        int child = parent * 2;

        if (array[child] < array[child + 1])
        {
            child++;
        }

        if (array[child] < array[parent])
        {
            break;
        }

        Swap(ref array[child], ref array[parent]);

        parent = child;
    }

    return temp;
}
```

# Show
```
public void Show()
{
    for (int i = 1; i <= size; i++)
    {
        Console.WriteLine("[" + i + "] : " + array[i]);
    }

    Console.WriteLine("size : " + size);
}
```