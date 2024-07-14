Graph란 요소들이 서로 복잡하게 연결되어 있는 관계를 표현하는 자료구조이다.  
정점(vertex)과 그 정점을 연결하는 간선(edge)들의 집합으로 구성되어 있다.  
Graph의 종류로는 아래와 같다.  
1. 무방향 그래프  
: 간선에 방향이 없는 그래프  
2. 방향 그래프  
: 간선에 방향이 있는 그래프  
3. 가중치 그래프  
: 간선에 가중치가 있는 그래프  
  
Graph의 구현 방법 중 인접 행렬(AdjacencyMatrix)은 2차원 배열을 이용하며 두 정점 사이의 간선 정보를 확인하는 것이 빠르고  
새로운 간선을 추가하고 제거하는 것이 빠르다.  
그러나 간선의 개수와 관계없이 정점의 개수가 많을 때 사용하여 메모리 사용이 비효율적이다.  


![AdjacencyMatrix](https://github.com/user-attachments/assets/cb830080-ab56-476b-9f49-a8e61a655062)



```
public class AdjacencyMatrix<T>
{
    private int size;           // 정점의 개수
    private int arraySize;

    private T[] vertex;         // 정점의 집합
    private int[,] matrix;      // 인접 행렬

    public AdjacencyMatrix()
    {
        size = 0;
        arraySize = 10;

        vertex = new T[arraySize];
        matrix = new int[arraySize, arraySize];
    }
}
```

# Insert

```
public void Insert(T data)
{
    if (size >= arraySize)
    {
        Console.WriteLine("Adjacency Matrix is Full");
        return;
    }

    vertex[size++] = data;
}
```

# Connect
Connect 함수 호출 시 간선이 양방향으로 연결되도록 구현한다.  

```
public void Connect(int i, int j)
{
    if (size <= 0)
    {
        Console.WriteLine("Adjacency Matrix is Empty");
        return;
    }

    if (i >= size || j >= size)
    {
        Console.WriteLine("Index Out of Range");
        return;
    }

    matrix[i, j] = 1;
    matrix[j, i] = 1;
}
```

# Show

```
public void Show()
{
    if (size <= 0)
    {
        return;
    }
    else
    {
        Console.Write("    ");

        for (int i = 0; i < size; i++)
        {
            Console.Write(vertex[i] + " ");
        }

        Console.WriteLine();

        for (int i = 0; i < size; i++)
        {
            Console.Write(vertex[i] + " : ");

            for (int j = 0; j < size; j++)
            {
                Console.Write(matrix[i, j] + " ");
            }

            Console.WriteLine();
        }
    }
}
```