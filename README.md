# Day-4.1
creating a list

using System.Collections.Generic;

class Program
{
    static void Main()
    {
    List<int> numbers = new List<int>();
        numbers.Add(10);
        numbers.Add(20);
        numbers.Add(30);
        foreach (int num in numbers)
        {
            Console.WriteLine(num);
        }
    }
}
