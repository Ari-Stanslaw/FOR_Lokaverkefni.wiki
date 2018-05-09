C# dæmi um einfalt og lítið Hash Table:

(vanalega eru Hash Table mun stærri en mun bara hafa lítið sem dæmi)
```
using System;
using System.Collections;

class Program
{
    static void Main()
    {
        Hashtable hashtable = new Hashtable();
        hashtable[1] = "One";
        hashtable[2] = "Two";
        hashtable[13] = "Thirteen";

        foreach (DictionaryEntry entry in hashtable)
        {
            Console.WriteLine("{0}, {1}", entry.Key, entry.Value);
        }
    }
}

Output

13, Thirteen
2, Two
1, One
```