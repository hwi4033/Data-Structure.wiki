HashTable은 key-value 쌍을 저장하는 자료구조이다.  
Hash 함수를 사용하여 key를 형 변환하여 이를 인덱스로 사용하여 값을 저장한다.  
각 노드가 key와 value를 가지며 다음 노드를 가리키는 next를 지닌다.  
key-value 쌍을 저장할 Bucket이 있으며 Bucket은 저장한 데이터의 개수인 count와  
첫 번째 노드를 가리키는 head가 있다.  


![HashTable](https://github.com/user-attachments/assets/5beba6a3-2918-404f-9c57-354118984e24)



```
public class HashTable<KEY, VALUE>
{
    public class Node
    {
        public KEY key;
        public VALUE value;

        public Node next;
    }

    public class Bucket
    {
        public int count;

        public Node head;
    }

    private Bucket[] bucket;
    private readonly int arraySize;

    public HashTable()
    {
        arraySize = 6;

        bucket = new Bucket[arraySize];

        for (int i = 0; i < arraySize; i++)
        {
            bucket[i] = new Bucket();
        }
    }
}
```

# HashFunction
key 값을 형 변환해 인덱스로 사용하기 위한 함수이다.  


![HashTable-HashFunc](https://github.com/user-attachments/assets/59a39c45-0043-449b-919a-d1f71660990c)



```
private int HashFunction(KEY key)
{
    return int.Parse(key.ToString()) % arraySize;
}
```

# CreateNode
key와 value 값을 저장할 새로운 노드를 만드는 함수이다.  

```
private Node CreateNode(KEY key, VALUE value)
{
    Node newNode = new Node();

    newNode.key = key;
    newNode.value = value;

    newNode.next = null;

    return newNode;
}
```

# Insert
HashFunction 함수를 통해 형 변환된 값을 받을 임시 변수를 만든다.  
CreateNode 함수를 사용해 새로운 노드를 생성한다.  

노드가 하나라도 없으면 bucket[index]의 head 포인터에 새로운 노드를 저장한다.  

노드가 하나라도 있다면 새로운 노드의 next에 bucket[index]의 head를 가리키게 한다.  
bucket[index]의 head가 새로운 노드를 가리키게 한다.  

```
public void Insert(KEY key, VALUE value)
{
    int hashIndex = HashFunction(key);

    Node newNode = CreateNode(key, value);

    if (bucket[hashIndex].count <= 0)
    {
        bucket[hashIndex].head = newNode;
    }
    else
    {
        newNode.next = bucket[hashIndex].head;

        bucket[hashIndex].head = newNode;
    }

    bucket[hashIndex].count++;
}
```

# Remove
HashFunction 함수를 통해 형 변환된 값을 받을 임시 변수를 만든다.  
노드를 탐색할 순회용 포인터를 선언한다.  
이전 노드를 가리키는 포인터를 선언한다.  

노드가 없다면 예외 처리한다.  

반복문을 통해 찾고자하는 key값을 찾는다.  

찾고자하는 key가 head라면 head가 null을 가리키게 한다.  

head가 아니라면 이전 노드 포인터의 next가 순회용 포인터의 next를 가리키게 한다.  

찾고자하는 key값이 없다면 예외 처리한다.  

```
public void Remove(KEY key)
{
    int hashIndex = HashFunction(key);

    Node currentNode = bucket[hashIndex].head;

    Node previousNode = null;

    if (currentNode == null)
    {
        Console.WriteLine("Hash Table is Empty");
        return;
    }

    while (currentNode != null)
    {
        if (currentNode.key.ToString() == key.ToString())
        {
            if (currentNode == bucket[hashIndex].head)
            {
                bucket[hashIndex].head = currentNode.next;
            }
            else
            {
                previousNode.next = currentNode.next;
            }

            bucket[hashIndex].count--;

            return;
        }
        else
        {
            previousNode = currentNode;
            currentNode = currentNode.next;
        }
    }

    Console.WriteLine("Not Key Found");
}
```

# Show
순회용 포인터를 생성해 반복문을 통해 각 노드를 순회하며 key-value 쌍을 출력한다.  

```
public void Show()
{
    for (int i = 0; i < arraySize; i++)
    {
        Node currentNode = bucket[i].head;

        while (currentNode != null)
        {
            Console.WriteLine("[" + i + "] " + "KEY : " + currentNode.key + " VALUE : " + currentNode.value);

            currentNode = currentNode.next;
        }
    }
}
```