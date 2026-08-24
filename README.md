#include <iostream>
#include <windows.h>
#include <string>

int main()
{
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);
  
    double num1 = 0;
    double num2 = 0;
    char symbol = ' ';
    double equals = 0;
    std::cout << "Введите число: ";
    std::cin >> num1;
    std::cout << "Введите символ: ";
    std::cin >> symbol;
    std::cout << "Введите число: ";
    std::cin >> num2;

     
     if (symbol == '+') {
       equals = num1 + num2;
       std::cout << equals << std::endl;
    }
    else if (symbol == '-') {
        equals = num1 - num2;
        std::cout << equals << std::endl;
    }
    else if (symbol == '*') {
        equals = num1 * num2;
        std::cout << equals << std::endl;
    }
    else if (symbol == '/') {
         if (num2 == 0) {
             std::cout << "Ошибка: на ноль делить нельзя!" << std::endl;
         }
         else {
             equals = num1 / num2;
             std::cout << equals << std::endl;
         }
     }
   
    else {
        std::cout << "Неизвестная операция!";
    }
    

    int x = 0;
    int y = 0;
    std::cout << "Введите x";
    std::cin >> x;
    std::cout << "Введите y";
    std::cin >> y;

    if (x > 0 && y > 0) {
        std::cout << "Х положительное  Y положительное";
    }
    else if (x < 0 && y > 0) {
        std::cout << "X отрицательное Y положительное";
    } 
    else if (x < 0 && y < 0) {
        std::cout << "X отрицательное Y отрицательное";
    }
    else if (x > 0 && y < 0) {
        std::cout << "X положительное Y отрицательное";
    } 
    else {
        std::cout << "Точка лежит на оси" << std::endl;
    }

    return 0;
}
