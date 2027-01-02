# Лекция 11. Variadic Templates. Fold Expressions. CTAD.

[Слайды](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-11/main.html) · [Семинар 11](./seminar_11.md) · 22.12.2026

[Wrapper](#сколько-конструкторов-нужно-wrapper) · [Пакеты](#что-лежит-в-пакете) · [Рекурсия](#как-отделить-первый-элемент) · [Распаковка](#что-именно-повторяется) · [Свёртки](#свёртки) · [CTAD](#ctad) · [Deduction guides](#свои-правила-вывода) · [overloaded](#как-обработать-stdvariant)

## Сколько конструкторов нужно Wrapper?

На **14:01** хотим положить объект `T` внутрь обёртки. У `T` могут быть разные конструкторы. Для строки, например, удобно написать `std::string("abc")` или `std::string(3, 'a')`. Попробуем поддержать оба варианта.

```cpp
template<class T>
struct Wrapper {
    T value;

    template<class A>
    Wrapper(A&& a) : value(a) {}

    template<class A, class B>
    Wrapper(A&& a, B&& b) : value(a, b) {}
};
```

Сколько здесь проблем?

1. Только что на [лекции 10](./lection_10.md#идеальная-передача) выяснили, что `a` и `b` в теле функции — lvalue. Если `T` ждёт, например, `std::unique_ptr<int>` по значению, попытка копирования не пройдёт.
2. Придётся написать ещё один конструктор для трёх аргументов. Потом для четырёх. И мы забыли случай без аргументов.
3. Одноаргументный шаблон может [перехватить копирование](./lection_10.md#кто-украл-копирование) самого `Wrapper`.

С **15:31** вместо отдельных перегрузок пишем один шаблон. Добавим тег `std::in_place`, который на **17:02** предложили использовать для третьего пункта.

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <utility>

template<class T>
struct Wrapper {
    T value;

    template<class... Args>
    explicit Wrapper(std::in_place_t, Args&&... args)
        : value(std::forward<Args>(args)...) {}
};

int main() {
    Wrapper<std::string> empty(std::in_place);
    Wrapper<std::string> one(std::in_place, "abc");
    Wrapper<std::string> two(std::in_place, 3, 'a');
    Wrapper<std::string> copy(two);
    assert(empty.value.empty() && one.value == "abc");
    assert(copy.value == "aaa");

    auto p = std::make_unique<int>(42);
    Wrapper<std::unique_ptr<int>> w(std::in_place, std::move(p));
    assert(!p && *w.value == 42);
}
```

Разберём вызов с `3` и `'a'`. У него три аргумента, первый из них — тег. Для остальных двух компилятор подставил следующие типы.

```text
Args                           int, char
Args&&... args                 int&& n, char&& ch
std::forward<Args>(args)...    std::forward<int>(n), std::forward<char>(ch)
```

Тег в конструктор строки не попал. Для `empty` за тегом вообще ничего нет, поэтому инициализатор превратился в `value()`. Для `copy` тег не передали, сработал обычный конструктор копирования. Похожим образом можно [создать значение внутри `std::optional`](https://en.cppreference.com/w/cpp/utility/optional/optional.html).

### Мы ведь уже умели принимать сколько угодно аргументов

На **18:04** вспоминаем [многоточие в стиле C](./lection_4.md#многоточие-в-списке-параметров). Чтобы вызвать `sumInts(3, 10, 20, 30)`, пришлось явно указать количество чисел. Внутри `va_arg(args, int)` мы сами обещали, что следующий аргумент можно прочитать как `int`. Что, если вместо 30 пришло `30.5`?

В шаблоне количество аргументов и их типы уже есть у компилятора. Потребуем, чтобы все аргументы после вывода по значению были `int`.

```cpp
#include <cassert>
#include <type_traits>

template<class... Args>
int sumInts(Args... args) {
    static_assert((std::is_same_v<Args, int> && ...),
                  "All arguments must be int");
    return (0 + ... + args);
}

int main() {
    const int x = 2;
    assert(sumInts() == 0);
    assert(sumInts(1, x) == 3);
    assert(sumInts(10, 20, 30) == 60);
    // sumInts(10, 20, 30.5);
}
```

Для `x` вывели `int`, поскольку передавали по значению. Проверка пройдёт. Для `30.5` получится `double`, и уже при компиляции увидим наше сообщение. К обеим конструкциям с многоточием в скобках вернёмся в [разделе про свёртки](#свёртки).

## Что лежит в пакете?

На **21:03** разделяют две записи из первого примера.

* `class... Args` объявляет **пакет параметров шаблона**. В данном случае каждый его элемент — тип.
* `Args&&... args` раскрывает эти типы в параметры функции и объявляет **пакет параметров функции** `args`. Через него мы обращаемся к самим аргументам.

[Пакет](https://eel.is/c++draft/temp.variadic) может содержать ноль или больше элементов. Шаблон с пакетом параметров называют вариативным. Из [лекции 8](./lection_8.md#что-подставляем-в-угловые-скобки) помним, что в угловые скобки можно передавать типы, значения и другие шаблоны. Для всех трёх случаев есть пакеты.

```cpp
#include <cstddef>

template<int... Ns>
struct Numbers {};

template<class... Ts>
struct Types {
    static constexpr std::size_t count = sizeof...(Ts);
};

template<template<class> class... Templates>
struct Factories {};

template<class T>
struct Box {};

template<class... Args>
constexpr std::size_t count(const Args&... args) {
    static_assert(sizeof...(Args) == sizeof...(args));
    return sizeof...(args);
}

int main() {
    using N = Numbers<1, 2, 3>;
    using F = Factories<Box, Box>;
    static_assert(sizeof(N) > 0 && sizeof(F) > 0);
    static_assert(Types<>::count == 0);
    static_assert(Types<int, double, int>::count == 3);
    static_assert(count(42, 'x', 3.14) == 3);
}
```

У `Types<int, double, int>` первый и последний тип совпадают. Всё равно элементов три. `sizeof...(Ts)` возвращает количество элементов пакета. Тип результата — `std::size_t`. Для сравнения, `sizeof(Types<int, double, int>)` даёт размер объекта класса в байтах.

### Можно ли поставить что-то после пакета?

Вопрос на **23:02**. Возьмём два списка параметров, почти одинаковых на вид.

```cpp
template<class First, class... Rest>
struct Good {};

// template<class... Ts, class Last> struct Bad {};
// template<class... Ts, class Last = int> struct BadDefault {};
```

В первичном шаблоне класса пакет должен стоять последним. Даже аргумент по умолчанию у `Last` не поможет. В шаблоне функции следом за пакетом [разрешены параметры](https://eel.is/c++draft/temp.param), которые можно вывести из списка параметров функции или получить по умолчанию.

```cpp
#include <type_traits>

template<class... Ts, class U>
void f(U) {
    static_assert(sizeof...(Ts) == 2);
    static_assert(std::is_same_v<U, char>);
}

template<class... Ts, class U = int>
void g() {
    static_assert(sizeof...(Ts) == 2);
    static_assert(std::is_same_v<U, int>);
}

int main() {
    f<int, double>('a');
    g<int, double>();
}
```

`int` и `double` попали в `Ts`. У `f` значение `U` получили из `'a'`, у `g` взяли `int` по умолчанию.

А если переставить многоточие в списке **параметров функции**?

```cpp
template<class... Ts>
void h(Ts... values, int last) {}

void example() {
    // h(1, 2, 3);     // сколько аргументов отдать в values?
    h<int, int>(1, 2, 3);
}
```

Здесь последний `int` известен. Однако для пакета параметров функции, который не стоит в конце, [вывод из вызова не выполняется](https://eel.is/c++draft/temp.deduct.call). Компилятор не перебирает разбиения списка аргументов. Во второй строке вызова мы явно указали два типа, и граница известна.

### А два пакета сразу?

На **24:41** рассматривают частичную специализацию. В ней границы пакета можно определить по форме типа. Например, у типа функции отдельно видны результат и параметры.

```cpp
#include <cstddef>
#include <tuple>
#include <type_traits>
#include <utility>

template<class T>
struct FuncTraits;

template<class... Args, class Ret>
struct FuncTraits<Ret(Args...)> {
    using return_type = Ret;
    static constexpr std::size_t arity = sizeof...(Args);
};

template<class T, class U>
struct Zip;

template<class... Ts, class... Us>
struct Zip<std::tuple<Ts...>, std::tuple<Us...>> {
    using type = std::tuple<std::pair<Ts, Us>...>;
};

int main() {
    using F = FuncTraits<double(int, char, bool)>;
    static_assert(F::arity == 3);
    static_assert(std::is_same_v<F::return_type, double>);

    using Z = Zip<std::tuple<int, char>, std::tuple<double, bool>>::type;
    using Expected = std::tuple<std::pair<int, double>, std::pair<char, bool>>;
    static_assert(std::is_same_v<Z, Expected>);
}
```

У `Zip` один пакет извлекли из левого кортежа, другой из правого. Посмотрим на `std::pair<Ts, Us>...`.

```text
Ts          int              char
Us          double           bool
             ↓                ↓
пары    pair<int, double>   pair<char, bool>
```

Оба пакета раскрываются в одном образце, поэтому элементы берутся попарно. У пакетов должна быть одинаковая длина. Для двух кортежей длины 2 получится ровно две пары.

## Как отделить первый элемент?

С **26:53** вычисляем сумму чисел, которые известны ещё при компиляции. Хотим, чтобы выражение `IntSum<1, 2, 3>::value` можно было проверить через `static_assert`.

```cpp
template<int... Ns>
struct IntSum;

template<>
struct IntSum<> {
    static constexpr int value = 0;
};

template<int First, int... Rest>
struct IntSum<First, Rest...> {
    static constexpr int value = First + IntSum<Rest...>::value;
};

static_assert(IntSum<>::value == 0);
static_assert(IntSum<2>::value == 2);
static_assert(IntSum<1, 2, 3>::value == 6);
```

У первичного шаблона есть только объявление. `IntSum<>` — полная специализация для пустого пакета. В частичной специализации для непустого пакета отделили одно число и передали остальные в тот же шаблон.

```text
IntSum<1, 2, 3>::value
= 1 + IntSum<2, 3>::value
= 1 + (2 + IntSum<3>::value)
= 1 + (2 + (3 + IntSum<>::value))
= 1 + (2 + (3 + 0))
```

Здесь не будет рекурсивных вызовов функций во время выполнения. Компилятор инстанцирует специализации с всё более короткими списками аргументов. Похожий приём был в [`FibonacciNumber` на семинаре 8](./seminar_8.md#1-fibonaccinumber).

### Теперь сложим в кортеж объекты разных типов

С **31:00** применяем тот же приём к типам. Пусть у непустого кортежа есть первый элемент и ещё один кортеж из оставшихся элементов.

```cpp
#include <cassert>
#include <string>

template<class... Ts>
struct Tuple {};

template<class Head, class... Tail>
struct Tuple<Head, Tail...> {
    Head head;
    Tuple<Tail...> tail;

    Tuple(const Head& h, const Tail&... t)
        : head(h), tail(t...) {}
};

int main() {
    Tuple<int, double, std::string> t{1, 2.5, "abc"};
    assert(t.head == 1);
    assert(t.tail.head == 2.5);
    assert(t.tail.tail.head == "abc");
}
```

```text
Tuple<int, double, string>
├── head = 1
└── tail = Tuple<double, string>
    ├── head = 2.5
    └── tail = Tuple<string>
        ├── head = "abc"
        └── tail = Tuple<>
```

В последнем узле пакет `Tail` пуст, поэтому `tail(t...)` превращается в `tail()`. Для `Tuple<>` подходит первичный шаблон. В этом учебном варианте элементы копируются. Как дать имена вроде `get<2>` и обойтись без ручного `tail.tail`, разбираем [на семинаре 11](./seminar_11.md#от-пары-к-кортежу).

## Что именно повторяется?

На **34:00** формулируют правило для *pack expansion*. Перед многоточием есть образец (*pattern*). При раскрытии пакета компилятор подставляет в него по очереди каждый элемент. Самая интересная часть задачи — определить границы образца.

```cpp
template<class... Ts>
int f(Ts&&...) { return 0; }

template<class... Args>
void g(Args... args) {
    f(args...);
    f(++args...);
    f(static_cast<const Args&>(args)...);
    f(f(args...) + args...);
}
```

Для `g(1, 2, 3)` представим, что у параметров имена `a`, `b` и `c`. На слайде есть [пример для C++ Insights](https://cppinsights.io/s/42b1d10f). Попробуем раскрыть первые три строки вручную.

```cpp
f(a, b, c);
f(++a, ++b, ++c);
f(static_cast<const int&>(a),
  static_cast<const int&>(b),
  static_cast<const int&>(c));
```

Во второй строке повторилось всё выражение `++args`. В третьей одновременно раскрылись типы `Args` и соответствующие им параметры `args`. После инкрементов значения локальных переменных равны 2, 3 и 4. Порядок вычисления разных аргументов вызова здесь не задаём.

### Сколько раз позовут f?

Вопрос с **36:38**. В строке `f(f(args...) + args...);` два многоточия. Сначала раскроем внутренний пакет. Во внешнем образце останется ещё один `args`.

```text
f( f(args...) + args... )
       ↓
f( f(a, b, c) + args... )
       ↓
f( f(a, b, c) + a, f(a, b, c) + b, f(a, b, c) + c )
```

Получились три внутренних вызова и один внешний. Проверим, что внутреннее выражение действительно вычисляется три раза. В новом опыте уберём предыдущие инкременты, а `f` будет возвращать сумму.

```cpp
#include <cassert>
#include <iostream>

int calls = 0;

template<class... Ts>
int f(Ts... xs) {
    ++calls;
    return (0 + ... + xs);
}

template<class... Args>
int g(Args... args) {
    return f(f(args...) + args...);
}

int main() {
    int answer = g(1, 2, 3);
    std::cout << answer << ' ' << calls << '\n';
    assert(answer == 24 && calls == 4);
}
```

Каждый внутренний вызов дал 6. Внешний получил `7, 8, 9` и вернул 24. А при `g()` образец не повторится ни разу, останется один внешний вызов `f()`. К нему мы подготовились, положив в сумму начальный ноль.

Вопрос на **40:00**. Достаточно ли, чтобы объекты умели складываться друг с другом? В примере, где `f` возвращает `int`, снаружи требуется ещё и выражение `int + аргумент` для каждого элемента. Наличие только `T + T` этого не гарантирует.

### Ещё три места, где можно раскрыть пакет

На **42:00** берём `MyClass<int, bool, short>`. У него первый тип отделён от двух оставшихся.

```cpp
#include <type_traits>

template<class... Ts>
struct Container {};

template<class A, class... Args>
struct MyClass {
    Container<A, Args...> first;
    Container<Args..., A> last;

    template<Args... values>
    struct Data {};
};

int main() {
    using M = MyClass<int, bool, short>;
    static_assert(std::is_same_v<decltype(M::first), Container<int, bool, short>>);
    static_assert(std::is_same_v<decltype(M::last), Container<bool, short, int>>);
    using D = M::Data<true, 1>;
    static_assert(std::is_empty_v<D>);
}
```

Почему у `last` разрешено что-то поставить после `Args...`? Там мы уже передаём **аргументы** в `Container`. Правило про последнюю позицию относилось к объявлению пакета **параметров**. А в `Data` раскрыли типы `bool, short` и получили два параметра-значения, как если бы написали `template<bool x, short y>`.

Чуть интереснее пример с **43:41**. Есть два класса с одноимёнными методами. Как собрать перегрузки в одном месте?

```cpp
#include <iostream>
#include <utility>

struct A { void method(int)    { std::cout << "A "; } };
struct B { void method(double) { std::cout << "B "; } };

template<class... Mixins>
struct MethodCombiner : Mixins... {
    MethodCombiner(Mixins... xs) : Mixins(std::move(xs))... {}
    using Mixins::method...;
};

int main() {
    MethodCombiner<A, B> both{A{}, B{}};
    both.method(1);
    both.method(2.9);
}
```

```text
A B
```

1. `: Mixins...` превратилось в наследование от `A, B`.
2. `Mixins(std::move(xs))...` вызывает конструктор каждой базы со своим аргументом.
3. `using Mixins::method...;` превратилось в `using A::method; using B::method;`.

Если убрать `using`, поиск имени в двух базах будет [неоднозначным](./lection_7.md#если-в-обеих-базах-есть-p). До сравнения `int` и `double` дело не дойдёт. Благодаря `using` обе функции попали в один набор перегрузок.

## Свёртки

На **46:35** вернёмся к суммированию. Сколько функций нужно написать, если разрешены пакеты, а свёртками пользоваться пока нельзя?

```cpp
constexpr int sum() { return 0; }

template<class First, class... Rest>
constexpr int sum(First first, Rest... rest) {
    return first + sum(rest...);
}

static_assert(sum(1, 2, 3) == 6);
```

Получили рекурсию, как у `IntSum`. Отличие в том, что теперь суммируем аргументы функции. С C++17 всю цепочку сложений можно записать одним [fold expression](https://eel.is/c++draft/expr.prim.fold).

```cpp
template<class... Args>
constexpr auto sum(Args... args) {
    return (0 + ... + args);
}

static_assert(sum() == 0);
static_assert(sum(1, 2, 3) == 6);
```

В `f(args...)` получили список аргументов. В `(0 + ... + args)` получили одно выражение `(((0 + a) + b) + c)`. Внешние круглые скобки у свёртки обязательны.

### Как расставятся скобки?

На **48:37** вместо сложения берут вычитание. Так сразу видно, с какой стороны начали группировать.

```cpp
#include <iostream>

template<class... Args>
void example(Args... xs) {
    std::cout << (... - xs) << ' ' << (xs - ...) << '\n';
    std::cout << (10 - ... - xs) << ' ' << (xs - ... - 10) << '\n';
}

int main() {
    example(1, 2, 3);
}
```

| Запись | Вариант | Раскрытие | Результат |
|---|---|---|---|
| `(... - xs)` | Унарная левая | `(1 - 2) - 3` | −4 |
| `(xs - ...)` | Унарная правая | `1 - (2 - 3)` | 2 |
| `(10 - ... - xs)` | Бинарная левая | `((10 - 1) - 2) - 3` | 4 |
| `(xs - ... - 10)` | Бинарная правая | `1 - (2 - (3 - 10))` | −8 |

В левой свёртке многоточие слева от пакета, скобки накапливаются слева. В правой наоборот. У бинарной свёртки есть начальное выражение. Оператор по обе стороны от многоточия должен совпадать.

Скобки определяют группировку. Порядок вычисления операндов зависит ещё и от оператора. Встроенные `&&` и `||` вычисляют левый операнд первым и могут пропустить правый. У обычного `+` такой гарантии последовательности нет. Даже для сложения смена скобок иногда меняет результат, например из-за округления чисел с плавающей точкой.

### Что произойдёт с пустым пакетом?

У `(0 + ... + args)` останется 0. А для `(... + args)` непонятно, какой тип нуля возвращать. Встроенного решения для пустой унарной свёртки по `+` нет.

| Унарная свёртка | Результат для пустого пакета |
|---|---|
| `(xs && ...)` | `true` |
| `(xs \|\| ...)` | `false` |
| `(xs, ...)` | `void()` |

Вот почему `sumInts()` из начала лекции работает. Проверка «все аргументы имеют тип `int`» для пустого набора истинна, а сумме мы сами дали начальное значение. [Упражнение про `all` и `any`](./seminar_11.md#all-и-any).

### Как напечатать через пробел?

На **52:42** попробуем свернуть `operator<<`. У него полезный результат — ссылка на поток, которую можно сразу передать в следующее выражение.

```cpp
#include <iostream>

template<class... Args>
void together(const Args&... args) {
    (std::cout << ... << args);
}

template<class... Args>
void separated(const Args&... args) {
    const char* sep = "";
    auto printOne = [&](const auto& x) {
        std::cout << sep << x;
        sep = " ";
    };
    (..., printOne(args));
}

int main() {
    together(42, "abc", 3);
    std::cout << '\n';
    separated(42, "abc", 3);
    std::cout << '\n';
}
```

```text
42abc3
42 abc 3
```

В первой функции между аргументами нет разделителей. Во второй вызываем `printOne` для каждого аргумента. Она возвращает `void`, поэтому здесь работает встроенная [запятая](./lection_3.md#запятая-тернарный-оператор-и-endl). Сначала напечатали число без пробела и сменили разделитель. Следующие два вызова уже добавили пробел слева. Лишнего пробела в конце нет.

## CTAD

На **58:00** возвращаемся к [примеру с `make_pair`](./lection_8.md#а-зачем-раньше-писали-make_pair). С C++17 при создании объекта компилятор во многих случаях умеет сам определить аргументы шаблона класса. Это **Class Template Argument Deduction**.

```cpp
#include <mutex>
#include <tuple>
#include <type_traits>
#include <utility>

int main() {
    std::pair<int, double> p1{1, 2.0};
    auto p2 = std::make_pair(1, 2.0);
    std::pair p3{1, 2.0};
    std::tuple t{1, 2.0, 'a'};
    static_assert(std::is_same_v<decltype(p1), decltype(p2)>);
    static_assert(std::is_same_v<decltype(p2), decltype(p3)>);
    static_assert(std::is_same_v<decltype(t), std::tuple<int, double, char>>);

    std::mutex m;
    std::lock_guard lock{m};
    static_assert(std::is_same_v<decltype(lock), std::lock_guard<std::mutex>>);
    // std::pair<int> bad{1, 2.0};
}
```

У `std::pair` нельзя дописать только первый аргумент и попросить CTAD вывести второй. Как только появились угловые скобки, задействуются обычные правила задания аргументов, включая значения по умолчанию. У второго параметра `std::pair` значения по умолчанию нет.

И ещё одно ограничение. Для функции, принимающей любую пару, придётся написать, например, `template<class T, class U> void use(const std::pair<T, U>& p)`. В объявлении параметра `void use(std::pair p)` нет инициализатора, по которому мы могли бы вывести специализацию класса.

### Кто выбрал `Box<int>` и кто напечатал `int&`?

Задача с **1:02:48**. Есть два конструктора. Один использует `T`, другой принимает `int&` независимо от того, что такое `T`.

```cpp
#include <iostream>
#include <type_traits>

template<class T>
struct Box {
    Box(const T&) { std::cout << "const T&\n"; }
    Box(int&)     { std::cout << "int&\n"; }
};

int main() {
    int x = 42;
    const int cx = 42;
    Box a{x};
    Box b{cx};
    Box c{42};

    static_assert(std::is_same_v<decltype(a), Box<int>>);
    static_assert(std::is_same_v<decltype(b), Box<int>>);
    static_assert(std::is_same_v<decltype(c), Box<int>>);
}
```

```text
int&
const T&
const T&
```

Чтобы понять первую строку, разделим [вывод типа и инициализацию](https://eel.is/c++draft/over.match.class.deduct).

**Шаг 1. Какой класс строим?** Представим, что из объявлений конструкторов получили два правила вывода (*deduction guides*).

```text
template<class T> Box(const T&) -> Box<T>
template<class T> Box(int&)     -> Box<T>
```

Из `const T&` и переданного `x` удалось вывести `T = int`. Во втором правиле параметр `int&` ничего не говорит о `T`. Мы могли написать `Box<double> d{x}` или `Box<char> e{x}`. Оба класса имеют конструктор от `int&`. Поэтому тип `Box<int>` помогло получить первое правило.

**Шаг 2. Как создать объект этого класса?** Теперь задача выглядит как `Box<int> a{x};`. Доступны два конструктора, `Box(const int&)` и `Box(int&)`. Переменная `x` — изменяемое lvalue, для неё лучше `int&`. Вывели тип по первому конструктору, вызвали второй.

Для `cx` и для литерала `42` обычная изменяемая lvalue-ссылка не подходит. В этих случаях выбрали `const int&`.

## Свои правила вывода

На **1:08:08** строим контейнер по двум итераторам. В сигнатуре конструктора есть тип итератора `Iter`. А в угловых скобках у контейнера хотим увидеть тип **элемента**. Как объяснить эту связь компилятору?

```cpp
#include <cassert>
#include <iterator>
#include <string>
#include <type_traits>
#include <vector>

template<class T>
struct Container {
    std::vector<T> data;

    Container(T x) : data{x} {}

    template<class Iter>
    Container(Iter first, Iter last) : data(first, last) {}
};

template<class Iter>
Container(Iter, Iter) -> Container<typename std::iterator_traits<Iter>::value_type>;

explicit Container(const char*) -> Container<std::string>;

int main() {
    std::vector<double> v{2.5, 4.5};
    Container a(v.begin(), v.end());
    static_assert(std::is_same_v<decltype(a), Container<double>>);
    assert(a.data == v);

    Container b("hello");
    Container c = "hello";
    static_assert(std::is_same_v<decltype(b), Container<std::string>>);
    static_assert(std::is_same_v<decltype(c), Container<const char*>>);
}
```

У `Container(Iter, Iter)` тип `T` в параметрах конструктора не встретился. Добавили [правило вывода](https://eel.is/c++draft/temp.deduct.guide) в той же области видимости, что и класс. Через `std::iterator_traits<Iter>::value_type` достали `double`. Правило не имеет тела. Сами элементы в `data` по-прежнему кладёт конструктор.

### Почему у двух hello разные типы?

На **1:09:15** слово `explicit` встречается в третьем месте. Оно уже было у [конструктора и оператора преобразования](./lection_6.md#как-запретить-лишнее-преобразование), а теперь стоит перед правилом вывода.

* `Container b("hello")` — прямая инициализация. Наше правило для `const char*` участвует в выборе, получаем `Container<std::string>`. Вектор хранит отдельную строку.
* `Container c = "hello"` — копирующая инициализация. Явное правило исключается. Из `Container(T)` при передаче массива по значению выводится `T = const char*`. Вектор хранит указатель на строковый литерал.

В примере оба контейнера можно читать и после окончания строки инициализации. У литерала статическое время хранения. Если вместо него передать адрес локального массива, контейнер указателей не продлит жизнь массива.

### Вектор или вектор векторов?

Вопрос на **1:12:17**. Предскажем, какого типа `v2` и сколько в нём элементов.

```cpp
#include <cassert>
#include <type_traits>
#include <vector>

int main() {
    std::vector v1{1, 2, 3};
    std::vector v2{v1};
    std::vector v3{v1, v1};

    static_assert(std::is_same_v<decltype(v2), std::vector<int>>);
    static_assert(std::is_same_v<decltype(v3), std::vector<std::vector<int>>>);
    assert(v2.size() == 3 && v3.size() == 2);
    v1[0] = 100;
    assert(v2[0] == 1 && v3[0][0] == 1);
}
```

Для `v2{v1}` есть специальный случай. В списке один объект того же шаблона класса. При выводе пропускается первая фаза рассмотрения конструкторов от `initializer_list`. Среди кандидатов есть **copy deduction candidate**, который позволяет из готового `std::vector<int>` вывести снова `std::vector<int>`. После выбора типа создаётся копия из трёх чисел.

У `v3` аргументов два, специальный случай не подходит. Получился список из двух элементов типа `std::vector<int>`. Если нужен вектор из **одного** вектора, можно написать тип явно.

```cpp
std::vector<std::vector<int>> nested{v1};
```

### Что добавили в C++20 и C++23?

На **1:13:06** разбирают ещё три формы вывода. Первая работает с агрегатом, вторая с псевдонимом шаблона.

```cpp
#include <type_traits>
#include <utility>

template<class T, class U>
struct Point { T x; U y; };

template<class T>
using IntPair = std::pair<int, T>;

int main() {
    Point p{1, 2.5};
    IntPair ip{1, 2.5};
    static_assert(std::is_same_v<decltype(p), Point<int, double>>);
    static_assert(std::is_same_v<decltype(ip), std::pair<int, double>>);
}
```

В `Point` нет пользовательского конструктора. Для такого агрегата с C++20 можно получить кандидата по его элементам. У `IntPair` первый тип зафиксирован в самом псевдониме. Остаётся вывести единственный `T`. Это и позволяет выразить то, что мы пытались сделать через `std::pair<int>`.

Третья форма на **1:15:13** — вывод по унаследованному конструктору с C++23.

```cpp
// C++23, GCC 15
#include <type_traits>

template<class T>
struct Base { Base(T) {} };

template<class T>
struct Derived : Base<T> {
    using Base<T>::Base;
};

int main() {
    Derived d{42};
    static_assert(std::is_same_v<decltype(d), Derived<int>>);
}
```

В `Derived` нет своего конструктора от `T`. Через `using` унаследовали конструктор `Base<T>`. При проверке с `-std=c++23` GCC 15.2 вывел `Derived<int>`. Apple Clang 21 в этом примере сообщил, что не нашёл подходящего правила вывода. На нём можно написать `Derived<int> d{42};` или добавить перед `main` своё правило.

```cpp
template<class T>
Derived(T) -> Derived<T>;
```

## Как обработать std::variant?

На **1:16:04** собираем последнюю задачу из трёх уже знакомых конструкций. В [`std::variant`](./seminar_7.md#stdvariant) лежит одно из трёх значений. Хотим написать отдельную обработку для каждого типа и передать все три функции в `std::visit`.

```cpp
#include <iostream>
#include <string>
#include <variant>

template<class... Fs>
struct overloaded : Fs... {
    using Fs::operator()...;
};

int main() {
    std::variant<int, double, std::string> v = 3.14;
    auto print = overloaded{
        [](int x) { std::cout << "int " << x << '\n'; },
        [](double x) { std::cout << "double " << x << '\n'; },
        [](const std::string& s) { std::cout << "string " << s << '\n'; }
    };

    std::visit(print, v);
    v = std::string{"abc"};
    std::visit(print, v);
    v = 42;
    std::visit(print, v);
}
```

```text
double 3.14
string abc
int 42
```

Какие типы подставились вместо `Fs`? У каждой лямбды свой тип замыкания. Назовём их `F1`, `F2` и `F3`. Для понимания раскроем пакет вручную.

```cpp
struct Visitor : F1, F2, F3 {
    using F1::operator();
    using F2::operator();
    using F3::operator();
};
```

Получился [`MethodCombiner`](#ещё-три-места-где-можно-раскрыть-пакет), только вместо `method` у нас оператор вызова. Каждая лямбда инициализирует одну базу. CTAD для агрегатов вывел специализацию `overloaded<F1, F2, F3>`.

[`std::visit`](https://eel.is/c++draft/variant.visit) смотрит, какая альтернатива активна во время выполнения, и вызывает обработчик с её значением. Для каждой возможной альтернативы такой вызов должен быть корректным уже при компиляции. В этом варианте все три обработчика возвращают `void`.

На **1:21:34** предлагают переключить стандарт на C++17. Раскрытие `using` уже работает, а вывод для агрегата ещё не появился. Чтобы пример собрался, достаточно добавить одно правило перед `main`.

```cpp
template<class... Fs>
overloaded(Fs...) -> overloaded<Fs...>;
```

### Как связаны итераторы и правило для Container?

После слайдов (**1:22:08**) возвращаются к [итераторам очереди с семинара 9](./seminar_9.md#итераторы-очереди). У `Container` выше был конструктор с двумя итераторами. Какие операции нужны, чтобы по ним прочитать все элементы?

```cpp
template<class Iter>
void printRange(Iter first, Iter last) {
    for (; first != last; ++first)
        std::cout << *first << ' ';
}
```

У `begin()` и `end()` пустого контейнера значения совпадают. Поэтому сначала сравниваем, потом разыменовываем. `end()` обозначает границу за последним элементом. В таком обходе не нужны ни индекс, ни вычитание итераторов. Подойдёт и односвязная очередь, если её итератор поддерживает эти операции. Подробнее про [категории итераторов на семинаре 8](./seminar_8.md#что-умеет-итератор).

На [семинаре 11](./seminar_11.md) от распаковки аргументов переходим к обходу кортежа по индексам. Упражнения на эти приёмы — [логгер](./seminar_11.md#1-логгер), [события](./seminar_11.md#2-event) и [`tuple_utils`](./seminar_11.md#3-tuple_utils).
