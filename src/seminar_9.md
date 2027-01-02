# Семинар 9. Категории выражений и FIFO-очередь

[Лекция 9](./lection_9.md) · [Пример с занятия](https://godbolt.org/z/Eczv99v5n) · [Семинар 10](./seminar_10.md) · 15.12.2026

[Разминка](#что-стоит-справа) · [Ссылки](#что-можно-подставить-вместо-вопроса) · [Разбор строки](#как-разобрать-длинное-выражение) · [StringBuilder](#почему-builder-копирует-строку) · [Очередь](#дорешка-9) · [Итераторы](#итераторы-очереди)

## Что стоит справа?

[Заготовка из семинара](https://godbolt.org/z/4zqcqrTK5). Возьмём две переменные и несколько раз запишем почти одно и то же выражение.

```cpp
int i = 42;
int& ref = i;
```

Как отвечать на вопрос «какой тут тип»? В первом столбце пишем выражение, во втором его тип, в третьем [категорию значения](./lection_9.md#почему-на-картинке-пять-названий). Последний столбец нужен, чтобы проверить себя компилятором.

| `expr` | Тип | Категория | `decltype((expr))` |
|---|---|---|---|
| `42` | `int` | prvalue | `int` |
| `i` | `int` | lvalue | `int&` |
| `ref` | `int` | lvalue | `int&` |
| `i + 42` | `int` | prvalue | `int` |
| `++i` | `int` | lvalue | `int&` |
| `i++` | `int` | prvalue | `int` |
| `i = 24` | `int` | lvalue | `int&` |
| `std::move(ref)` | `int` | xvalue | `int&&` |

Почему у двух инкрементов разные ответы? После встроенного префиксного инкремента получаем сам изменённый объект. После постфиксного нужно вернуть старое значение, хотя в `i` его уже нет. У пользовательского типа смотрим, [как объявлена конкретная перегрузка](./lection_6.md#зачем-у-постфикса-int).

```cpp
#include <cassert>
#include <type_traits>
#include <utility>

int main() {
    int i = 42;
    int& ref = i;
    static_assert(std::is_same_v<decltype((i)), int&>);
    static_assert(std::is_same_v<decltype(++i), int&>);
    static_assert(std::is_same_v<decltype(i++), int>);
    static_assert(std::is_same_v<decltype(std::move(ref)), int&&>);
    assert(i == 42);
}
```

А почему в конце всё ещё 42? Операнд `decltype` не вычисляется. Нам нужны были тип и категория выражения, поэтому до изменения переменной дело не дошло. Предупреждение Clang `-Wunevaluated-expression` у двух инкрементов как раз об этом.

## Что можно подставить вместо вопроса?

```cpp
using String = std::string;
String makeStr() { return "hello"; }

void bar() {
    String s = "abc";
    // String ? c1 = s;
    // String ? c2 = makeStr();
    // String ? c3 = std::move(s);
}
```

| Правая часть | Категория | Ссылка для изменения объекта | К чему привязались |
|---|---|---|---|
| `s` | lvalue | `String& c1 = s;` | К строке `s` |
| `makeStr()` | prvalue | `String&& c2 = makeStr();` | К материализованному результату вызова |
| `std::move(s)` | xvalue | `String&& c3 = std::move(s);` | Снова к `s` |
| `String{}` | prvalue | `String&& c4 = String{};` | К новой пустой строке |

Если достаточно читать, во всех четырёх случаях подходит `const String&`. И ещё одна проверка. Какая из этих четырёх строчек вызвала перемещающий конструктор из `s`? Ни одна. Для `c1` и `c3` даже адреса совпадают.

### Где потерялся второй амперсанд?

```cpp
#include <cassert>
#include <string>
#include <utility>

using String = std::string;
String makeStr() { return "hello"; }
void foo(String&& text) { text += '!'; }

int main() {
    String&& s = makeStr();
    String& s1 = s;
    assert(&s == &s1);
    // foo(s);             // имя s — lvalue
    foo(std::move(s));
    assert(s1 == "hello!");
    foo(makeStr());
    assert(s1 == "hello!");
}
```

Для `foo` подходят и `std::move(s)`, и `makeStr()`. В первом случае функция меняет знакомый нам объект. Во втором изменяет другой временный объект, который тут же уничтожается. Даже внутри `foo` параметр `text` имеет имя. Чтобы передать его дальше такой же функции от `String&&`, надо снова явно разрешить перемещение.

### Что обменяет конструктор строки?

В [примере с занятия](https://godbolt.org/z/Eczv99v5n) перемещающий конструктор вызывает `std::swap` для указателя и размера. Но чтобы обменять указатели, нужны два значения. Что лежит в новой строке до первого обмена?

```cpp
#include <cassert>
#include <cstddef>
#include <cstring>
#include <utility>

class String {
    char* data_ = nullptr;
    std::size_t size_ = 0;

public:
    explicit String(const char* s) : size_(std::strlen(s)) {
        data_ = new char[size_ + 1];
        std::memcpy(data_, s, size_ + 1);
    }
    String(String&& other) noexcept {
        std::swap(data_, other.data_);
        std::swap(size_, other.size_);
    }
    ~String() { delete[] data_; }

    const char* data() const { return data_; }
    std::size_t size() const { return size_; }
};

int main() {
    String a("hello");
    const char* old = a.data();
    String b(std::move(a));
    assert(b.data() == old && b.size() == 5);
    assert(a.data() == nullptr && a.size() == 0);
}
```

В этом отдельном примере `String` — наш класс. Инициализаторы полей сработали до входа в тело перемещающего конструктора. Поэтому `a` получила `nullptr` и нулевую длину. Если убрать инициализаторы обоих полей, `std::swap` попытается прочитать их неопределённые значения. В C++20 это UB.

Адрес массива из шести байт с учётом терминатора остался тем же. В конце `b` освободит массив, а `delete[] nullptr` в деструкторе `a` ничего не сделает. Здесь показан только конструктор. Для `b = std::move(a)` пришлось бы ещё решить, куда деть прежний массив `b`, как в [примере с Buffer](./lection_9.md#а-куда-делся-старый-буфер).

## Как разобрать длинное выражение?

В примере семинара в `std::move(s)` использована переменная `s`. Дадим ей отдельное значение. Важно, что дальше нам всё ещё нужна строка `funcS` для получения среза.

```cpp
#include <cassert>
#include <string>
#include <string_view>
#include <type_traits>
#include <utility>

std::string makeStr() { return "abcdef"; }

std::string foo(std::string s) {
    std::string funcS = makeStr();
    std::string result = std::move(s);
    std::string funcSubStr{std::string_view{funcS}.substr(2)};

    static_assert(std::is_same_v<
        decltype(std::string_view{funcS}.substr(2)), std::string_view>);
    static_assert(std::is_same_v<decltype(result += funcS), std::string&>);
    static_assert(std::is_same_v<decltype("bar"), const char (&)[4]>);

    result += funcS + funcSubStr;
    result += "bar";
    return result;
}

int main() {
    assert(foo(">") == ">abcdefcdefbar");
}
```

Начинаем с самого вложенного выражения.

1. `makeStr()` возвращает `std::string` по значению. Это prvalue. У имени созданной переменной `funcS` категория lvalue.
2. `std::move(s)` даёт xvalue. Здесь уже создаётся отдельный `result`, так что выбрали перемещающий конструктор строки.
3. `std::string_view{funcS}` — prvalue. Для вызова метода временный вид материализуется. Символы по-прежнему принадлежат `funcS`.
4. `2` — prvalue типа `int`. При передаче индекса происходит преобразование к `std::string_view::size_type`.
5. [`std::string_view::substr`](https://en.cppreference.com/w/cpp/string/basic_string_view/substr.html) возвращает **`std::string_view` по значению**. Получился вид на `"cdef"`. Собственную строку создаём только внешним конструктором `std::string funcSubStr{...}`.
6. `funcS + funcSubStr` даёт prvalue типа `std::string`. Внешний `result += ...` возвращает `std::string&`, всё выражение — lvalue.
7. `"bar"` — lvalue типа `const char[4]`. Четвёртый символ — завершающий ноль. При передаче в перегрузку от `const char*` массив преобразуется в указатель на первый символ.
8. В `return result;` оставили имя локальной строки, чтобы [не мешать NRVO](./lection_9.md#писать-ли-move-в-return). Вызов `foo(">")` — prvalue.

Что поменяется, если вместо `std::string funcSubStr{...}` записать `auto part = std::string_view{funcS}.substr(2);`? Отдельного массива символов у `part` не появится. Внутри функции смотреть на `funcS` через него можно, пока её буфер действителен. Возвращать этот вид на локальную строку наружу опасно.

## Почему builder копирует строку?

В [заготовке StringBuilder](https://godbolt.org/z/sMjnGGxnx) перегрузили `<<` и преобразование к `std::string`. Хочется написать такую строчку.

```cpp
std::string s = StringBuilder{} << "Hello, " << "World!";
```

Объект временный, хотелось бы в конце забрать его буфер. Добавим преобразование `operator std::string() &&`. Хватит ли этого? Посмотрим на старую сигнатуру вставки.

```cpp
StringBuilder& operator<<(const std::string& s);
```

Уже после первой вставки получили lvalue. Последняя вставка тоже вернула lvalue. Квалификатор `&&` на преобразовании в строку здесь не сработает. Надо сохранить категорию на каждом звене цепочки.

```cpp
#include <cassert>
#include <string>
#include <string_view>
#include <type_traits>
#include <utility>

class StringBuilder {
    std::string data_;
public:
    StringBuilder& operator<<(std::string_view s) & {
        data_ += s;
        return *this;
    }
    StringBuilder&& operator<<(std::string_view s) && {
        data_ += s;
        return std::move(*this);
    }
    operator std::string() const & { return data_; }
    operator std::string() && { return std::move(data_); }
};

int main() {
    StringBuilder b;
    static_assert(std::is_same_v<decltype(b << "x"), StringBuilder&>);
    static_assert(std::is_same_v<decltype(StringBuilder{} << "x"),
                                 StringBuilder&&>);

    std::string first = b << "Hello";
    std::string second = b << "!";
    std::string third = StringBuilder{} << "Hello, " << "World!";
    assert(first == "Hello" && second == "Hello!" && third == "Hello, World!");
}
```

У `b` после первого преобразования сохранился текст, смогли дописать в него восклицательный знак. В последней строке на каждой вставке вернули ссылку на тот же временный builder и успели получить собственную строку до его уничтожения.

А что если написать `auto&& tmp = StringBuilder{} << "Hello";`? Ссылка пришла из функции `operator<<`. По той же причине, что в [`g(32)`](./lection_9.md#а-если-сохранить-результат), после точки с запятой у нас висячая ссылка.

## Дорешка 9

В `src/task_1/queue.hpp` пишем `cls09::queue<T>`. За саму очередь 2 балла, за итераторы ещё 1. В [прошлой дорешке](./seminar_8.md#3-priority_queue) следующим выходил элемент с наибольшим приоритетом. Сейчас действует FIFO, first in, first out.

### Сколько объектов T у пустой очереди?

Тест `empty_is_lightweight` предлагает тип, у которого удалён конструктор по умолчанию и есть массив на 10 000 байт. Пустая очередь должна создаваться, причём `sizeof(q) < sizeof(Heavy)`. Значит, хранить внутри очереди фиктивный объект `T` неудобно. Достаточно начала списка, конца и счётчика.

```text
пусто       head = nullptr, tail = nullptr, size = 0

push(7)     head ──▶ [7 | ∅] ◀── tail

push(4)     head ──▶ [7 | •] ──▶ [4 | ∅] ◀── tail

pop()       head ──▶ [4 | ∅] ◀── tail

pop()       head = nullptr, tail = nullptr, size = 0
```

У непустой очереди `head` указывает на первый узел, `tail` на последний, `tail->next` пуст. Для `push` не надо бежать по списку целиком. Для `pop` из одного элемента важно обновить **оба** конца. Иначе следующая вставка пойдёт через адрес удалённого узла.

### Зачем две версии push?

```cpp
void push(const T& value);
void push(T&& value);

T& front();
const T& front() const;
void pop();
std::size_t size() const;
```

Внутри узла сразу конструируем элемент. Вариант `T value; value = x;` потребовал бы и создание пустого `T`, и присваивание. В `push_front_pop` отдельно проверяют, что присваиваний элементов не было.

```cpp
struct Node {
    T value;
    Node* next = nullptr;

    explicit Node(const T& x) : value(x) {}
    explicit Node(T&& x) : value(std::move(x)) {}
};
```

У `push(T&& value)` в теле снова именованное lvalue. Какую перегрузку выберет `new Node(value)`? Первую. Если выбрали вторую версию `push` и хотим передать это разрешение на перемещение дальше, пишем `new Node(std::move(value))`.

Сначала создаём узел целиком, только потом присоединяем его к списку и меняем размер. Если конструктор `T` бросил исключение, выражение `new Node(...)` освободит выделенную под узел память. Старый список ещё не трогали. Именно это нужно для `exception_in_push`.

### Как переместить очередь?

Пусть в `a` пять элементов, в `b` семь. Сравним две строки в независимых опытах.

| Операция | Что стало с `a` | Что стало с `b` | Операции над элементами |
|---|---|---|---|
| `b = a` | Остались пять узлов | Пять собственных копий | Пять копирований, старые семь элементов уничтожены |
| `b = std::move(a)` | Очередь пуста | Получила бывшие узлы `a` | Старые семь уничтожены, новых копирований и перемещений элементов нет |

При перемещении очереди **ни один `T` перемещать не нужно**. У нас уже есть пять готовых узлов на правильных адресах. Передаём начало, конец и размер. Конструктор перемещения делает это за O(1). В присваивании надо ещё освободить прежний список приёмника.

Что будет, если в перемещающем присваивании только обменять две очереди? Узлы не потеряются, но в источнике останутся прежние семь элементов. В `move_assign` сразу после присваивания проверяют `a.size() == 0` и число живых объектов, равное пяти.

### Бросили исключение на третьей копии

Представим, что копирующий конструктор в цикле уже создал два узла. На третьем `T` бросил `std::runtime_error`. Если мы записали сырые указатели прямо в поля недостроенной очереди, кто освободит первые два узла? Деструктор недостроенного объекта целиком не вызовется.

Один вариант — собирать копию в отдельной, уже сконструированной очереди. Для такого фрагмента предполагаем, что `swap` без исключений обменивает три поля, а у пустой очереди корректно инициализированы оба указателя и размер.

```cpp
queue(const queue& other) : queue() {
    queue tmp;
    for (auto* p = other.head_; p; p = p->next)
        tmp.push(p->value);
    swap(tmp);
}

queue& operator=(const queue& other) {
    if (this != &other) {
        queue tmp(other);
        swap(tmp);
    }
    return *this;
}
```

На неудаче `tmp` сам освободит уже созданные узлы. На успехе в присваивании `tmp` унесёт прежнее содержимое приёмника. Это [copy-and-swap](./seminar_5.md#copy-and-swap). А зачем здесь дополнительная проверка адресов? В `copy_self_assign` требуют, чтобы `q = std::as_const(q)` вообще не копировало и не перемещало элементы. Вариант с параметром по значению успел бы изготовить копию ещё до входа в оператор.

## Итераторы очереди

Итератору достаточно помнить адрес узла. `begin()` берёт голову, `end()` хранит пустой указатель. Для перехода вперёд идём по `next`. Предыдущего узла у нас нет, поэтому обещаем категорию `std::forward_iterator_tag`.

| Псевдоним в `std::iterator_traits` | `iterator` | `const_iterator` |
|---|---|---|
| `value_type` | `T` | `T` |
| `reference` | `T&` | `const T&` |
| `pointer` | `T*` | `const T*` |
| `difference_type` | `std::ptrdiff_t` | `std::ptrdiff_t` |

Зачем сразу две версии, если код почти один? Внутри можно написать общий шаблон `BasicIterator<bool IsConst>`, а тип ссылки выбрать через `std::conditional_t<IsConst, const T&, T&>`. Предусмотрим преобразование из обычного итератора в константный и сравнение между ними. Обратное преобразование позволило бы изменить элемент константной очереди.

```cpp
reference operator*() const { return current_->value; }
pointer operator->() const { return std::addressof(current_->value); }

BasicIterator& operator++() {
    current_ = current_->next;
    return *this;
}
BasicIterator operator++(int) {
    auto before = *this;
    ++*this;
    return before;
}
```

Здесь `next` — сырой указатель, как в `Node` выше. Если связями владеют умные указатели, для невладеющего итератора берём адрес через `.get()`. В `operator->` возвращаем указатель на **значение**. Для `queue<Point>` выражение `q.begin()->x` должно читать координату точки.

### Как проверить, что элементы остались на месте?

```cpp
cls09::queue<int> q;
q.push(7);
q.push(4);
auto second = q.begin();
++second;
int* address = &*second;
q.push(9);
q.pop();
assert(second == q.begin());
assert(address == &q.front());
assert(*second == 4);
```

Удалили первый узел, второй остался по прежнему адресу. Этим и пользуется тест `keep_validity_with_push_and_pop`. Итератор на удалённую семёрку после `pop` использовать уже нельзя.

Наконец, пусть стандартные алгоритмы сами проверят наш интерфейс.

```cpp
cls09::queue<int> q;
for (int i = 0; i < 5; ++i) q.push(0);
std::iota(q.begin(), q.end(), 1);
assert(std::distance(q.begin(), q.end()) == 5);
assert(std::accumulate(q.cbegin(), q.cend(), 0) == 15);
```

Для `std::iota` и `std::accumulate` нужен `<numeric>`. Первый записал числа от 1 до 5 через обычные итераторы. Второй прочитал их через константные. Если в `operator*` вернуть копию, на этапе записи сразу станет видно, что с интерфейсом что-то не так.
