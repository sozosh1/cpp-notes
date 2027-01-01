# Лекция 6. Classes II

<a id="лекция-6-classes-2"></a>

[Слайды](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-06/main.html) · [Семинар 6](./seminar_6.md) · 20.10.2026

[Операторы](#перегрузка-операторов) · [Выравнивание](#alignment-и-padding) · [POD и ABI](#почему-у-device-два-размера) · [Placement new](#placement-new) · [Наследование](#наследование) · [Виртуальные методы](#виртуальные-методы) · [Деструктор](#зачем-виртуальный-деструктор)

## Как запретить лишнее преобразование?

Начало записи (**10:25**) — продолжение [лекции 5, слайды 42–75](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-05/main.html). На [семинаре 5](./seminar_5.md#2-lazystring) нужно было разрешить `LazyString s = "hello"` и запретить `SharedBuffer b = 10`. И там и там один аргумент. Как компилятору объяснить разницу?

```cpp
struct Buffer {
    explicit Buffer(int size) : size_(size) {}
    int size_;
};

void print_size(const Buffer& b);

void example() {
    Buffer a(10);            // OK
    Buffer b{10};            // OK
    // Buffer c = 10;        // ошибка
    // Buffer d = {10};      // ошибка
    // print_size(10);       // ошибка
    print_size(Buffer{10});  // OK
}
```

Без `explicit` в `print_size(10)` создался бы временный `Buffer`, к нему привязалась бы ссылка. Чуть интереснее `print_size('a')`. Здесь хватило бы одного стандартного преобразования из `char` в `int` и вызова конструктора. Получили буфер размера, равного коду буквы. Точно этого хотели?

При прямой инициализации `Buffer b{10}` явный конструктор подходит. В `Buffer d = {10}` выбор конструктора тоже происходит, но если лучшим оказался явный, такая инициализация запрещена.

### Скобки можно заменить?

Эксперимент с вектором из записи (**14:36**).

```cpp
#include <cassert>
#include <vector>

int main() {
    std::vector<int> a(10);
    std::vector<int> b{10};
    std::vector<int> c(3, 7);
    std::vector<int> d{3, 7};
    assert(a.size() == 10 && a[0] == 0);
    assert(b.size() == 1 && b[0] == 10);
    assert((c == std::vector<int>{7, 7, 7}));
    assert((d == std::vector<int>{3, 7}));
}
```

В `c` конструктор получил количество и значение. В `d` конструктор от `std::initializer_list<int>` получил два элемента. При [инициализации списком](https://eel.is/c++draft/over.match.list) такие конструкторы рассматривают в первую очередь. И у `b` первый элемент равен десяти, хотя у `a` элемента с индексом 10 вообще нет.

## friend и поиск по аргументам

Пусть поле закрытое, но одной внешней функции всё-таки можно его читать и менять (**18:05**).

```cpp
#include <cassert>

namespace model {
class X {
    int i_ = 1;

    friend void setI(X& x, int i) { x.i_ = i; }
    friend int getI(const X& x) { return x.i_; }
    friend int answer() { return 42; }
};
}

int main() {
    model::X x;
    setI(x, 3);
    assert(getI(x) == 3);
    // x.getI();          // такого метода нет
    // model::getI(x);    // нет отдельного объявления в пространстве имён
    // answer();          // как узнать, что надо искать в model?
}
```

Почему `getI` нашлась, а `answer` нет? Обе функции определены внутри `X`, обе **свободные**, у них нет `this`. В вызове `getI(x)` есть аргумент типа `model::X`. К обычному поиску добавляется [argument-dependent lookup, ADL](https://eel.is/c++draft/basic.lookup.argdep). Так можно найти и друга, объявленного только внутри связанного класса. У `answer()` нет аргументов, по которым можно выйти на `X`.

Если дать отдельное объявление `namespace model { int answer(); }`, можно будет вызвать `model::answer()`. И наоборот, `friend` можно только объявить в классе, а определить снаружи.

Чтобы дать доступ целому классу, в определение `X` добавляем `friend class Y;`. Тогда методы `Y` имеют доступ к закрытым членам `X`. Кто кому выдал доступ, важно. `X` автоматически доступа к `Y` не получает. Если `Y` дружит с `Z`, это тоже ничего не говорит о доступе `Z` к `X` (**26:02**).

## Перегрузка операторов

У нас есть счётчик. Хотим писать `++x`, `x++` и `x + 2`. Для начала перепишем привычные выражения через вызовы функций.

| Выражение | Если метод | Если свободная функция |
|---|---|---|
| `++x` | `x.operator++()` | `operator++(x)` |
| `x++` | `x.operator++(0)` | `operator++(x, 0)` |
| `x + y` | `x.operator+(y)` | `operator+(x, y)` |
| `x = y` | `x.operator=(y)` | нельзя |
| `x[i]` | `x.operator[](i)` | нельзя |

Ввести свой `**`, поменять приоритет `+` или научить два `int` по-другому складываться нельзя. Среди неперегружаемых операторов есть `.`, `.*`, `::` и `?:`. [Список и ограничения](https://en.cppreference.com/w/cpp/language/operators.html).

### Зачем у постфикса int?

```cpp
#include <cassert>

struct Counter {
    int n = 0;

    Counter& operator++() {
        ++n;
        return *this;
    }

    Counter operator++(int) {
        Counter old = *this;
        ++*this;
        return old;
    }
};

int main() {
    Counter x;
    Counter a = x++;
    Counter& b = ++x;
    assert(a.n == 0 && b.n == 2);
    ++ ++x;
    assert(b.n == 4);
}
```

Если для обеих операций написать `operator++()`, по одному только возвращаемому типу мы их [не различим](./lection_4.md#перегрузка). Поэтому в постфиксной форме есть фиктивный аргумент `int`. При записи `x++` компилятор подставляет ноль (**31:01**).

Что если вернуть `Counter&` из постфикса? `old` умрёт при выходе, ссылка повиснет. Вернём `*this` — увидим уже новое значение. Нам как раз и нужна копия старого. А у префикса удобно вернуть сам объект по ссылке. Тогда в `++ ++x` оба раза меняем `x`.

Для присваивания тоже обычно возвращают `*this` по ссылке. Как при этом не потерять старый ресурс, уже разобрали в [copy-and-swap](./seminar_5.md#copy-and-swap).

### Две версии квадратных скобок

```cpp
struct Row {
    int a[10]{};
    int& operator[](std::size_t i) { return a[i]; }
    const int& operator[](std::size_t i) const { return a[i]; }
};

Row row;
row[2] = 7;
const Row& cr = row;
// cr[2] = 1;      // ошибка
```

Первый `const` в последней перегрузке относится к результату. Последний `const` позволяет вызвать метод на константном объекте. Пример с матрицей из обсуждения (**36:05**) тоже можно записать по-разному. `m[i][j]` — два вызова, первый возвращает строку или объект, который ведёт себя как строка. Перегруженный `m[i, j]` с двумя аргументами появился в [C++23](https://en.cppreference.com/w/cpp/language/operator_member_access.html).

### Как связать несколько выводов в цепочку?

```cpp
#include <cassert>
#include <sstream>

struct Complex { int i, j; };

std::ostream& operator<<(std::ostream& out, const Complex& c) {
    return out << c.i << ' ' << c.j;
}

std::istream& operator>>(std::istream& in, Complex& c) {
    return in >> c.i >> c.j;
}

Complex operator+(Complex c, int x) {
    c.i += x;
    return c;
}
Complex operator+(int x, Complex c) { return c + x; }

int main() {
    std::istringstream input("1 2");
    Complex c{};
    input >> c;
    std::ostringstream output;
    output << c << " / " << 3 + c;
    assert(output.str() == "1 2 / 4 2");
}
```

`output << c << " / "` разбирается как `(output << c) << " / "`. После первого вызова нужен всё тот же поток. Если внутри вывести в `std::cout`, на экране числа появятся, а в `output.str()` их не будет. Такой баг удобно ловить тестом со строковым потоком.

Почему оператор свободный? Слева у нас объект стандартной библиотеки. В `3 + c` слева вообще `int`. Сложение в обратном порядке свели к уже написанной функции. Для закрытых полей можно дать доступ через `friend`.

### А сколько сравнений надо написать?

Хотим, чтобы точки сортировались сначала по `x`, а при равенстве по `y`. До C++20 удобно сравнить `std::tie(a.x, a.y) < std::tie(b.x, b.y)`. С C++20 есть трёхстороннее сравнение, оно же spaceship (**44:03**).

```cpp
#include <compare>

struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;
};

static_assert(Point{1, 100} < Point{2, 0});
static_assert(Point{1, 2} != Point{1, 3});
static_assert((Point{2, 3} <=> Point{2, 3}) == 0);
```

При `= default` сравниваем поля в порядке объявления до первого различия. При сравнении с нулём результат `<=>` отвечает на вопросы «меньше», «равно» и «больше». Сами знаки `<`, `>=` и т. д. компилятор может переписать через `<=>`. Для `!=` пригодится `==`.

Тонкость из записи (**49:01**). У [defaulted `<=>`](https://eel.is/c++draft/class.compare.default) без своего `==` появляется и `operator==`. Если тело `<=>` написали руками, автоматического `==` по этому правилу уже нет. Одного обычного `operator<` тоже недостаточно, чтобы появилась операция `>`.

| Результат | Пример |
|---|---|
| `std::strong_ordering` | Обычное сравнение двух `int` |
| `std::weak_ordering` | Сортировка слов без учёта регистра. `"Ab"` и `"ab"` попали в одну группу, написание разное |
| `std::partial_ordering` | У `double` с NaN возможен ещё и результат `unordered` |

### Хочу if (c), а получил c == 0

Возьмём отдельно класс без операторов сравнения и без конструктора от числа.

```cpp
struct Complex {
    int i, j;
    explicit operator bool() const {
        return i != 0 || j != 0;
    }
};

void process(bool);

void check(Complex c) {
    if (c) { /* хотя бы одна координата отлична от нуля */ }
    // if (c == 0) {}         // ошибка
    // process(c);            // ошибка
    process(static_cast<bool>(c));
}
```

У функции преобразования тип результата написан после `operator`. Если убрать `explicit`, при `c == 0` компилятор сможет получить `bool`, повысить его до `int` и сравнить два числа. С `explicit` этот путь закрыт. В условии `if` есть специальное контекстное преобразование к `bool`, для него явная функция подходит (**52:03**).

<a id="aligment-padding"></a>

## Alignment и padding

### Мотивация

Вернёмся к адресам (**54:35**). Если распечатать адреса нескольких `int`, почему на привычной машине мы почти наверняка не увидим в конце `1`, `2` или `3`?

Для объекта есть [требование к выравниванию](https://eel.is/c++draft/basic.align), ака **alignment**. Это положительная степень двойки, минимальное значение 1. При выравнивании 4 для начала объекта подходят адреса 100, 104, 108 и т. д.

```cpp
#include <iostream>
#include <type_traits>

int main() {
    std::cout << alignof(int) << '\n';                   // 4
    std::cout << std::alignment_of<int>::value << '\n';  // 4
}
```

Вторая запись — библиотечная обёртка, type trait. Ещё короче можно написать `std::alignment_of_v<int>`.

Зачем вообще вводить такое ограничение? Пусть четыре байта лежат по адресам 101–104. Если мы читаем выровненными четвёрками, понадобятся куски 100–103 и 104–107. Реальный процессор устроен сложнее. На одних архитектурах некоторые невыровненные обращения могут вызвать аппаратное исключение (Alignment Fault, [документация ARM](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Armv8-A%20memory%20model%20guide.pdf?revision=58b1dd0a-3800-4218-b21a-f95a0332034c)). На других обращение может стать дороже, например если данные пересекают границу кэш-линии.

Даже если процессор справился бы, попытка создать объект C++ в неподходяще выровненной памяти даёт UB.

<a id="пример"></a>

### Куда пропали три байта?

```cpp
#include <cstddef>
#include <cstdint>
#include <iostream>

struct T {
    char a;
    std::int32_t b;
};

int main() {
    std::cout << sizeof(T) << ' ' << alignof(T) << ' '
              << offsetof(T, b) << '\n';   // 8 4 4
}
```

Считаем для машины, на которой размер и выравнивание `std::int32_t` равны четырём. Если `T` начинается с адреса 100, сразу после `a` свободен 101. Поставить туда `b` нельзя. Ближайший подходящий адрес 104.

```text
смещение    0    1    2    3    4    5    6    7
           [a] [   padding   ] [       b        ]
адрес      100                 104                108 → следующий T
```

Самое строгое требование здесь у `b`, поэтому `alignof(T) == 4`. Три пропущенных байта называются **padding**.

А если поменять поля местами? `b` займёт 0–3, `a` окажется на смещении 4. Почему размер всё равно восемь? Поставим рядом два объекта в `T arr[2]`. Если шаг будет пять байт, поле `b` второго объекта окажется по адресу 105. Поэтому три байта останутся в конце первого объекта. Это хвостовой padding.

Перестановка помогает, например, для `char, int, char`. На той же машине получается 12 байт. У `int, char, char` получится восемь. Посчитать ещё несколько примеров можно в [задаче GetSize](./seminar_6.md#3-getsize).

### Почему у Device два размера?

Посмотрим, что видит Clang (**1:04:04**). Чтобы компилятору точно понадобилась раскладка класса, создадим объект.

```cpp
struct Device {
    virtual void run() {}
    int id_;
    bool isOn_;
};
Device device;
```

```sh
clang++ -std=c++20 -Xclang -fdump-record-layouts -c device.cpp
```

```text
*** Dumping AST Record Layout
         0 | struct Device
         0 |   (Device vtable pointer)
         8 |   int id_
        12 |   _Bool isOn_
           | [sizeof=16, dsize=13, align=8,
           |  nvsize=13, nvalign=8]
```

Восьмибайтовый указатель в начале появился из-за виртуального метода, [к нему вернёмся](#как-устроен-вызов). Дальше четыре байта под `id_`, один под `isOn_`. Получили 13. До следующего адреса, кратного восьми, осталось три байта.

| Поле в дампе | Что узнали |
|---|---|
| `sizeof=16` | Столько места занимает полный объект с хвостовым padding. Это и есть шаг в массиве |
| `dsize=13` | Размер данных по правилам ABI. Здесь хвостовые три байта исключены |
| `align=8` | Выравнивание полного объекта |
| `nvsize` и `nvalign` | Размер и выравнивание без виртуальных баз. В этом примере их нет |

[Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#data-layout) описывает, как разные части программы договариваются о представлении объектов на уровне бинарного кода. У языка есть `sizeof` и `alignof`. Отдельного оператора C++ для `dsize` нет.

#### POD и хвостовой padding

[Эксперимент из лекции в Godbolt](https://godbolt.org/z/qbazMWjzc), **1:07:05**. У двух базовых классов одинаковые типы полей. К каждой базе добавляем один `char`.

```cpp
struct S { int b; char c; };
class  D { int b; char c; };

struct FromS : S { char d; };
struct FromD : D { char d; };

FromS fs;
FromD fd;
```

Если сохранить этот код в `pod.cpp`, можно сравнить результаты даже без запуска программы на второй машине.

```sh
clang++ -std=c++20 -target x86_64-unknown-linux-gnu -Xclang -fdump-record-layouts -fsyntax-only pod.cpp
clang++ -std=c++20 -target arm64-apple-macos -Xclang -fdump-record-layouts -fsyntax-only pod.cpp
```

| Целевая платформа в Clang | База | `sizeof` базы | `dsize` базы | Смещение `d` | `sizeof` наследника |
|---|---|---:|---:|---:|---:|
| x86-64 Linux | `S` | 8 | 8 | 8 | 12 |
| x86-64 Linux | `D` | 8 | 5 | 5 | 8 |
| arm64 macOS | `S` | 8 | 8 | 8 | 12 |
| arm64 macOS | `D` | 8 | 8 | 8 | 12 |

Почему во второй строке наследник поместился в те же восемь байт? Поле `d` заняло первый байт хвостового padding базы. В первом случае ABI считает всю восьмёрку занятой.

Тут и возникает термин **POD** (Plain Old Data). В правилах раскладки Itanium ABI есть историческая категория *POD for the purpose of layout*. Для таких баз хвостовые байты оставляют за базой. Иначе при копировании всех `sizeof(S)` байтов поверх базовой части можно было бы затереть данные наследника. В примере `class D` отличается закрытым доступом к полям по умолчанию. Если поменять только ключевое слово и сохранить доступ через `public:`, фокус пропадёт.

А можно по `std::is_trivially_copyable_v<D>` предсказать вторую строчку? Нет. В современном C++ у `S` и `D` из примера этот признак истинен. Для разных вопросов есть отдельные свойства.

* `std::is_trivially_copyable_v<T>` — применимы ли [гарантии копирования представления](https://eel.is/c++draft/basic.types) между подходящими объектами одного типа. Базовые подобъекты из этой гарантии исключены.
* `std::is_standard_layout_v<T>` — выполняются ли ограничения на расположение членов, нужные, например, для переносимого использования `offsetof`.
* `std::is_trivial_v<T>` — проверка тривиальности в C++20. Для побайтовой копии обычно интересует первое свойство.

Старый `std::is_pod` устарел с C++20. Совпадение форматов двух компиляторов, порядок байтов и совместимость с конкретной C-структурой всё равно проверяем отдельно.

### alignas

Вопрос из аудитории (**1:13:07**). Если дать `char` выравнивание 8, займёт ли он все восемь байт?

```cpp
struct alignas(8) A { char a; int b; };
struct B { alignas(8) char a; int b; };
struct C { char a; alignas(8) int b; };
```

| Тип | Смещение `a` | Смещение `b` | `alignof` | `sizeof` |
|---|---:|---:|---:|---:|
| `A` | 0 | 4 | 8 | 8 |
| `B` | 0 | 4 | 8 | 8 |
| `C` | 0 | 8 | 8 | 16 |

У `B` выровняли **начало** поля `a`. Сам `char` по-прежнему занимает байт. У `b` осталось собственное требование 4. А вот в `C` мы действительно пропустили семь байт перед `b` и добавили ещё четыре в конце.

`alignas(64) char line[64];` даёт участок из 64 байт с началом на границе 64. Это удобно, если кэш-линия на нашей машине такого размера. Через `alignas` можно усилить естественное выравнивание. Ослабить его записью вроде `alignas(1) int x;` нельзя.

### А можно без padding?

```cpp
#pragma pack(push, 1)
struct Packed { int b; char c; };
#pragma pack(pop)

struct Ordinary { int b; char c; };
```

У Clang на рассматриваемых платформах пары `sizeof` и `alignof` получились `5, 1` и `8, 4`. `#pragma pack` — расширение компилятора. Через `push` сохранили предыдущую настройку и через `pop` вернули её, чтобы случайно не упаковать все структуры ниже.

Зачем это нужно (**1:21:01**)? Иногда формат задаёт кто-то другой. На слайдах есть два способа работы с заголовком BMP. Можно [прочитать поля по отдельности](https://github.com/nothings/stb/blob/a7d4c2175630e1ea5b6f8dd00ab96fed0b97b96d/stb_image.h#L5448-L5456) или [описать упакованную структуру](https://github.com/wine-mirror/wine/blob/840a939ee526137639665ff5f587224d6a36403f/include/wingdi.h#L1833-L1843). Во втором случае следим и за порядком байтов, и за выравниванием. У второго элемента массива `Packed` поле `b` вполне может оказаться по нечётному адресу.

**Object representation** — все `sizeof(T)` байтов, включая padding. **Value representation** — биты, участвующие в представлении значения (**1:24:00**). Поэтому два одинаковых по полям объекта могут различаться побайтно. Пример с `std::bit_cast` был на [семинаре 4](./seminar_4.md#куда-попадёт-padding).

## Placement new

На [лекции 3](./lection_3.md#куча) писали `new T(42)`. Сколько тут действий?

1. Функция выделения памяти `operator new` даёт место под объект.
2. В этом месте конструируется `T` с аргументом `42`.
3. Выражение `new T(42)` возвращает `T*`.

В обычном `delete p` сначала вызывается деструктор, потом функция освобождения памяти `operator delete`. Давайте теперь сами дадим адрес для второго шага.

```cpp
#include <cstddef>
#include <iostream>
#include <memory>
#include <new>

struct alignas(16) T {
    explicit T(std::size_t n) : data(new char[n]) {
        std::cout << "T\n";
    }
    T(const T&) = delete;
    T& operator=(const T&) = delete;
    ~T() {
        std::cout << "~T\n";
        delete[] data;
    }
    char* data;
};

int main() {
    alignas(T) std::byte buffer[100 * sizeof(T)];
    T* p = ::new (buffer) T(42);
    std::destroy_at(p);             // эквивалентно p->~T()
}
```

Сколько объектов `T` создали (**1:27:00**)? **Один**. Места хватило бы на сто. У `buffer` выравнивание задаём отдельно, потому что сам `std::byte` такого требования не предъявляет.

```text
локальный buffer  [ T { data } | свободное место ещё под 99 объектов ]
                         │
                         └──────▶ 42 байта в куче
```

При выходе из `main` закончится время хранения массива байтов. Кто вызовет `~T()`? В этом примере только мы. Уберём `destroy_at` — потеряем 42 байта в куче. Вызовем `delete p` — после деструктора попытаемся отдать локальный буфер функции освобождения динамической памяти. Это UB.

### А если сам буфер в куче?

Для типа с `alignas(64)` на обычное выравнивание выделенной памяти полагаться нельзя. Вариант второго опыта из записи (**1:32:02**) с явной парой функций выделения и освобождения.

```cpp
// T из прошлого примера, теперь с alignas(64)
void example() {
    constexpr auto align = std::align_val_t{alignof(T)};
    void* storage = ::operator new(sizeof(T), align);
    try {
        T* p = ::new (storage) T(42);
        std::destroy_at(p);
    } catch (...) {
        ::operator delete(storage, align);
        throw;
    }
    ::operator delete(storage, align);
}
```

Если `new char[n]` в конструкторе бросил исключение, `T` не достроился. Вызывать его деструктор нельзя. А вот `storage` уже получили, значит, память надо вернуть. В обычном коде эту обязанность удобно передать RAII-обёртке.

### Что мы перегрузили?

```cpp
#include <cstddef>
#include <cstdio>
#include <new>

struct S {
    static void* operator new(std::size_t n) {
        std::puts("allocate");
        return ::operator new(n);
    }
    S() { std::puts("S"); }
    ~S() { std::puts("~S"); }
    static void operator delete(void* p) noexcept {
        std::puts("free");
        ::operator delete(p);
    }
};

int main() {
    S* p = new S;
    delete p;
}
```

```text
allocate
S
~S
free
```

У функций выделения и освобождения в классе нет `this` даже без слова `static`. У первого вызова объекта пока нет, к последнему он уже разрушен. Внутри пишем `::operator new`, чтобы обратиться к глобальной функции. И если вызвать только `::operator new(sizeof(S))`, строчки `S` в выводе не появится.

В конце первой части (**1:44:05**) это и проверяли. Перегрузили функции работы с памятью. Конструктор и деструктор по-прежнему вызывают сами [выражения `new`](https://eel.is/c++draft/expr.new) и [`delete`](https://eel.is/c++draft/expr.delete). Что будет при замене глобальных функций и зачем передавать дополнительные параметры, посмотрим на [семинаре 7](./seminar_7.md#свой-operator-new).

## Наследование

После перерыва (**1:57:16**) вернёмся к игре со слайдов. Любой приз — игровой объект. У игрового объекта есть координаты. У приза дополнительно есть стоимость. Как передвинуть приз функцией, которая вообще ничего про призы не слышала?

```cpp
#include <cassert>

struct Point { int x, y; };
struct GameObject { Point position; };
struct Prize : public GameObject { int value; };

void move_right(GameObject& obj) {
    ++obj.position.x;
}

int main() {
    Prize p{{{42, 24}}, 100};
    GameObject& ref = p;
    GameObject* ptr = &p;
    GameObject copy = p;
    move_right(p);
    assert(p.position.x == 43 && p.value == 100);
    assert(ref.position.x == 43 && ptr->position.x == 43);
    assert(copy.position.x == 42);
}
```

```text
p     [ GameObject { position = {43, 24} } | value = 100 ]
         ↑                  ↑
         ref                ptr->position

copy  [ GameObject { position = {42, 24} } ]
```

Внутри `Prize` есть базовая часть, подобъект `GameObject`. Ссылка и указатель получили доступ к этой части уже существующего приза. Для публичной однозначной базы такое преобразование происходит неявно.

А вот в `GameObject copy = p` создали самостоятельный `GameObject`. Скопировалась только базовая часть. Это и есть **срезка** (object slicing). У `copy` нет `value`. Сам `p` при этом ни одного поля не потерял. Если принимать в `move_right` объект по значению, сдвинется только копия.

### Что видно наследнику?

У `struct B : A` наследование публичное, у `class B : A` приватное. По умолчанию доступ зависит от того, как объявлен наследник `B`. Базовый класс `A` к этому моменту должен быть полностью определён.

| Как получен `B` | `public` член `A` в `B` | `protected` член `A` в `B` | `private` член `A` в `B` | Можно ли в `main` написать `A& a = b` |
|---|---|---|---|---|
| `B : public A` | public | protected | напрямую недоступен | да |
| `B : protected A` | protected | protected | напрямую недоступен | нет |
| `B : private A` | private | private | напрямую недоступен | нет |

В двух последних строчках внутри метода самого `B` можно написать `A* p = this;`. А что, если добавить `struct C : public B`? При `protected` наследовании от `A` доступ у `C` сохранится. При `private` закроется уже на шаге `B`.

```cpp
class A {
protected:
    int n = 0;
    void reset() { n = 0; }
};

class B : public A {
public:
    using A::reset;

    void copy_from(const B& other) { n = other.n; }
    // void copy_from(const A& other) { n = other.n; } // ошибка
};
```

`using A::reset` вынесли в `public`. Снаружи теперь можно вызвать `b.reset()`, а напрямую менять `b.n` по-прежнему нельзя. В `copy_from` важен тип объекта, через который обращаемся к защищённому полю. У `B` нет права залезть в произвольный `A`. [Правило для protected](https://eel.is/c++draft/class.protected).

### Кто должен инициализировать position?

```cpp
struct Point { int x, y; };

struct GameObject {
    explicit GameObject(Point p) : position(p) {}
    Point position;
};

struct Prize : GameObject {
    Prize(Point p, int v) : GameObject(p), value(v) {}
    int value;
};
```

Вопрос со слайда (**2:15:15**). Почему нельзя написать `Prize(Point p) : position(p) {}`, хотя из тела конструктора поле видно? `position` принадлежит `GameObject`. До входа в тело конструктора `Prize` базовая часть уже должна быть сконструирована. Если вообще не упомянуть базу, понадобится `GameObject()`, а такого конструктора у нас нет.

Для обычного невиртуального наследования порядок такой.

1. Прямые базы в порядке перечисления при наследовании.
2. Поля в порядке объявления в классе.
3. Тело конструктора наследника.

Переставить вызовы в списке инициализации недостаточно, чтобы поменять порядок. При разрушении сначала выполняется тело деструктора наследника, затем уничтожаются поля и базы в обратном порядке.

А если у `A` четыре конструктора и `B` хочет использовать те же способы создания?

```cpp
struct A {
    explicit A(int) {}
    A(int, int) {}
};

struct B : A {
    using A::A;
    int extra = 42;
};

B first(1);
B second(1, 2);
```

Добавили `using A::A`. Теперь при выборе этих конструкторов соответствующие аргументы уходят базе. Новое поле `extra` получит свой инициализатор. Сама по себе запись `: A` такой набор конструкторов не предоставляет.

## Виртуальные методы

### Один объект, два ответа

```cpp
#include <iostream>

struct GameObject {
    void CalcShift() { std::cout << "base\n"; }
    void CalcShift(int) { std::cout << "step\n"; }
};

struct RoadSign : GameObject {
    void CalcShift() { std::cout << "sign\n"; }
};

int main() {
    RoadSign sign;
    GameObject& obj = sign;
    sign.CalcShift();            // sign
    obj.CalcShift();             // base
    // sign.CalcShift(2);        // ошибка поиска перегрузки
    sign.GameObject::CalcShift(2);
}
```

В `sign` и `obj` речь об одном знаке. Срезки нет. Как же так вышло? У невиртуального метода выбор зависит от **статического типа** выражения. В первом случае это `RoadSign`, во втором `GameObject`.

И почему не нашлась версия с `int`? Поиск имени остановился на `RoadSign::CalcShift`, который скрыл всё одноимённое семейство из базы. Если добавить `using GameObject::CalcShift;` в `RoadSign`, можно будет вызвать и `sign.CalcShift(2)`.

### А теперь положим знаки и машины в один вектор

В начале кадра надо пройти по игровым объектам и вызвать у каждого свою реализацию `CalcShift` (**2:17:00**). Какие конкретно объекты нам достанутся, заранее неизвестно.

```cpp
#include <iostream>
#include <memory>
#include <vector>

struct GameObject {
    virtual void CalcShift() { std::cout << "base "; }
    virtual ~GameObject() = default;
};

struct RoadSign : GameObject {
    void CalcShift() override {
        std::cout << "sign ";
        GameObject::CalcShift();
    }
};

struct Car : GameObject {
    void CalcShift() override final { std::cout << "car "; }
};

int main() {
    std::vector<std::unique_ptr<GameObject>> objects;
    objects.push_back(std::make_unique<RoadSign>());
    objects.push_back(std::make_unique<Car>());
    for (const auto& p : objects)
        p->CalcShift();
}
```

```text
sign base car
```

Статический тип `*p` в обоих случаях `GameObject`. Динамический тип первого объекта `RoadSign`, второго `Car`. Для виртуальной функции выбирается реализация по динамическому типу. Явное указание `GameObject::CalcShift()` отключает виртуальный вызов именно в этом месте. Если внутри `RoadSign` написать просто `CalcShift()`, снова попадём в метод знака.

* `virtual` в базе запускает этот механизм. У переопределения виртуальность сохраняется.
* `override` заставляет компилятор проверить, что мы действительно переопределяем метод. Попробуем добавить `const` только у `Car::CalcShift` и получим ошибку.
* `final` на методе запрещает следующее переопределение. На самом классе `final` запрещает от него наследоваться.

Зачем вектор указателей? В `std::vector<GameObject>` при добавлении `Car{}` получим отдельную базовую копию. `virtual` не сможет восстановить уже срезанную часть.

### Абстрактный класс

```cpp
struct VisibleObject {
    virtual void Render() = 0;
    virtual ~VisibleObject() = default;
};

void VisibleObject::Render() {
    // общая часть отрисовки
}

struct RoadSign : VisibleObject {
    void Render() override {
        VisibleObject::Render();
        // рисуем сам знак
    }
};
```

Запись `= 0` делает функцию чисто виртуальной. Пока хотя бы у одной виртуальной функции последнее переопределение чистое, класс абстрактный. Создать `VisibleObject v;` нельзя. Сослаться через `VisibleObject&` на уже созданный `RoadSign` можно.

Тогда почему на слайде у чисто виртуальной функции есть тело? Его разрешено определить вне класса и вызвать явно, как здесь. Обязанность переопределить метод, чтобы получить конкретный класс, остаётся. [Пример в Godbolt](https://godbolt.org/z/9jWG5ExGa).

### Как устроен вызов?

С **2:27:08** на доске разбирают один из способов реализации. Стандарт задаёт [поведение виртуальных функций](https://eel.is/c++draft/class.virtual). Конкретные таблицы и смещения уже зависят от ABI.

```text
первый RoadSign  [ vptr | поля ] ──┐
                                    ├──▶ таблица RoadSign ──▶ RoadSign::CalcShift
второй RoadSign  [ vptr | поля ] ──┘
           Car   [ vptr | поля ] ──────▶ таблица Car      ──▶ Car::CalcShift
```

У двух знаков свои поля, адрес таблицы у обоих один и тот же. В простом случае компилятор знает номер нужной функции в таблице. Читает `vptr` из объекта, по известному смещению берёт адрес функции и передаёт ей `this`. Искать строку `"CalcShift"` во время выполнения не нужно. Если конкретный тип известен, компилятор может сразу вызвать нужную функцию.

Проверим на последнем примере со слайдов. Здесь для короткого дампа оставим один виртуальный метод. Объект создаём как глобальную переменную, удалять его через указатель на базу не будем.

```cpp
struct Point { double x, y; };
struct GameObject {
    virtual void CalcShift() {}
    Point position;
};
struct Prize : GameObject {
    void CalcShift() override {}
    int val;
};
Prize p;
```

```sh
clang++ -std=c++20 -Xclang -fdump-record-layouts -Xclang -fdump-vtable-layouts -c prize.cpp
```

```text
 0  GameObject (primary base)
 0    vptr
 8    position.x
16    position.y
24  val
    sizeof=32, dsize=28, align=8

Vtable for 'Prize' (3 entries).
   0 | offset_to_top (0)
   1 | Prize RTTI
       -- (GameObject, 0) vtable address --
       -- (Prize, 0) vtable address --
   2 | void Prize::CalcShift()
```

Три записи на один метод? Первые две относятся к смещению до начала полного объекта и информации о типе. Указатель внутри объекта указывает на отмеченную в дампе позицию таблицы. От неё у `CalcShift` индекс ноль. С несколькими базами картинка может быть сложнее. [Разбор инструкций на семинаре](./seminar_6.md#классы-в-ассемблере).

## Зачем виртуальный деструктор?

```cpp
struct S { ~S() {} };
struct T : S { ~T() {} };

S* p = new T;
delete p;                 // UB
```

В записи (**2:36:04**) и на слайде при таком эксперименте увидели только `S::~S()`. Это возможное проявление ошибки. Рассчитывать на конкретный вывод при UB нельзя. Переход от `T*` к `S*` сохранил весь объект. Проблема появилась в `delete` через базу с невиртуальным деструктором.

```cpp
#include <iostream>

struct S {
    virtual ~S() { std::cout << "~S "; }
};
struct T : S {
    ~T() override { std::cout << "~T "; }
};

int main() {
    S* p = new T;
    delete p;               // ~T ~S
}
```

Деструктор `S` вручную из `~T` не вызываем, он и так выполнится. Наличие другого виртуального метода не делает деструктор виртуальным. И `std::unique_ptr<S>` со стандартным удалением в конце тоже вызовет `delete` через `S*`. Именно поэтому в примере с вектором мы сразу написали `virtual ~GameObject() = default;`.

Если по задумке удалять через базу вообще нельзя, можно сделать деструктор защищённым и невиртуальным. Тогда ошибку в `delete p` увидим при компиляции.

### Что выведет Render в конструкторе?

[Пример со слайдов](https://godbolt.org/z/xvYnK9Ye3). Перед запуском попробуем угадать четыре цифры.

```cpp
#include <iostream>

struct VisibleObject {
    VisibleObject() { Render(); }
    virtual ~VisibleObject() { Render(); }
    virtual void Render() { std::cout << 1; }
};

struct RoadSign : VisibleObject {
    RoadSign() { Render(); }
    ~RoadSign() override { Render(); }
    void Render() override { std::cout << 2; }
};

int main() {
    RoadSign sign;
}
```

Получится **1221**. В конструкторе базы часть `RoadSign` ещё не достроена. Из тела конструктора `RoadSign` и тела его деструктора попадаем в `RoadSign::Render`. Когда дошли до тела деструктора базы, производная часть уже разрушена. Для таких вызовов на строящемся или разрушающемся объекте действуют [отдельные правила](https://eel.is/c++draft/class.cdtor).

Проверка для себя. Что поменяется, если в конце `main` добавить `VisibleObject& v = sign; v.Render();`? Между созданием и разрушением появится ещё одна двойка. Объект уже целиком построен, вызов через ссылку виртуальный.
