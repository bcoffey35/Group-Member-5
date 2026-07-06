using System;
using System.Collections.Generic;
using System.Linq;

namespace YourProjectNamespace
{
    public class SortingService
    {
        public static void PrintSortedDictionary<TKey, TValue>(Dictionary<TKey, TValue> dictionary)
        {
            var sortedKeys = dictionary.Keys.OrderBy(key => key);

            Console.WriteLine("----- Sorted Dictionary -----");

            foreach (var key in sortedKeys)
            {
                Console.WriteLine($"{key}: {dictionary[key]}");
            }
        }
    }
}
