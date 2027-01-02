# Семинар 11. Пакеты параметров, кортежи и функторы

[Лекция 11](./lection_11.md) · [Слайды лекции 11](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-11/main.html) · [Примеры с занятия](https://godbolt.org/z/xsoaTcsKG) · 22.12.2026

[Пакеты](#сколько-аргументов-у-фабрики) · [Свёртки](#all-и-any) · [Вывод типов](#auto-decltype-и-скобки) · [Кортежи](#от-пары-к-кортежу) · [Индексы](#как-обойти-кортеж) · [Логгер](#1-логгер) · [События](#2-event) · [tuple_utils](#3-tuple_utils) · [join](#4-join)

## Сколько аргументов у фабрики?

В [дорешке 10](./seminar_10.md#дорешка-10) фабрике умных указателей надо было передать в конструктор ноль, один или два аргумента. Сколько перегрузок придётся добавить для трёх и четырёх? Если объявить **пакет параметров**, ни одной.

[Заготовка](https://godbolt.org/z/xo9Gh64z5) и [пример с занятия](https://godbolt.org/z/x98x5xoWo). Сразу добавим проверку, что выбралась нужная перегрузка.

```cpp
#include <cassert>
#include <memory>
#include <utility>

struct Foo {
    int which;
    Foo() : which(0) {}
    Foo(int&) : which(1) {}
    Foo(int&&) : which(2) {}
    Foo(int&, char) : which(3) {}
};

template<class T, class... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

int main() {
    int x = 42;
    assert(make<Foo>()->which == 0);
    assert(make<Foo>(x)->which == 1);
    assert(make<Foo>(42)->which == 2);
    assert(make<Foo>(x, 'a')->which == 3);
}
```

Разберём последний вызов. `Args` — пакет типов `int&, char`. `args` — два параметра функции. В `sizeof...(Args)` получим число 2. Многоточие в самом конце `std::forward<Args>(args)...` разворачивает целиком выражение слева от него.

```cpp
new Foo(std::forward<int&>(arg0), std::forward<char>(arg1));
```

У каждого аргумента свой `std::forward` и свой тип. А если заменить всё на `new T(args...)`? Имена параметров — lvalue, поэтому в вызове `make<Foo>(42)` конструктор от `int&` победит вместо `int&&`. [Почему так происходит](./seminar_10.md#как-передать-аргумент-дальше).

## all и any

Хочется получить одно логическое значение для произвольного числа аргументов. Можно было бы рекурсивно отделять первый от остальных. С C++17 для этого есть [fold expression](https://en.cppreference.com/w/cpp/language/fold.html), выражение свёртки.

```cpp
#include <cassert>
#include <memory>
#include <optional>
#include <utility>

template<class... Args>
constexpr bool all(Args&&... args) {
    return (static_cast<bool>(std::forward<Args>(args)) && ...);
}

template<class... Args>
constexpr bool any(Args&&... args) {
    return (static_cast<bool>(std::forward<Args>(args)) || ...);
}

int main() {
    static_assert(all());
    static_assert(!any());
    static_assert(all(42, true, -1));
    static_assert(!any(0, false, nullptr));

    auto p = std::make_unique<int>(0);
    assert(all(p, std::optional<int>{0}));
    assert(!any(std::optional<int>{}, nullptr));
}
```

Для трёх аргументов у `all` в упрощённой записи получится `bool(a) && (bool(b) && bool(c))`. Зачем приводить к `bool`? Среди аргументов может оказаться `unique_ptr` с явным преобразованием. Заодно гарантируем встроенные логические операторы, даже если у класса перегружен свой `operator&&`.

| Вызов | Результат | Почему |
|---|---|---|
| `all()` | `true` | У `&&` нейтральный элемент `true` |
| `any()` | `false` | У `||` нейтральный элемент `false` |
| `any("")` | `true` | Указатель на начало массива из одного нулевого символа ненулевой |
| `all(std::optional<int>{0})` | `true` | Внутри есть значение, хотя оно равно нулю |
| `all(std::make_unique<int>(0))` | `true` | Указатель владеет объектом |

А отработает ли `expensive()` в `any(true, expensive())`? Отработает, аргументы надо вычислить до входа в функцию. Короткое замыкание внутри свёртки может пропустить само преобразование второго аргумента к `bool`. Чтобы отложить вызов, можно было бы передать лямбду и вызывать её уже внутри свёртки.

## auto, decltype и скобки

```cpp
#include <type_traits>
#include <utility>

int main() {
    int x = 42;
    const int& r = x;
    auto a = r;
    auto& b = r;
    auto&& c = x;
    auto&& d = 42;
    decltype(auto) e = r;

    static_assert(std::is_same_v<decltype(a), int>);
    static_assert(std::is_same_v<decltype(b), const int&>);
    static_assert(std::is_same_v<decltype(c), int&>);
    static_assert(std::is_same_v<decltype(d), int&&>);
    static_assert(std::is_same_v<decltype((d)), int&>);
    static_assert(std::is_same_v<decltype(e), const int&>);
}
```

В `auto a = r` выводим тип по значению. У копии нет внешнего `const`, она не ссылка. У `auto& b` есть явно написанная ссылка, а константность объекта сохраняется. В `auto&& c = x` работают те же правила, что для универсальной ссылки. Исключения бывают, например, при выводе из списка в фигурных скобках.

У `decltype` два режима. Для имени или доступа к полю без дополнительных скобок получаем объявленный тип. Для остальных выражений смотрим на [категорию значения](./lection_9.md#int-или-int).

| Категория выражения типа `T` | Результат `decltype((expr))` |
|---|---|
| lvalue | `T&` |
| xvalue | `T&&` |
| prvalue | `T` |

### Скопировали ли мы u?

```cpp
template<class U>
void foo(U&& u) {
    decltype(u) copy = u;
}
```

Для `int x = 42; foo(x);` вывели `U = int&`. Значит, `decltype(u)` даёт `int&`. Переменная с красивым именем `copy` просто сослалась на `x`.

Для `foo(42)` вывели `U = int`. Получается `int&& copy = u;`. А справа именованное lvalue. Такой вызов не скомпилируется. Если нужна независимая величина и тип допускает создание из переданного аргумента, пишем `auto copy = std::forward<U>(u);`. Если нужна ссылка на параметр, в обоих случаях подойдёт `auto& alias = u;`.

### Что вернёт decltype(auto)?

[Пример к семинару](https://godbolt.org/z/cGz4WoaPT). Вставим одну пару скобок в `return`.

```cpp
#include <cassert>
#include <type_traits>

struct Box { int value; };

decltype(auto) by_value(Box& b) { return b.value; }
decltype(auto) by_ref(Box& b) { return (b.value); }

int main() {
    Box b{42};
    static_assert(std::is_same_v<decltype(by_value(b)), int>);
    static_assert(std::is_same_v<decltype(by_ref(b)), int&>);
    by_ref(b) = 24;
    assert(by_value(b) == 24);
}
```

В первом случае применилось правило для имени поля, во втором — для lvalue-выражения. Вот почему `decltype(auto)` полезен для обёрток, которые обязаны вернуть в точности результат чужой функции. За временем жизни всё равно следим сами. Если бы `b` был локальной переменной внутри `by_ref`, у вызывающего кода осталась бы висячая ссылка.

Тип результата можно указать и после параметров, например `auto add(int i, int j) -> decltype(i + j)`. В этой точке имена `i` и `j` уже известны.

## От пары к кортежу

```cpp
std::pair<int, char> p{42, 'a'};
auto q = std::make_pair(42, 'a');
std::pair r{42, 'a'};                // C++17
```

У всех трёх тип `std::pair<int, char>`. В последней строке использовали [вывод аргументов шаблона класса, CTAD](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction.html). Правила вывода (*deduction guides*) помогают сопоставить аргументы конструктора с параметрами шаблона.

Интересное отличие проявляется со ссылками.

```cpp
#include <cassert>
#include <functional>
#include <type_traits>
#include <utility>

int main() {
    int x = 1;
    auto a = std::make_pair(std::ref(x), 2);
    std::pair b{std::ref(x), 2};
    static_assert(std::is_same_v<decltype(a.first), int&>);
    static_assert(std::is_same_v<decltype(b.first), std::reference_wrapper<int>>);
    a.first = 10;
    assert(b.first.get() == 10);
}
```

У `make_pair` после преобразований типа распаковывается `reference_wrapper`. Пара с выводом типов хранит здесь саму обёртку. [Разбор типов в Godbolt](https://godbolt.org/z/TM9jP6exP).

### А если полей четыре?

```cpp
using Data = std::tuple<int, std::string, char, std::vector<int>>;
Data t{42, "foo", 'a', std::vector<int>{24}};
std::string& word = std::get<1>(t);
word += "bar";
```

Можно было бы вложить пары друг в друга. Тогда третий элемент доставали бы через `t.second.second.first`. А если число элементов заранее неизвестно? Разделим типы на голову пакета и хвост.

```cpp
#include <cassert>
#include <cstddef>
#include <string>

template<class... Ts>
struct Tuple;

template<>
struct Tuple<> {};

template<class Head, class... Tail>
struct Tuple<Head, Tail...> {
    Head head;
    Tuple<Tail...> tail;

    template<std::size_t I>
    decltype(auto) get() & {
        static_assert(I < 1 + sizeof...(Tail));
        if constexpr (I == 0)
            return (head);
        else
            return tail.template get<I - 1>();
    }
};

int main() {
    Tuple<int, std::string, char> t{42, {"foo", {'a', {}}}};
    t.get<1>() += "bar";
    assert(t.get<1>() == "foobar");
    assert(t.get<2>() == 'a');
}
```

[Заготовка](https://godbolt.org/z/681brWMqW) и [версия с занятия](https://godbolt.org/z/xsoaTcsKG). Здесь для краткости сделали только доступ к изменяемому lvalue. Как дошли до буквы?

```text
Tuple<int, string, char>.get<2>()
    Tuple<string, char>.get<1>()
        Tuple<char>.get<0>()  →  ссылка на head
```

Специализация `Tuple<>` заканчивает цепочку полей. `if constexpr` выбирает одну ветку ещё при инстанцировании. В `tail.template get<I - 1>()` тип `tail` зависит от параметров шаблона. Слово `template` подсказывает компилятору, что дальше идут аргументы шаблона. Скобки в `return (head)` оставили специально, чтобы вернуть ссылку.

### Почему нельзя написать обычный цикл?

```cpp
std::tuple<int, char, int> t{42, 'a', 24};
int i = 1;
// auto& value = std::get<i>(t);   // ошибка
auto& [a, b, c] = t;
a = 24;
```

При `i == 0` нужен `int&`, при `i == 1` нужен `char&`. Тип результата каждого вызова должен быть известен во время компиляции. С `constexpr std::size_t i = 1` пример с `std::get<i>` сработает. По типу можно обратиться через `std::get<char>(t)`, а `std::get<int>(t)` неоднозначен, таких элементов два.

В [структурном связывании](https://en.cppreference.com/w/cpp/language/structured_binding.html) `auto& [a, b, c]` получили имена для элементов исходного кортежа. Если убрать `&`, в этом примере будем менять локальную копию.

## Как обойти кортеж?

Нужны индексы 0, 1, 2, причём каждый должен попасть в отдельное `std::get<I>`. Тип `std::make_index_sequence<3>` — это `std::index_sequence<0, 1, 2>`. Передадим объект такого типа во вспомогательную функцию, которая выведет весь пакет `I...`.

```cpp
#include <cassert>
#include <cstddef>
#include <functional>
#include <sstream>
#include <tuple>
#include <type_traits>
#include <utility>

template<class Tuple, class F, std::size_t... I>
void each_impl(Tuple&& t, F& f, std::index_sequence<I...>) {
    (static_cast<void>(std::invoke(f, std::get<I>(std::forward<Tuple>(t)))), ...);
}

template<class Tuple, class F>
void each(Tuple&& t, F&& f) {
    constexpr auto n = std::tuple_size_v<std::remove_cvref_t<Tuple>>;
    each_impl(std::forward<Tuple>(t), f, std::make_index_sequence<n>{});
}

int main() {
    std::ostringstream out;
    each(std::tuple{42, 'a', 24}, [&](const auto& x) { out << x << ' '; });
    assert(out.str() == "42 a 24 ");

    int a = 1, b = 2;
    each(std::tie(a, b), [](int& x) { ++x; });
    assert(a == 2 && b == 3);
}
```

Здесь свёртка по встроенной запятой. Для кортежа из трёх элементов логика сводится к последовательности `f(get<0>(t))`, `f(get<1>(t))`, `f(get<2>(t))`. Приведение к `void` позволяет отбросить результат каждого вызова и исключить перегруженную запятую. У пустого пакета ни одного вызова не будет.

Почему по-разному передали `t` и `f`? У кортежа каждый раз берём **новый элемент**, сохраняя категорию доступа. Функтор один на все вызовы. Если он считает, сколько элементов уже увидел, хотим продолжать с прежнего состояния. Именно это проверяют в `task_0_for_each`.

### Из пакета в кортеж и обратно

| Выражение | Что получится |
|---|---|
| `std::make_tuple(x, y)` | Обычно собственные значения, с особым случаем для `std::ref` |
| `std::tie(x, y)` | Кортеж lvalue-ссылок |
| `std::forward_as_tuple(x, 42)` | Кортеж ссылок, у второго элемента тип `int&&` |
| `std::apply(f, t)` | Один вызов `f` со всеми элементами `t` |

[`std::forward_as_tuple`](https://eel.is/c++draft/tuple.creation) удобен для немедленной передачи аргументов. Что если сохранить `auto t = std::forward_as_tuple(42);` до следующей строки? К этому моменту временное число уже уничтожено. Для отложенного вызова надо либо владеть значениями, либо знать, что объекты по всем ссылкам доживут до вызова.

```cpp
#include <cassert>
#include <memory>
#include <tuple>
#include <utility>

int main() {
    auto t = std::make_tuple(std::make_unique<int>(42), 8);
    int result = std::apply(
        [](std::unique_ptr<int> p, int delta) { return *p + delta; },
        std::move(t));
    assert(result == 50);
    assert(!std::get<0>(t));
}
```

Если убрать `std::move(t)`, первый элемент передадим как lvalue. Для параметра по значению понадобится копировать `unique_ptr`, а это запрещено. Здесь [`std::apply`](https://eel.is/c++draft/tuple.apply) разворачивает кортеж в один вызов с двумя аргументами. У `each` с таким же кортежем было бы два отдельных вызова.

## Дорешка 11

Решения в `namespace cls11`. Разминка с `any`, `all` и `for_each` лежит в `task_0_any_all` и `task_0_for_each`. Дальше четыре задачи по 0,75 балла каждая. Почти в каждой важен вопрос, кто владеет аргументом и какие ссылки надо сохранить.

### 1. Логгер

В `task_1_logger/logger.hpp` хотим получить функцию, которая печатает одну строку перед вызовом и другую после него. В описании дан пример с одним аргументом. В тестах есть ещё ноль аргументов и несколько, в том числе с передачей по ссылке.

```cpp
int y = 2;
auto f = cls11::logging_wrapper(
    [](int x, int& y) {
        std::cout << '[' << x << ',' << ++y << ']';
        return x + y;
    }, "(begin)", "(end)");

int r = f(1, y);   // печатает (begin)[1,3](end)
// y == 3, r == 4
```

Во время создания `f` на экране ещё пусто. Обёртка должна сохранить переданный функтор и обе строки до вызова. Если захватить параметры фабрики по ссылке, то с временными строками `"(begin)"` и `"(end)"` ссылки повиснут. Если просто скопировать функтор, не пройдёт пример с лямбдой, которая захватила `unique_ptr`.

Как вернуть результат? Первое, что хочется написать, выглядит так.

```cpp
auto result = f(args...);
std::cout << after;
return result;
```

Какого типа `result`, если `f` возвращает `void`? А если она вернула `int&`, почему мы вдруг сделали копию? Один из способов обойти оба вопроса — поручить печать в конце деструктору локального объекта.

```cpp
#include <cassert>
#include <functional>
#include <iostream>
#include <string>
#include <utility>

template<class F>
auto logged(F&& f, std::string before, std::string after) {
    return [fn = std::forward<F>(f), before = std::move(before),
            after = std::move(after)](auto&&... xs) mutable -> decltype(auto) {
        std::cout << before;
        struct Finish {
            const std::string& message;
            ~Finish() { std::cout << message; }
        } finish{after};
        return std::invoke(fn, std::forward<decltype(xs)>(xs)...);
    };
}

int main() {
    auto hello = logged([] { std::cout << "hi"; }, "[", "]");
    hello();
    int x = 0;
    auto get = logged([](int& n) -> int& { return n; }, "<", ">");
    get(x) = 42;
    assert(x == 42);
}
```

Вывод `[hi]<>`. Внутренний `return` с выражением типа `void` допустим у функции с результатом `void`. Для ссылки `decltype(auto)` сохранил тип, поэтому получилось присвоить 42. Во время выхода из функции результат уже сформирован, а `finish` успевает вывести закрывающую строку.

У этого варианта есть договорённость. Закрывающая строка печатается и при раскрутке стека из-за исключения. Предполагаем, что вывод в деструкторе не бросает. Если требуется логировать только успешные вызовы, такую политику надо задать отдельно.

### 2. Event

На первый взгляд `Event<void(int&)>` получает один параметр, хотя у события есть и тип аргумента, и тип результата. Всё верно. Единственный параметр — **тип функции**. Разобрать его на части можно частичной специализацией.

```cpp
template<class Signature>
class Event;

template<class R, class Arg>
class Event<R(Arg)> {
    std::vector<std::function<R(Arg)>> callbacks_;
    // subscribe и fire
};
```

`subscribe` добавляет очередной обработчик. В `fire` проходим в порядке подписки. Результаты игнорируем даже при `R = int`. Одна и та же функция может быть добавлена дважды, значит, вызовов тоже два.

```cpp
cls11::Event<void(int&)> ev;
ev.subscribe([](int& x) { x = 100; });
ev.subscribe([](int& x) { x += 100; });
ev.subscribe([](int& x) { x += 100; });
int n = 0;
ev.fire(n);
assert(n == 300);
```

Что было бы, если внутри `fire` сделать `auto copy = arg;`? Сами обработчики могли бы успешно довести число до 300, а вызывающий код увидел бы прежний ноль. Для `Arg = int&` надо передавать одну и ту же ссылку.

Отдельно подумайте об `Event<void(std::string)>`. В цикле первый же вызов с `std::move(arg)` может забрать текст. Тогда остальным придёт строка после перемещения. Если каждый должен получить одинаковое собственное значение, для первых подписчиков нужны копии, последнему можно передать исходную строку перемещением. Для совместного чтения естественный интерфейс — `Event<void(const std::string&)>`.

### 3. tuple_utils

#### at_many

```cpp
std::map<std::string, int> counts{{"hello", 1}};
std::map<std::string, std::string> words{{"hello", "привет"}};
auto answer = cls11::at_many("hello", counts, words, counts);
// (1, "привет", 1)
```

Ключ один, пакет контейнеров может быть неоднородным. Разворачиваем `containers.at(key)...` в аргументы кортежа. Почему именно `at`? Если в третьем словаре ключа нет, тест ждёт `std::out_of_range`. Вставлять новый элемент через `operator[]` было бы ошибкой. Для пустого набора в тестах предусмотрен вариант с пустым кортежем.

#### transformElements

Каждый элемент обрабатываем отдельно. В тестах обнаруживается третья ветка, которая особенно важна для модифицирующих функций.

| Можно вызвать `f(x)`? | Результат | Что положить на эту позицию |
|---|---|---|
| Нет | — | Исходный элемент |
| Да | `void` | Вызвать функцию один раз и сохранить элемент с учётом изменений |
| Да | Значение или ссылка | Результат вызова с его типом |

Как выбрать ветку при компиляции? Сначала проверяем `std::is_invocable_v<F&, Arg>`. Только в ветке допустимого вызова можно спрашивать `std::invoke_result_t<F&, Arg>`. Если сначала объявить этот тип для всех элементов, получим ошибку на первом же неподходящем аргументе.

В `test_transform_elements.cpp` есть наглядный набор из четырёх типов. Функтор принимает `float`, `int*` или `char*`.

```text
int         → можно преобразовать во float → получим const char*
int*        → подошла перегрузка для int*  → получим int
char*       → изменили первый символ       → вернём тот же char*
const int*  → ни одна не подошла           → оставим const int*
```

Ещё проверка со ссылками.

```cpp
int x = 0;
double y = 1.5;
auto t = cls11::transformElements(std::tie(x),
    [&](int&) -> double& { return y; });
static_assert(std::is_same_v<decltype(t), std::tuple<double&>>);
assert(&std::get<0>(t) == &y);
```

Если собрать результат обычным `std::make_tuple`, получим копию `double`. Поэтому для результата вызова нужен точный тип. Для нетронутого элемента учитываем, владел ли входной кортеж этим значением. Возвращать наружу ссылку на поле временного кортежа вместо самого значения нельзя.

#### apply

Разворачиваем индексы, как в `each_impl`. Только многоточие теперь стоит **внутри** вызова `std::invoke`.

```cpp
template<class F, class Tuple, std::size_t... I>
decltype(auto) apply_impl(F&& f, Tuple&& t, std::index_sequence<I...>) {
    return std::invoke(std::forward<F>(f),
                       std::get<I>(std::forward<Tuple>(t))...);
}
```

Для пустого кортежа получим один вызов `f()`. Для кортежа со ссылками полезно выписать таблицу результатов `std::get`. Пусть `using T = std::tuple<int, int&, int&&>;`.

| Аргумент | Элемент 0 | Элемент 1 | Элемент 2 |
|---|---|---|---|
| `T&` | `int&` | `int&` | `int&` |
| `const T&` | `const int&` | `int&` | `int&` |
| `T&&` | `int&&` | `int&` | `int&&` |
| `const T&&` | `const int&&` | `int&` | `int&&` |

Константность кортежа затрагивает собственное число в нулевой позиции. Объект, на который ссылается второе поле, от этого константным не становится. А при передаче кортежа как rvalue во втором столбце значений срабатывает свёртка `int& && → int&`.

### 4. join

Хотим собрать несколько функций в один объект и поручить выбор лучшей обычному [разрешению перегрузки](./lection_4.md#перегрузка). Начнём со случая, когда аргументы — разные лямбды.

```cpp
#include <cassert>
#include <string>
#include <type_traits>
#include <variant>

template<class... F>
struct Visitor : F... {
    using F::operator()...;
};

int main() {
    auto choose = Visitor{
        [](int) { return 1; },
        [](bool) { return 2; }
    };
    assert(choose(true) == 2);
    assert(choose(42) == 1);
    static_assert(!std::is_invocable_v<decltype(choose), std::string>);

    auto show = Visitor{
        [](int n) { return std::to_string(n); },
        [](const std::string& s) { return s; }
    };
    std::variant<int, std::string> v = 42;
    assert(std::visit(show, v) == "42");
    v = "hello";
    assert(std::visit(show, v) == "hello");
}
```

У каждой лямбды свой тип и свой `operator()`. Наследуемся от всех типов, через `using` вводим их функции в один набор перегрузок. В C++20 здесь срабатывает вывод параметров для агрегата.

Почему не пройтись по функциям и не вызвать первую подходящую? В `choose(true)` перегрузка от `int` тоже подходит. Но перегрузка от `bool` лучше, потому что ей не нужно преобразование. В `best_appropriate` проверяют именно такой выбор.

Что если ни одна перегрузка не подошла? Внутри проверки `std::is_invocable_v` хотим получить `false`. Безусловный шаблонный `operator()` с ошибкой в теле может сорвать компиляцию самой проверки. Лучше оставить выбор компилятору или ограничить участие обёртки в перегрузке через `requires`.

Для полной версии из `task_4_join` остаются ещё интересные случаи.

* Оболочка должна уметь хранить лямбду с захваченным `unique_ptr`. Функтор при создании передаём с учётом его категории.
* `join(join(f, g), h)` должен сохранить перегрузки внутреннего объекта. Если результатом вызова была ссылка, нельзя потерять её из-за возврата по `auto`.
* От указателя на свободную функцию наследоваться нельзя. Его можно поместить в класс с `operator()`, повторяющим сигнатуру функции. Для нескольких одинаковых типов баз пригодятся обёртки с отдельными индексами. Одинаково хорошие перегрузки для **вызванной** сигнатуры всё равно будут неоднозначны.

Последний пример с [`std::visit`](https://en.cppreference.com/w/cpp/utility/variant/visit.html) связывает семинар с [задачей про JsonValue](./seminar_7.md#1-jsonvalue). У `join` для разных аргументов могут быть разные результаты. Для обычного `std::visit(show, v)` все возможные вызовы должны согласоваться по типу и категории результата. Поэтому в обеих ветках `show` возвращаем `std::string`.
