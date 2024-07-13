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