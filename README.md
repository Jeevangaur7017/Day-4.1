# Day-4.1
//creating a list

using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // Create a list of integers
        List<int> numbers = new List<int>();

        // Add elements to the list
        numbers.Add(10);
        numbers.Add(20);
        numbers.Add(30);

        // Display elements
        foreach (int num in numbers)
        {
            Console.WriteLine(num);
        }
    }
}
