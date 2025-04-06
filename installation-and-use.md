# Установка и использование

## Установка через NuGet

Чтобы установить библиотеку, выполните следующую команду в консоли управления пакетами NuGet:

```bash

Install-Package CICD
````
## Пример использования

```bash
using CICD;

public class Program
{
    public static void Main(string[] args)
    {
        var result = Class1.Factorial(5);
        Console.WriteLine(result); // Output: 120
    }
}