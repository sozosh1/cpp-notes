# Лекция 6. Classes-2
## Aligment, Padding
### Мотивация
У нас есть объявления классов, есть созданные объекты, а так же у нас есть указатель, который указывает на участок памяти, обычно он кратен какому-то числу. Оно положительно и равно степени двойки при этим минимальное равно 1.

- Для того что бы узнать данное число ака **aligment** можно использовать 
```cpp
    std::cout << alignof(int) << std::endl; // 4

    // Библиотечная обёртка над alignof в виде type trait
    // для унификации шаблонного метапрограммирования
    td::cout << std::aligment_of<int>::value << std::endl; 
```
- Какая мотивация введения aligment:
  у нас во первых есть  различные архитектуры, например ARM там может произойти аппаратное исключение (Aligment Fault), можно прочитать [доку](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Armv8-A%20memory%20model%20guide.pdf?revision=58b1dd0a-3800-4218-b21a-f95a0332034c) по этому поводу
  ,а во-вторых у нас может такое что объект может расположиться на двух кэш-линиях, а это потеря производительности.

### Пример
``` cpp
#include <iostream>

struct T{
    char a; // тут у нас есть padding = 3 между а и b
    int32_t b;
};

int main(){
    std::cout << sizeof(T) << " " << alignof(T) << std::endl; // 8 4
}
```

В данном случае alignof(T) == 4 потому берется самое строгое и большое, а это **int32_t**.

Можно использовать флаг `clang++ -Xclang -fdump-record-layouts`

```cpp
*** Dumping AST Record Layout
         0 | struct Device
         0 |   (Device vtable pointer)
         8 |   int id_
        12 |   _Bool isOn_
           | [sizeof=16, dsize=13, align=8,
           |  nvsize=13, nvalign=8]
```

- `sizeof` - размер структуры
- `dsize` - размер структуры без последнего падинга, исключение POD - структуры
- `align` - aligment структры 

> [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html) - интерфейс библиотеки на уровне бинарного когда


POD (Plain Old Data) vs non-POD: [godbolt](https://godbolt.org/z/qbazMWjzc)

Если вкратце про POD: это структуры, которые явно не объявляли свои конструкторы и виртуальные фунции, но данный терм уже устарел поэтому надо использовать `std::is_trivial` / `std::is_trivially_copyable`/ `std::is_standard_layout` для совместимости с С.
Исключение потому что POD структуры можно копировать через `std::memcpy` и если бы в его padding лежало поле наследника мы бы его стерли.