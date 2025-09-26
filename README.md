# mdk0102-pr6



using System;

class Program
{
    static void Main()
    {
        // Создаем массив Z из 16 элементов (по условию i от 1 до 16)
        double[] Z = new double[16];
        double[] D = new double[16];
        
        // Вычисляем элементы массива Z
        for (int i = 1; i <= 16; i++)
        {
            if (i % 2 != 0) // если i - нечетное
            {
                Z[i-1] = Math.Pow(i, 2) + 1;
            }
            else // если i - четное
            {
                Z[i-1] = 2 * i - 1;
            }
        }
        
        // Формируем массив D
        for (int i = 0; i < 16; i++)
        {
            if (Z[i] < 2.5)
            {
                D[i] = 2.5 * Z[i];
            }
            else
            {
                D[i] = Z[i] / 2.5;
            }
        }
        
        // Выводим результаты
        Console.WriteLine("Массив Z:");
        for (int i = 0; i < 16; i++)
        {
            Console.WriteLine($"Z[{i+1}] = {Z[i]:F2}");
        }
        
        Console.WriteLine("\nМассив D:");
        for (int i = 0; i < 16; i++)
        {
            Console.WriteLine($"D[{i+1}] = {D[i]:F2}");
        }
        
        // Вывод в виде таблицы для наглядности
        Console.WriteLine("\nТаблица результатов:");
        Console.WriteLine("i\tZ[i]\tD[i]");
        Console.WriteLine("-----------------------");
        for (int i = 0; i < 16; i++)
        {
            Console.WriteLine($"{i+1}\t{Z[i]:F2}\t{D[i]:F2}");
        }
    }
}
