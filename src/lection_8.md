# Лекция 8. Virtual Inheritance. RTTI. Templates.

[Слайды про наследование, 40–63](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-07/main.html) · [Слайды про шаблоны](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-08/main.html) · [Семинар 7](./seminar_7.md) · [Семинар 8](./seminar_8.md) · 17.11.2026

[Ромб](#как-оставить-один-a) · [Адрес базы](#где-теперь-лежит-a) · [Конструкторы](#кто-строит-общую-базу) · [RTTI](#rtti-и-dynamic_cast) · [typeid](#вызовется-ли-функция-внутри-typeid) · [Шаблоны](#зачем-нужны-шаблоны) · [Инстанцирование](#почему-ошибка-в-bar-не-помешала-сборке) · [Специализация](#специализация) · [Перегрузка](#какая-перегрузка-победит) · [Type erasure](#как-положить-a-и-b-в-один-вектор)

## Как оставить один A?

На **11:44** вспоминаем, где остановились в [лекции 7](./lection_7.md#повторяющийся-предок). Два класса унаследовали `A`. Если собрать их вместе, получим два независимых набора полей `A`. Допустим, `A` хранит номер устройства, `B` умеет читать с него, `C` умеет писать. Устройство одно. Почему у него два номера?

```text
обычное наследование          виртуальное наследование

    A      A                           A
    │      │                          / \
    B      C                         B   C
     \    /                           \ /
       D                               D
```

Слева и справа рисуем именно подобъекты одного `D`. Чтобы получить правую картинку, нужно изменить объявления `B` и `C`.

```cpp
#include <cassert>
#include <type_traits>

struct A { int id = 0; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};

int main() {
    D obj;
    B* b = &obj;
    C* c = &obj;
    A* from_b = b;
    A* from_c = c;
    A* direct = &obj;
    assert(from_b == from_c && from_c == direct);

    b->id = 42;
    assert(c->id == 42 && obj.id == 42);

    static_assert(!std::is_polymorphic_v<D>);
}
```

Переход `D* → A*` снова однозначный. У `B` и `C` одна общая **виртуальная база** `A`. Если теперь создать второй объект `D other;`, у него будет свой `A`. Поле `id` по-прежнему принадлежит конкретному объекту.

Последняя строчка кажется странной. Мы два раза написали `virtual`, а тип оказался неполиморфным. В обоих случаях слово стоит в списке баз. Для [полиморфного класса](https://eel.is/c++draft/class.virtual) нужна хотя бы одна виртуальная функция, своя или унаследованная.

### Что будет, если убрать один virtual?

Вопрос на **14:38**. Попробуем оставить виртуальным только левый путь.

```cpp
#include <cassert>

struct A { int id = 0; };
struct B : virtual A {};
struct C : A {};
struct D : B, C {};

int main() {
    D obj;
    A* left = static_cast<B*>(&obj);
    A* right = static_cast<C*>(&obj);
    assert(left != right);
    left->id = 7;
    right->id = 8;
    assert(obj.B::id == 7 && obj.C::id == 8);
    // A* both = &obj;
}
```

Такое объявление `D` разрешено. В нём живут один виртуальный `A` и один обычный `A` внутри `C`. По [правилу множественного наследования](https://eel.is/c++draft/class.mi) все виртуальные пути к одной базе разделяют один подобъект. Каждый невиртуальный путь в нашем примере добавляет собственный. Ошибка появляется, когда просим выбрать `A` без уточнения пути.

## Где теперь лежит A?

На **17:08** сравнивают отдельный `B` и `B` внутри `D`. На **24:23** предлагают пойти ещё на шаг дальше и унаследоваться от `D`. Зачем? У функции `up` будет один и тот же параметр `B*` во всех трёх случаях. Посмотрим, какое число ей придётся прибавить, чтобы добраться до `A`.

```cpp
// diamond.cpp
struct A { int a = 0; };
struct B : virtual A { int b = 1; };
struct C : virtual A { int c = 2; };
struct D : B, C { int d = 3; };
struct E : D { int e[4]{}; };

A* up(B* p) { return p; }

B b;
D d;
E e;
```

Попросим Clang показать раскладку и вывести ассемблер. Для сравнения с [предыдущим опытом](./lection_7.md#какой-this-получит-b) берём ту же платформу x86-64 Linux. Числа ниже относятся к этой сборке.

```sh
clang++ -std=c++20 -target x86_64-unknown-linux-gnu -O2 -S -masm=intel \
    -Xclang -fdump-record-layouts -Xclang -fdump-vtable-layouts diamond.cpp
```

```text
B
 +0  vptr B
 +8  b
+12  A::a          ◀── up(&b)

D
 +0  vptr B
 +8  b
+16  vptr C
+24  c
+28  d
+32  A::a          ◀── up(&d)

E
 +0  vptr B
 +8  b
+16  vptr C
+24  c
+28  d
+32  e[0] ... e[3]
+48  A::a          ◀── up(&e)
```

Начало `B` в этих трёх раскладках совпадает с началом полного объекта. Смещение до `A` получилось **12, 32 или 48 байт**. И даже внутри одного `D` для двух путей нужны разные поправки. От начала `B` до `A` надо пройти 32 байта, а от начала `C` всего 16.

### Откуда up возьмёт нужное число?

В этой реализации у `B` и `C` есть `vptr`, хотя виртуальных методов мы пока не объявляли. В [таблице по Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#vtable) хранятся в том числе смещения до виртуальных баз. Вот фрагмент дампа для `D`.

```text
Vtable for 'D' (6 entries).
   0 | vbase_offset (32)
   1 | offset_to_top (0)
   2 | D RTTI
       -- (B, 0) vtable address --
       -- (D, 0) vtable address --
   3 | vbase_offset (16)
   4 | offset_to_top (-16)
   5 | D RTTI
       -- (C, 16) vtable address --
```

Если идём из `C`, у нас рядом два числа с разными знаками. `offset_to_top = −16` возвращает от `C` к началу `D`. `vbase_offset = 16` ведёт от `C` вперёд к общему `A`. Для преобразования к `A*` нужна вторая величина.

Откроем `diamond.s`. Для ненулевого аргумента в `up` компилятор сгенерировал такие инструкции.

```asm
mov  rax, rdi
mov  rcx, qword ptr [rdi]
add  rax, qword ptr [rcx - 24]
ret
```

Откуда взялось ещё и 24? Это расстояние **в таблице** от точки, куда смотрит `vptr`, до записи `vbase_offset`. Три записи по восемь байт. Позиция этой записи известна при компиляции. Её содержимое читаем во время выполнения.

```text
B* p  ──▶  взять vptr  ──▶  прочитать число по адресу vptr − 24
                                  │
                                  ▼
A*    ◀──  сдвинуть адрес p на это число байт
```

Для `nullptr` есть отдельная ветка до первого обращения к памяти. Если компилятор видит конкретный полный объект, например в `A* p = &d;`, он может сразу использовать известное смещение.

### Почему нельзя вернуться через static_cast?

На **20:36** хотим пройти от общей базы обратно к `D`. Для классов из `diamond.cpp` проверим четыре варианта.

```cpp
D obj;
A* a = &obj;                     // OK
B* b_part = &obj;                // OK
D* back = static_cast<D*>(b_part);
// D* x = static_cast<D*>(a);
// D* y = dynamic_cast<D*>(a);
```

Причины двух ошибок разные.

* [`static_cast` вниз через виртуальную базу запрещён](https://eel.is/c++draft/expr.static.cast). Даже если в строке выше мы сами записали в `a` адрес части `obj`. В раскладках `D` и `E` от `A` до начала `D` разные расстояния. А вот `B` — обычная прямая база `D`, и для полученного из `obj` указателя `b_part` обратный переход корректен.
* Для проверяемого `dynamic_cast` вниз исходный тип `A` должен быть полиморфным. Сейчас в `A` только число. Появление таблиц у `B` и `C` этому не помогает.

На **29:02** в `A` добавили `virtual ~A() = default;`. Теперь `dynamic_cast<D*>(a)` работает. Запрет на `static_cast<D*>(a)` остался. После добавления виртуальной функции меняется и раскладка, поэтому числа из предыдущего дампа дальше не используем.

## Кто строит общую базу?

На **32:05** разбирают порядок конструкторов. Если `B` хочет создать `A(1)`, а `C` хочет `A(2)`, кто из них победит? Добавим перед ними ещё одну обычную базу `E`, как на слайде 52. Здесь начинается новый пример.

```cpp
#include <iostream>

struct A {
    A(int n) { std::cout << "A(" << n << ") "; }
    ~A() { std::cout << "~A "; }
};

struct E {
    E() { std::cout << "E "; }
    ~E() { std::cout << "~E "; }
};

struct B : virtual A {
    B() : A(1) { std::cout << "B "; }
    ~B() { std::cout << "~B "; }
};

struct C : virtual A {
    C() : A(2) { std::cout << "C "; }
    ~C() { std::cout << "~C "; }
};

struct D : E, B, C {
    D() : A(3) { std::cout << "D "; }
    ~D() { std::cout << "~D "; }
};

int main() {
    { B b; }
    std::cout << '\n';
    { D d; }
    std::cout << '\n';
}
```

```text
A(1) B ~B ~A
A(3) E B C D ~D ~C ~B ~E ~A
```

За виртуальную базу отвечает конструктор **наиболее производного класса**. Для самостоятельного `b` это `B`. Для `d` это `D`. Во второй строке инициализаторы `A(1)` и `A(2)` в конструкторах промежуточных классов игнорируются. Уберём `A(3)` из `D`, и понадобится `A()`, которого у нас нет.

[Порядок построения](https://eel.is/c++draft/class.base.init) можно восстановить по объявлениям.

1. Виртуальные базы в порядке обхода графа в глубину слева направо. Каждая строится один раз.
2. Прямые невиртуальные базы в порядке перечисления. Для `D` это `E`, `B`, `C`.
3. Поля в порядке объявления, затем тело конструктора.

Разрушение идёт в обратном порядке. Хотя `E` написан раньше `B` и `C`, первым строится общий `A`. И даже если в памяти он расположен в конце, разрушится последним.

## RTTI и dynamic_cast

На **33:05** вводят RTTI (*run-time type information*). В функции нам дали ссылку на базу. Иногда от неё нужно просто вызвать метод. Иногда хочется узнать, объект какого типа на самом деле построен, или найти в нём другую базовую часть.

Добавим в общий `A` виртуальную функцию, как в [примере со слайдов](https://godbolt.org/z/rqq3vv7ob). Через один и тот же `A*` попробуем все три действия.

```cpp
#include <cassert>
#include <type_traits>
#include <typeinfo>

struct A {
    virtual int f() const { return 1; }
    virtual ~A() = default;
};
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {
    int f() const override { return 4; }
};

int main() {
    static_assert(std::is_polymorphic_v<A>);
    static_assert(std::is_polymorphic_v<B>);

    D obj;
    A* a = &obj;
    assert(a->f() == 4);
    assert(typeid(*a) == typeid(D));
    assert(dynamic_cast<D*>(a) == &obj);

    B* left = &obj;
    C* right = dynamic_cast<C*>(left);
    assert(right == static_cast<C*>(&obj));
    assert(dynamic_cast<void*>(right) == static_cast<void*>(&obj));

    B separate;
    a = &separate;
    assert(dynamic_cast<D*>(a) == nullptr);
    try {
        (void)dynamic_cast<D&>(*a);
        assert(false);
    } catch (const std::bad_cast&) {}
}
```

1. `a->f()` вызывает `D::f`. Если задача сводится к вызову подходящего метода, нам вообще не понадобилось спрашивать тип.
2. `typeid(*a)` сообщает, что перед нами `D`.
3. `dynamic_cast<D*>(a)` находит охватывающий объект. `dynamic_cast<C*>(left)` находит соседнюю базу в том же `D`.
4. `dynamic_cast<void*>(right)` возвращает адрес начала наиболее производного объекта. Для сравнения, `static_cast<void*>(right)` сохранил бы адрес самого подобъекта `C`.
5. В отдельном `B` найти `D` нельзя. Для указателя неудача даёт `nullptr`, для ссылки — исключение `std::bad_cast`.

На **37:18** спрашивают о цене такого поиска. Она зависит от иерархии, реализации RTTI и того, что уже известно компилятору. Например, переход к доступной однозначной базе можно выполнить без поиска по динамическому типу. При сборке с `-fno-rtti` в Clang рассчитывать на `typeid` и проверяемые переходы вниз или вбок нельзя.

### Если в объекте всё-таки два A

Вернёмся на минуту к обычному наследованию. В [задаче из Compiler Explorer](https://godbolt.org/z/f17rasYn1) в середину добавили ещё одну независимую базу. Удастся ли из неё достать `A`? А из одного конкретного `A` найти весь объект?

```cpp
#include <cassert>

struct A { virtual ~A() = default; };
struct Left : A {};
struct Middle { virtual ~Middle() = default; };
struct Right : A {};
struct X : Left, Middle, Right {};

int main() {
    X x;
    Middle* m = &x;
    assert(dynamic_cast<A*>(m) == nullptr);

    Left* l = &x;
    A* a = l;
    assert(dynamic_cast<X*>(a) == &x);
    assert(dynamic_cast<Right*>(a) == static_cast<Right*>(&x));
}
```

```text
     A             A
     │             │
   Left  Middle  Right
      \     │     /
            X
```

Из `Middle` видны два кандидата `A`. Выбирать одного произвольно язык не разрешает. В обратной задаче у нас уже есть **конкретный** левый `A`. Он входит в единственный подходящий `X`. При проверке [`dynamic_cast`](https://eel.is/c++draft/expr.dynamic.cast) имеют значение и однозначность результата, и публичность путей наследования. Например, если закрыть наследование `X` от `Right`, переход из `Middle*` в `Right*` через `dynamic_cast` вернёт `nullptr`.

## Вызовется ли функция внутри typeid?

На **44:34** предлагают две функции. Обе что-то делают перед возвратом результата. Одна возвращает объект по значению, другая — ссылку на базу. Сколько раз увеличится счётчик?

```cpp
#include <cassert>
#include <typeinfo>

struct A { virtual ~A() = default; };
struct B : A {};
B obj;
int calls = 0;

B by_value() { ++calls; return B{}; }
A& by_ref()  { ++calls; return obj; }

int main() {
    A* p = &obj;
    assert(typeid(p) == typeid(A*));
    assert(typeid(*p) == typeid(B));

    const std::type_info& first = typeid(by_value());
    assert(first == typeid(B) && calls == 0);

    const std::type_info& second = typeid(by_ref());
    assert(second == typeid(B) && calls == 1);

    p = nullptr;
    try {
        (void)typeid(*p);
        assert(false);
    } catch (const std::bad_typeid&) {}
}
```

Здесь результат двух `typeid` совпал, но счётчик увеличился один раз. [Операнд `typeid`](https://eel.is/c++draft/expr.typeid) вычисляется, если это **glvalue полиморфного класса**. Термин подробно разберём на [лекции 9](./lection_9.md#почему-на-картинке-пять-названий). Пока достаточно посмотреть на несколько выражений.

| Выражение | Вычисляется ли операнд | Что получим |
|---|---|---|
| `typeid(p)` | Нет, у выражения тип указателя | `A*` |
| `typeid(*p)` при `p = &obj` | Да, через базу обращаемся к полиморфному объекту | `B` |
| `typeid(by_value())` | Нет, результат по значению имеет тип `B` | `B` |
| `typeid(by_ref())` | Да, ссылка может вести к разным наследникам | Здесь `B` |
| `typeid(*p)` при `p == nullptr` | Да, объект найти невозможно | `std::bad_typeid` |

Если убрать из `A` все виртуальные функции, `typeid(by_ref())` перестанет вызывать функцию и сообщит статический тип `A`.

Сам результат удобно сохранить как `const std::type_info&`. У [`std::type_info`](https://eel.is/c++draft/type.info) есть `name()`, `hash_code()` и `before()`. Формат имени зависит от реализации, а одинаковый хеш возможен у разных типов. Для проверки равенства сравниваем сами объекты `type_info` через `==`.

## Зачем нужны шаблоны?

На **48:52** открываем вторую презентацию. Надо написать минимум для `long` и `double`. Вчера потребовались две перегрузки, сегодня добавились `int` и свой класс с `operator<`. Тело везде одинаковое.

```cpp
long my_min(long a, long b)       { return a < b ? a : b; }
double my_min(double a, double b) { return a < b ? a : b; }
```

### Попытка с макросом

```cpp
#define MY_MIN(a, b) (a < b) ? a : b

int i = 1;
std::cout << MY_MIN(3 | 1, ++i);
```

На **51:52** смотрим, что увидит компилятор после препроцессора. Для этого можно вызвать `clang++ -E`. Сначала выпишем подстановку, затем расставим скобки по приоритетам операторов.

```cpp
std::cout << (3 | 1 < ++i) ? 3 | 1 : ++i;
(std::cout << (3 | (1 < ++i))) ? (3 | 1) : ++i;
```

Хотели напечатать минимум из 3 и 2. Сравнение `<` связалось раньше побитового `|`. В поток ушло `3 | true`, то есть 3. Сам поток стал условием `?:`. При исправном потоке значение первой ветки просто отбросили.

Хорошо, окружим скобками каждый аргумент и всё выражение. Проверим снова.

```cpp
#include <iostream>

#define MY_MIN(a, b) (((a) < (b)) ? (a) : (b))

int main() {
    int i = 1;
    int result = MY_MIN(3 | 1, ++i);
    std::cout << result << ' ' << i << '\n';
}
```

Снова `3`, а заодно и `i == 3`. Теперь проблема другая.

```cpp
int result = (((3 | 1) < (++i)) ? (3 | 1) : (++i));
```

Сначала увеличили `i` до 2 в условии. Сравнение `3 < 2` ложно, попали в последнюю ветку и **ещё раз** увеличили `i`. Скобки исправили приоритет, но не повторную подстановку. Даже если окружить `#define` блоком `namespace ns { ... }`, имя макроса останется доступно после закрывающей скобки. Препроцессор ничего не знает про пространства имён и перегрузки.

### Одна функция для каждого T

```cpp
#include <cassert>

template<class T>
const T& my_min(const T& a, const T& b) {
    return a < b ? a : b;
}

int main() {
    int i = 1;
    int result = my_min(3 | 1, ++i);
    assert(result == 2 && i == 2);
    assert(my_min(4.5, 1.5) == 1.5);
    // my_min(1, 2.5);
    double x = my_min<double>(1, 2.5);
    assert(x == 1.0);
}
```

Оба аргумента вычисляются перед входом в функцию, каждый один раз. Для первого вызова вывели `T = int`, для второго `T = double`. В закомментированной строке один параметр требует `T = int`, второй `T = double`. Вывод общего `T` не удался. Если явно задать `my_min<double>`, тип параметров уже известен и единицу можно преобразовать в `double`.

Здесь есть ещё один вопрос из [лекции про ссылки](./lection_3.md#пример-2-просто-прокинули-аргумент). Не опасно ли вернуть `const T&`?

```cpp
int x = my_min(1, 2);          // скопировали число вовремя
const int& r = my_min(1, 2);   // к концу строки временные объекты уничтожены
// std::cout << r;             // UB
```

Если оба аргумента живут достаточно долго, ссылка на один из них вполне полезна. Если нужен независимый результат, сохраним значение, как в первом случае.

## Что подставляем в угловые скобки?

На **1:02:27** в [C++ Insights](https://cppinsights.io/s/1f5a7b90) смотрим на `my_min<double>`. Вместо каждого `T` появился `double`. Сам шаблон задаёт семейство функций. Конкретный представитель этого семейства — специализация. Для разных типов могут понадобиться разные реализации, и каждую придётся проверить. Отсюда и рост времени компиляции, и длинные сообщения об ошибках.

На **1:06:28** к типу добавляются ещё два вида параметров.

```cpp
#include <array>
#include <cassert>
#include <cstddef>
#include <type_traits>

template<class T>
struct Box { T value; };

template<typename T, std::size_t N, template<class> class Wrapper = Box>
struct Row {
    std::array<Wrapper<T>, N> cells;
};

template<class T>
using PairOf = Row<T, 2>;

template<class T>
inline constexpr std::size_t bytes = sizeof(T);

int main() {
    PairOf<int> row{};
    row.cells[1].value = 42;
    assert(row.cells[1].value == 42);
    static_assert(std::is_same_v<PairOf<int>, Row<int, 2, Box>>);
    static_assert(!std::is_same_v<Row<int, 2>, Row<int, 3>>);
    static_assert(bytes<int> == sizeof(int));
}
```

| Параметр | Что передали | Где использовали |
|---|---|---|
| `typename T` | Тип `int` | Внутри `Wrapper<T>` |
| `std::size_t N` | Значение `2` | Число элементов массива |
| `template<class> class Wrapper` | Сам шаблон `Box` | Для каждого элемента строим `Box<int>` |

В объявлении параметра-типа `class T` и `typename T` равноправны, туда можно передать и `int`. Попытка с `struct T` на **1:09:47** не сработала. Для последнего параметра важно различать `Box` и `Box<int>`. Первый можно применить к типу, второй уже обозначает конкретный тип.

Для [нетиповых параметров](https://eel.is/c++draft/temp.param) годятся, например, целые числа, перечисления, указатели и lvalue-ссылки с подходящими аргументами. В C++20 допустимы также некоторые классовые типы. Значение `N` участвует в самом типе `Row`. Строки длины 2 и 3 — разные типы, даже при одинаковом `T`.

Шаблонными у нас оказались класс `Row`, псевдоним `PairOf` и даже переменная `bytes`. Ещё один способ не повторять аргументы — задать значения по умолчанию.

```cpp
template<class T = void, int I = 32>
struct S {
    using type = T;
    static constexpr int value = I;
};

static_assert(S<>::value == 32);
static_assert(S<int, 5>::value == 5);
```

## Почему ошибка в bar не помешала сборке?

На **1:12:34** создаём специализацию класса с `T = int`. Внутри одного из его методов пытаемся инициализировать `int` строкой. На какой строчке компилятор пожалуется?

```cpp
#include <cassert>
#include <string>

template<class T>
struct S {
    T value{};

    T bar() const {
        T text = "hello";
        return text;
    }

    template<class U>
    void set(const U& x) { value = x; }
};

int main() {
    S<int> number;
    number.set(42);
    assert(number.value == 42);
    // number.bar();

    S<std::string> word;
    assert(word.bar() == "hello");
}
```

Программа собирается. **Инстанцирование** — получение конкретной специализации по шаблону и его аргументам. При [неявном инстанцировании](https://eel.is/c++draft/temp.inst) `S<int>` компилятору нужна структура объекта, объявления методов и определение того `set`, который мы вызываем. До тела `S<int>::bar` дело пока не дошло.

Раскомментируем вызов. Теперь понадобилось определение `S<int>::bar`, а в нём получилось `int text = "hello";`. Для `S<std::string>::bar` ровно эта строка проходит проверку. Синтаксические ошибки или, например, обращение к необъявленному имени, которое от `T` не зависит, компилятор может обнаружить ещё при разборе шаблона.

### А если проверить класс заранее?

После определения шаблона, снаружи `main`, можно [явно инстанцировать](https://eel.is/c++draft/temp.explicit) нужные варианты. Строчки ниже рассматриваем по отдельности.

```cpp
template struct S<std::string>;
template struct S<int>;                 // ошибка в bar, даже без вызова
template void S<int>::set<int>(const int&);
```

Вторая строчка затронет и уже определённый обычный метод `bar`. У шаблонного `set` есть ещё один параметр, `U`. Никто не будет перебирать все возможные `U` при инстанцировании класса. Для отдельной проверки `set<int>` его указали явно.

Именно поэтому тест «создали вектор нужного типа» ещё ничего не говорит о том, скомпилируется ли его `push_back` для конкретного аргумента.

### Можно спрятать реализацию в cpp?

На **1:21:36** обсуждают, почему шаблоны обычно целиком лежат в заголовке. Если пользователь передаст собственный тип, компилятору для инстанцирования понадобится определение. А что, если список поддерживаемых типов заранее известен?

```cpp
// twice.hpp
#pragma once
template<class T>
T twice(T x);
```

```cpp
// twice.cpp
#include "twice.hpp"

template<class T>
T twice(T x) { return x + x; }

template int twice<int>(int);
template double twice<double>(double);
```

```cpp
// use.cpp
#include "twice.hpp"
#include <cassert>

int main() {
    assert(twice(21) == 42);
    assert(twice(1.25) == 2.5);
    // long y = twice(21L);
}
```

```sh
clang++ -std=c++20 twice.cpp use.cpp -o test-twice
./test-twice
```

Для `int` и `double` определения подготовили в `twice.cpp`. Если добавить вызов с `long`, из заголовка компилятор сможет вывести тип и проверить вызов. Но определения `twice<long>` ни в одном файле нет, получим ошибку компоновки. Для библиотеки с открытым набором типов удобнее дать пользователю определение шаблона в заголовке.

## Специализация

На **1:16:05** меняем задачу. Хотим, чтобы для `double` функция делала что-то особенное. Сравним две почти одинаковые строчки.

```cpp
#include <iostream>

template<class T>
void f(const T&) { std::cout << "common "; }

template void f<int>(const int&);

template<>
void f<double>(const double&) { std::cout << "double "; }

int main() {
    f(42);
    f(3.14);
    f('a');
}
```

```text
common double common
```

`template void f<int>(...);` просит инстанцировать существующую реализацию. `template<> void f<double>(...) { ... }` задаёт [отдельное определение](https://eel.is/c++draft/temp.expl.spec) для конкретного набора аргументов. Объявление такой специализации должно быть видно до первого использования, которое иначе вызвало бы неявное инстанцирование.

Вопрос на **1:05:31**. Можно ли вообще запретить `my_min` для `double`? Для шаблона из начала раздела можно заранее объявить удалённую специализацию. Поместим её сразу после определения шаблона, до вызовов.

```cpp
template<>
const double& my_min<double>(const double&, const double&) = delete;
```

Теперь и `my_min(1.0, 2.0)`, и `my_min<double>(1, 2)` дадут ошибку компиляции. Если просто объявить специализацию без тела, вызов может пройти проверку типов и сломаться лишь при компоновке.

### А если фиксирован только второй тип?

```cpp
template<class T, class U>
struct Kind { static constexpr int id = 0; };

template<class T>
struct Kind<T, int> { static constexpr int id = 1; };

template<>
struct Kind<double, int> { static constexpr int id = 2; };

static_assert(Kind<int, double>::id == 0);
static_assert(Kind<char, int>::id == 1);
static_assert(Kind<double, int>::id == 2);
```

Для `Kind<T, int>` первый тип всё ещё свободен. Это [частичная специализация](https://eel.is/c++draft/temp.spec.partial). Она есть у шаблонов классов и переменных. У функций можно сделать полную специализацию, а для разных форм аргументов обычно используют перегрузки. В [дорешке 8](./seminar_8.md#1-fibonaccinumber) отдельные специализации останавливают рекурсию.

## Какая перегрузка победит?

Сначала вопрос на **1:24:00**. Если подать в функцию `const double&`, какой тип подставится вместо `T`?

```cpp
template<class T>
T maximum(T a, T b) {
    return a < b ? b : a;
}

const double& x = 3.14;
auto y = maximum(x, x);    // T = double
```

При [выводе по параметру-значению](https://eel.is/c++draft/temp.deduct.call) внешний `const` отбрасывается. Тип `T` описывает самостоятельную копию. Для параметра `T&` при передаче того же `x` получили бы `T = const double`. Если передать `const int*` по значению, константность **самого числа** сохранится.

Теперь задача со слайдов 25–26. Вместо вычислений выведем, в какую функцию попали.

```cpp
#include <iostream>

template<class T>
struct Point { T x, y; };

template<class T>
void norm(T) { std::cout << "T "; }

template<class T>
void norm(Point<T>) { std::cout << "Point "; }

void norm(double) { std::cout << "double "; }

int main() {
    norm(-2);
    norm(Point<double>{3, 17});
    norm(3.14);
}
```

```text
T Point double
```

* Для `-2` первая версия с `T = int` подходит точно. Обычная функция требует преобразования `int → double`.
* Для точки оба шаблона подходят точно. `norm(Point<T>)` более специализирован. В нём `T = double`.
* Для `3.14` точно подходят и первая версия, и обычная функция. При прочих равных [выигрывает нешаблонная](https://eel.is/c++draft/over.match.best.general).

Выбор сделали при компиляции. Это пример **статического полиморфизма**. Для каждого вызова достаточно типов, с которыми работает компилятор.

### Какой конструктор вызовется?

Внутри шаблона класса `C<T>` можно писать просто `C`, когда имеем в виду текущую специализацию. Например, `C& operator=(const C&);`. А что будет, если вместо обычного конструктора написать шаблонный метод-конструктор с другим параметром `P`?

```cpp
#include <iostream>
#include <type_traits>

template<class T>
struct C {
    template<class P>
    C(const P&) { std::cout << "template "; }
};

int main() {
    static_assert(!std::is_default_constructible_v<C<int>>);
    static_assert(std::is_copy_constructible_v<C<int>>);
    C<int> a(3.2);
    C<int> b(a);
    a = b;
}
```

Сколько раз напечатается `template`? В [эксперименте на занятии](https://godbolt.org/z/szsb7aseT) и здесь — один раз.

1. Объявили шаблон конструктора. Конструктор по умолчанию автоматически уже не появится.
2. Для `a` выбрали шаблон с `P = double`.
3. Шаблон конструктора сам не является конструктором копирования. Компилятор объявил и обычный `C(const C&)`. При создании `b` обе версии подходят одинаково хорошо, побеждает обычная.
4. После этого вызывается сгенерированный оператор присваивания.

Если в параметре шаблона заменить `const P&` на `P&&`, ответ для `b(a)` может поменяться. Это [отдельная ловушка из лекции 10](./lection_10.md#кто-украл-копирование).

### А зачем раньше писали make_pair?

На **1:33:51** вспоминают, что вывод аргументов у функций появился раньше, чем у классов. Обёртка `make_pair` принимала значения, выводила типы и подставляла их за нас.

```cpp
#include <type_traits>
#include <utility>

int main() {
    std::pair<int, double> a(3, 4.5);
    auto b = std::make_pair(3, 4.5);
    std::pair c(3, 4.5);             // C++17
    static_assert(std::is_same_v<decltype(a), decltype(b)>);
    static_assert(std::is_same_v<decltype(a), decltype(c)>);
}
```

Последняя запись использует **CTAD** (*class template argument deduction*). Как компилятор выбирает специализацию и почему результат не всегда очевиден, разберём на [лекции 11](./lection_11.md#ctad).

## Как положить A и B в один вектор?

На **1:34:55** два сюжета лекции встречаются в одной задаче. Есть два чужих класса `A` и `B`. У обоих есть `void execute() const`. Исходники менять нельзя. Хочется написать такой код.

```cpp
std::vector<Executable> tasks;
tasks.push_back(A{});
tasks.push_back(B{});
for (const auto& t : tasks)
    t.execute();
```

Сделаем `template<class T> void run(const T& t)`? Одну задачу запустим, а какой тип писать у элементов вектора? Если хранить `void*`, потеряем информацию о том, как вызвать `execute` и как уничтожить объект.

В [материале к лекции про type erasure](https://gist.github.com/egorbasharin/ae460c7db74dd1900bf62399534b26ef) предлагают **стирание типа**. Устроим наследование внутри нашей обёртки. У каждого конкретного `T` будет свой `Holder<T>`. Все они реализуют один интерфейс `Base`.

```text
vector<Executable>
  [0] → Base* ──▶ Holder<A> [ A ] ──▶ A::execute()
  [1] → Base* ──▶ Holder<B> [ B ] ──▶ B::execute()
```

Дополним набросок с **1:40:17**. Внутри воспользуемся `unique_ptr` и научим обёртку создавать независимую копию через `clone`.

```cpp
#include <iostream>
#include <memory>
#include <vector>

struct A { void execute() const { std::cout << "A "; } };
struct B { void execute() const { std::cout << "B "; } };

class Executable {
    struct Base {
        virtual void execute() const = 0;
        virtual std::unique_ptr<Base> clone() const = 0;
        virtual ~Base() = default;
    };

    template<class T>
    struct Holder : Base {
        T value;
        explicit Holder(const T& x) : value(x) {}
        void execute() const override { value.execute(); }
        std::unique_ptr<Base> clone() const override {
            return std::make_unique<Holder>(value);
        }
    };

    std::unique_ptr<Base> ptr_;

public:
    template<class T>
    Executable(const T& x) : ptr_(std::make_unique<Holder<T>>(x)) {}

    Executable(const Executable& other) : ptr_(other.ptr_->clone()) {}

    Executable& operator=(const Executable& other) {
        ptr_ = other.ptr_->clone();
        return *this;
    }

    void execute() const { ptr_->execute(); }
};

int main() {
    std::vector<Executable> tasks;
    tasks.push_back(A{});
    tasks.push_back(B{});
    auto copy = tasks;
    tasks[0] = tasks[1];
    for (const auto& t : tasks)
        t.execute();
    std::cout << '\n';
    for (const auto& t : copy)
        t.execute();
}
```

```text
B B
A B
```

У шаблонного конструктора специально нет `explicit`, чтобы работал `push_back(A{})`. В момент создания известен `T`, и компилятор подставляет его в `Holder<T>`. Для такого `T` нужны возможность копирования и вызов `execute()` на константном объекте.

На **1:27:33** обсуждали, почему нельзя объявить [виртуальный шаблонный метод](https://eel.is/c++draft/temp.mem). Здесь шаблонным сделали сам класс `Holder`. В каждой его специализации `execute` — обычная виртуальная функция с одной и той же сигнатурой. Именно она и знает, как добраться до своего `value`.

Снаружи у всех элементов одинаковый тип `Executable`. Восстанавливать исходный тип через `dynamic_cast` в цикле не пришлось. Копирование вектора вызывает `clone` для каждого элемента. Отдельных операций перемещения в этой учебной версии нет, поэтому при росте вектора возможны лишние копии. К этому вопросу вернёмся на [лекции 9](./lection_9.md#зачем-вектору-два-присваивания).

После лекции в записи идёт [семинар 7 про приведения и память](./seminar_7.md). Шаблоны и алгоритмы для самостоятельной практики собраны в [семинаре 8](./seminar_8.md#что-мы-потребовали-от-типа).
