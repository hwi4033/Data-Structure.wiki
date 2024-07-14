널 문자의 크기를 고려해 Size 함수의 크기를 배열의 크기 - 1을 반환한다.  

```
public class String
{
    private char[] array;

    public String()
    {
        array = null;
    }

    public int Size()
    {
        return array.Length - 1;
    }
}
```

# Add
전달받은 인수만큼의 배열을 동적 할당한 후 배열에 전달받은 인수를 대입한다.  

```
public void Add(char[] content)
{
    array = new char[content.Length + 1];

    for (int i = 0; i < content.Length; i++)
    {
        array[i] = content[i];
    }
}
```

# Concat
기존 배열에 새로운 문자열을 이어붙이는 함수이다.  

새로운 배열을 (기존 배열의 크기 + 전달받은 인수의 크기)만큼의 크기로 동적 할당한 후  
기존 배열 요소를 새로운 배열 요소에 대입한다.  
그리고 전달받은 인수를 기존 배열 요소의 뒤에 대입한다.  

```
public void Concat(char[] content)
{
    char[] newArray = new char[(array.Length - 1) + content.Length + 1];

    for (int i = 0; i < array.Length - 1; i++)
    {
        newArray[i] = array[i];
    }

    for (int i = 0; i < content.Length; i++)
    {
        newArray[(array.Length - 1) + i] = content[i];
    }

    array = newArray;
}
```

# Show

```
public void Show()
{
    for (int i = 0; i < array.Length; i++)
    {
        Console.Write(array[i]);
    }

    Console.WriteLine();
}
```

# Indexof
찾고자하는 문자를 인수로 전달받아 반복문을 통해 해당 문자가 있으면 문자 값을 반환하고  
없으면 에러 값을 반환한다.  

```
public int IndexOf(char alphabet)
{
    for (int i = 0; i < array.Length; i++)
    {
        if (array[i] == alphabet)
        {
            return i;
        }
    }

    return -99999;
}
```

# Equals
배열이 비어있으면 false를 반환한다.  

배열의 길이 (널 문자 미포함)와 전달받은 인수의 길이가 다르면 false를 반환한다.  

배열의 요소와 전달받은 인수의 요소를 비교해 하나라도 다르면 false를 반환,  
모두 같다면 true를 반환한다.  


```
public bool Equals(char[] content)
{
    if (array == null)
    {
        return false;
    }
    else if (array.Length - 1 != content.Length)
    {
        return false;
    }
    else
    {
        for (int i = 0; i < array.Length - 1; i++)
        {
            if (array[i] != content[i])
            {
                return false;
            }
        }

        return true;
    }
}
```