# Семинар 10. Идеальная передача и умные указатели

[Лекция 10](./lection_10.md) · [Лекция 9](./lection_9.md) · [Слайды лекции 10](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-10/main.html) · [Семинар 9](./seminar_9.md) · 15.12.2026

[move](#кто-выбирает-копирование) · [forward](#как-передать-аргумент-дальше) · [decay](#что-сохранить-внутри) · [unique_ptr](#один-владелец) · [shared_ptr](#общий-блок-управления) · [weak_ptr](#почему-не-вызвался-ни-один-деструктор) · [Дорешка 10](#дорешка-10)

## Кто выбирает копирование?

На [прошлом семинаре](./seminar_9.md#зачем-две-версии-push) очередь принимала элемент двумя способами. Вспомним похожий пример с присваиванием векторов.

```cpp
using V = std::vector<int>;
V makeVector();

void example() {
    V a, b{10, 20, 30};
    a = b;
    a = makeVector();
    a = std::move(b);
}
```

| Правая часть | Категория | Какая перегрузка выбрана |
|---|---|---|
| `b` | lvalue | `operator=(const V&)` |
| `makeVector()` | prvalue | `operator=(V&&)` |
| `std::move(b)` | xvalue | `operator=(V&&)` |

В последней строке мы явно разрешили использовать содержимое `b`. А что даст `a = std::move(makeVector())`? Функция уже вернула rvalue. Выбралась бы та же перегрузка. Здесь `a` уже существует, поэтому речь о присваивании.

Когда **создаём** новый объект, лишний `move` может обойтись дороже. В `V a = makeVector();` результат можно строить непосредственно в `a`. В `V a = std::move(makeVector());` сначала материализуется временный объект, затем из xvalue создаётся `a`. [Эксперимент из семинара](https://godbolt.org/z/x5rMo47a7) и [сравнение трёх return](./lection_9.md#писать-ли-move-в-return).

### Зачем в move убирать ссылку?

Попробуем воспроизвести идею [`std::move`](https://eel.is/c++draft/forward). Сначала нужно принять и именованный объект, и временный. Для этого пригодится **forwarding reference**, она же универсальная ссылка.

```cpp
template<class T>
constexpr std::remove_reference_t<T>&& my_move(T&& x) noexcept {
    using U = std::remove_reference_t<T>;
    return static_cast<U&&>(x);
}
```

Нам встретились два похожих написания `V&&` и `T&&`. У `void take(V&&)` тип `V` уже известен. В `template<class T> void pass(T&& x)` компилятор выводит `T` по аргументу. Если дать ему lvalue типа `V`, параметр `T` сам окажется ссылкой `V&`.

Как тогда прочитать `T&&`? Применяем **свёртку ссылок** (reference collapsing).

| При подстановке получилось | Итог |
|---|---|
| `V& &` | `V&` |
| `V& &&` | `V&` |
| `V&& &` | `V&` |
| `V&& &&` | `V&&` |

Две rvalue-ссылки дают rvalue-ссылку. При наличии хотя бы одной lvalue-ссылки получаем lvalue-ссылку. Эти комбинации возникают при подстановке типов. Непосредственно писать объявление `int& && x` нельзя.

Для `my_move(b)` вывели `T = V&`. Если бы возвращали просто `T&&`, получили бы опять `V&`. Сняли исходную ссылку, добавили `&&` и получили `V&&`. Для `const V&` получится `const V&&`. Снимать константность никто не просил.

Обычно пишем `std::move(b)`. При `std::move<V>(b)` мы сами зафиксировали `T = V`, и к параметру `V&&` именованный `b` не привяжется. [Разбор реализации в C++ Insights](https://cppinsights.io/s/ade76107).

## Как передать аргумент дальше?

Пусть мы пишем обёртку над функцией. Хочется записать в лог факт вызова и передать аргумент так, чтобы вызвалась та же перегрузка, какую выбрали бы без обёртки.

```cpp
void pass(const V& arg) {
    V tmp(arg);
}
void pass(V&& arg) {
    V tmp(std::move(arg));
}
```

Пока один аргумент, две функции выглядят терпимо. А если аргументов три и каждый можно принять двумя способами? Уже восемь сочетаний. Давайте напишем одну функцию и выясним, какую информацию ей нужно сохранить.

```cpp
#include <cassert>
#include <utility>

int receive(int&)       { return 1; }
int receive(const int&) { return 2; }
int receive(int&&)      { return 3; }

template<class T>
int pass(T&& x) {
    return receive(std::forward<T>(x));
}

template<class T>
int outer(T&& x) {
    return pass(std::forward<T>(x));
}

int main() {
    int i = 42;
    const int c = 24;
    assert(outer(i) == 1);
    assert(outer(c) == 2);
    assert(outer(std::move(i)) == 3);
    assert(outer(10) == 3);
}
```

Во всех четырёх случаях **внутри** `outer` выражение `x` — lvalue. Сведения о том, что пришло снаружи, остались в выведенном `T`.

| Вызов | Выведенный `T` | Тип параметра `T&&` | Результат `std::forward<T>(x)` |
|---|---|---|---|
| `outer(i)` | `int&` | `int&` | lvalue |
| `outer(c)` | `const int&` | `const int&` | константное lvalue |
| `outer(std::move(i))` | `int` | `int&&` | xvalue |
| `outer(10)` | `int` | `int&&` | xvalue |

Почему в последней строке получился xvalue, хотя `10` — prvalue? При привязке к ссылке материализовали объект. Дальше передаём уже его. **Perfect forwarding** позволяет сохранить выбор между lvalue и rvalue, включая константность, но обратно в исходное нематериализованное вычисление объект не превращается.

Сравнить подстановки в Godbolt можно отдельно для [lvalue](https://godbolt.org/z/Pn5WGPq9o), [xvalue](https://godbolt.org/z/ET9YzojK8) и [prvalue](https://godbolt.org/z/adMT5ajaE).

### Что будет, если забыть один forward?

```cpp
template<class T>
int broken(T&& x) {
    return pass(x);
}
```

В `broken(10)` тип `T` вывели правильно. Но внутри позвали `pass(x)`. Для **следующей** функции это уже lvalue. Она выведет свой шаблонный параметр `int&` и вернёт 1. Если заменить `pass(x)` на `pass(std::move(x))`, сломаем другой случай. В `broken(i)` разрешим забрать содержимое объекта, который вызывающий код собирался использовать дальше.

Для именованного параметра суть `forward` умещается в одну строку.

```cpp
template<class T>
constexpr T&& forward_named(std::remove_reference_t<T>& x) noexcept {
    return static_cast<T&&>(x);
}
```

Здесь специально **сохранили** ссылку в `T` при вычислении результата. В параметре `std::remove_reference_t<T>` тип `T` из вызова не выводится, его подставляем из внешней функции. Поэтому `std::forward<T>(x)` пишется с явным аргументом шаблона. У стандартной функции есть [ещё одна перегрузка](https://cppinsights.io/s/e371a73b) для передачи rvalue-выражений.

Не всякое `&&` в шаблоне даёт такое поведение.

```cpp
template<class T> void a(T&& x);          // T выводится при вызове
template<class T> void b(const T&& x);    // rvalue-ссылка на const T

template<class T>
struct Queue {
    void push(T&& x);                     // T уже задан у Queue<T>
    template<class U> void put(U&& x);    // U выводится при вызове
};
```

В `Queue<std::string>` у `push` параметр уже известен, `std::string&&`. Ровно поэтому в [дорешке 9](./seminar_9.md#дорешка-9) внутри этой перегрузки нужен `std::move`. У `put` выбор остаётся за вызывающим кодом. [Правила вывода](https://eel.is/c++draft/temp.deduct.call).

## Что сохранить внутри?

Представим, что получили аргументы по универсальным ссылкам и хотим положить их в пару. Есть важное решение. Храним собственные значения или ссылки на чужие объекты?

```cpp
#include <cassert>
#include <functional>
#include <type_traits>
#include <utility>

void func(int) {}

int main() {
    const int n = 7;
    int x = 1;
    auto values = std::make_pair(n, "cpp");
    static_assert(std::is_same_v<decltype(values), std::pair<int, const char*>>);
    static_assert(std::is_same_v<std::decay_t<decltype(func)>, void(*)(int)>);
    static_assert(std::is_same_v<std::decay_t<int* const&>, int*>);
    static_assert(std::is_same_v<std::decay_t<const int*>, const int*>);

    auto refs = std::make_pair(std::ref(x), n);
    refs.first = 42;
    assert(x == 42);
}
```

[`std::decay_t`](https://en.cppreference.com/w/cpp/types/decay.html) даёт тип, похожий на результат передачи по значению. Убирает ссылку и внешние cv-квалификаторы, массив превращает в указатель на первый элемент, функцию в указатель на функцию. У `const int*` константен сам `int`, это свойство сохранилось.

Строковый литерал имеет тип массива, а в паре теперь `const char*`. Символы никто не скопировал. С литералом всё хорошо, он живёт всю программу. С локальным массивом, адрес которого вернули из функции, было бы плохо. Если нужны свои символы, положим в пару `std::string`.

У [`make_pair`](https://godbolt.org/z/4W4xTPc3d) есть дополнительный случай. `std::reference_wrapper<T>`, полученный через `std::ref`, разворачивается в `T&`. Поэтому присваивание `refs.first` изменило исходный `x`. [Ещё примеры с decay](https://godbolt.org/z/Gjscq6rPE).

## Один владелец

[Задача с деревом выражений](https://godbolt.org/z/xqW7TvhWf). У произведения два подвыражения. Если после упрощения оба стали числами, можно заменить всё произведение одним числом.

```cpp
Expression* left = first_->simplified(context);
Expression* right = second_->simplified(context);
```

Предположим, первая строка выделила новый объект. На второй вылетело исключение. До какого `delete left` мы дойдём? Ни до какого. А если `right` тоже успели создать, но при создании результата не хватило памяти? Тоже нужна уборка.

Договоримся, что `simplified` возвращает `std::unique_ptr<Expression>` и каждый узел произведения владеет своими детьми. У `Expression` есть [виртуальный деструктор](./lection_6.md#зачем-виртуальный-деструктор).

```cpp
std::unique_ptr<Expression> Mul::simplified(const Context& context) const {
    auto left = first_->simplified(context);
    auto right = second_->simplified(context);
    if (dynamic_cast<Val*>(left.get()) && dynamic_cast<Val*>(right.get()))
        return std::make_unique<Val>(left->eval() * right->eval());
    return std::make_unique<Mul>(std::move(left), std::move(right));
}
```

В первой ветке локальные владельцы освободят оба промежуточных результата. Во второй передадут их новому `Mul`. При исключении уже созданные локальные владельцы тоже уничтожатся при раскрутке стека. Это RAII.

### get, release и reset

```cpp
#include <cassert>
#include <memory>
#include <utility>

struct Item {
    static inline int alive = 0;
    Item() { ++alive; }
    ~Item() { --alive; }
};

int main() {
    auto a = std::make_unique<Item>();
    Item* raw = a.get();
    auto b = std::move(a);
    assert(!a && b.get() == raw && Item::alive == 1);

    Item* owned = b.release();
    assert(!b && Item::alive == 1);
    a.reset(owned);
    a.reset();
    assert(Item::alive == 0);
}
```

* `get()` возвращает адрес. Владение по-прежнему у умного указателя.
* `release()` отдаёт адрес и оставляет владельца пустым. Теперь за освобождение отвечает получатель.
* `reset(p)` заменяет управляемый объект и удаляет прежний. `reset()` оставляет указатель пустым.

Почему нельзя написать `a.reset(a.get())`? Старый объект будет удалён, в `a` останется его же адрес. На следующем удалении получим UB. По той же причине из одного сырого адреса нельзя независимо создать два владельца.

### Как устроена make_unique?

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <utility>

template<class T, class... Args>
std::unique_ptr<T> make_one(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

int main() {
    auto a = make_one<int>();
    auto b = make_one<std::string>(5, 'h');
    assert(*a == 0 && *b == "hhhhh");
}
```

`Args...` — набор типов. На месте `std::forward<Args>(args)...` для каждого аргумента получится собственное приведение. Без аргументов остаётся `new int()`, значение равно нулю. Со строкой вызвали конструктор из числа повторов и символа. Для массивов у стандартной [`make_unique`](https://en.cppreference.com/w/cpp/memory/unique_ptr/make_unique.html) есть отдельные правила.

В [примере с занятия](https://godbolt.org/z/Eczv99v5n) в одну функцию передавали два новых объекта. До C++17 вычисления аргументов могли перемежаться так, что первый `new` уже прошёл, его указатель ещё не попал к владельцу, а второй `new` бросил исключение. С C++17 инициализация одного параметра завершается до инициализации другого, хотя кто будет первым, всё ещё не задано. Вызов `std::make_unique<T>(...)` сразу выражает, у кого окажется объект.

Та же передача аргументов используется в `vector::emplace_back`. Для `std::vector<std::string> v` вызов `v.emplace_back(5, 'h')` строит строку из двух аргументов на месте элемента. Если у вектора закончилась вместимость, уже существующие элементы всё ещё могут переехать.

## Общий блок управления

У [`SharedBuffer` из семинара 5](./seminar_5.md#sharedbuffer) несколько владельцев видели один массив. У `shared_ptr<T>` ту же идею применили к произвольному объекту.

```text
a ──┐
    ├──▶ блок управления [ сильных = 2 | как уничтожить объект ] ──▶ объект T
b ──┘
```

Копируя указатель, приобретаем ещё одну долю владения. При перемещении передаём существующую. Проверим, в какой момент исчезнет последний владелец.

```cpp
#include <cassert>
#include <functional>
#include <memory>

int main() {
    std::function<int()> next;
    std::weak_ptr<int> observer;
    {
        auto n = std::make_shared<int>(10);
        observer = n;
        next = [n] { return ++*n; };
        assert(n.use_count() == 2);
    }
    assert(!observer.expired());
    assert(next() == 11);
    assert(next() == 12);
    next = {};
    assert(observer.expired());
}
```

Кто держит число после выхода из блока? Копия `shared_ptr` внутри лямбды. Когда очистили `std::function`, уничтожился и последний сильный указатель. Захват `[&n]` оставил бы ссылку на локальную переменную `n`, которой уже нет.

[`std::make_shared<T>`](https://eel.is/c++draft/util.smartptr.shared.create) обычно размещает объект и блок управления в одном выделении памяти. Сырые адреса при этом не годятся для поиска существующего счётчика. Если у нас уже есть `a` и нужен второй владелец, пишем `auto b = a;`. В `std::shared_ptr<T> b(a.get());` получатся два независимых блока, и каждый будет считать, что обязан удалить объект.

## Почему не вызвался ни один деструктор?

[Пример с циклом](https://godbolt.org/z/j3ThEh5ex). У родителя есть `shared_ptr` на ребёнка. У ребёнка такой же указатель на родителя.

| Действие | Сильные ссылки на родителя | Сильные ссылки на ребёнка |
|---|---:|---:|
| Создали две локальные переменные | 1 | 1 |
| `parent->child = child` | 1 | 2 |
| `child->parent = parent` | 2 | 2 |
| Исчезли обе локальные переменные | 1 | 1 |

Получился цикл. Чтобы уничтожить родителя, надо сначала разрушить указатель в ребёнке. Чтобы уничтожить ребёнка, надо сначала разрушить указатель в родителе.

Выберем, какая связь нужна только для навигации. Пусть родитель владеет ребёнком, а ребёнок может узнать, жив ли ещё родитель.

```cpp
#include <cassert>
#include <memory>

struct Node {
    std::shared_ptr<Node> child;
    std::weak_ptr<Node> parent;
};

int main() {
    auto parent = std::make_shared<Node>();
    auto child = std::make_shared<Node>();
    parent->child = child;
    child->parent = parent;
    assert(parent.use_count() == 1);

    {
        auto hold = child->parent.lock();
        parent.reset();
        assert(hold && !child->parent.expired());
    }
    assert(child->parent.expired());
    assert(!child->parent.lock());
    assert(child.use_count() == 1);
}
```

Почему сразу после `parent.reset()` родитель жив? Успешный [`lock()`](https://eel.is/c++draft/util.smartptr.weak.obs) вернул сильный указатель `hold`. Пока он в области видимости, можно обращаться к объекту. Когда `hold` исчез, родитель уничтожился и отпустил `child`. У ребёнка остался один внешний владелец.

```cpp
if (auto p = child->parent.lock()) {
    // в этом блоке p удерживает родителя
}
```

Проверка `expired()` сама по себе никого не удерживает. Если объект нужен для работы, сразу берём результат `lock()` и проверяем его.

## Дорешка 10

В `namespace cls10` пишем свои указатели. В `src/solution/unique_ptr.hpp` находится `unique_ptr`, в `src/solution/shared_ptr.hpp` — `shared_ptr` и `weak_ptr`. Сравним ожидаемые свойства.

| Операция | `unique_ptr` | `shared_ptr` | `weak_ptr` |
|---|---|---|---|
| Копирование | Запрещено | Ещё один владелец | Ещё один наблюдатель |
| Перемещение | Передать владение | Передать долю | Передать наблюдение |
| Доступ к объекту | `*p`, `p->`, `get()` | `*p`, `p->`, `get()` | Сначала `lock()` |
| `reset()` | Удалить управляемый объект | Отпустить долю | Перестать наблюдать |

В проверках типов ожидают `noexcept` для пустого конструктора и перемещающих операций. Из `nullptr` сильный указатель можно создать неявно, а из `T*` нужен явный конструктор. Для `if (p)` достаточно [`explicit operator bool() const`](./lection_6.md#хочу-if-c-а-получил-c--0).

### Как проверить идеальную передачу?

В тексте дорешки перечислены фабрики с нулём, одним и двумя аргументами. В тестах `perfect_forwarding` с тремя аргументами вызываются стандартные `std::make_unique` и `std::make_shared`. Свою реализацию стоит проверить отдельно. Вот тест, где по одному счётчику на каждое действие.

```cpp
#include <cassert>
#include <memory>
#include <utility>

struct Counted {
    static inline int copy = 0, move = 0;
    Counted() = default;
    Counted(const Counted&) { ++copy; }
    Counted(Counted&&) noexcept { ++move; }
};

struct Pair {
    Counted a, b;
    Pair(const Counted& x, Counted&& y) : a(x), b(std::move(y)) {}
};

int main() {
    Counted x;
    auto p = std::make_unique<Pair>(x, Counted{});
    assert(Counted::copy == 1 && Counted::move == 1);
}
```

Заменим `std::make_unique` на `cls10::make_unique`. Если забыли передать второй аргумент как rvalue, код не скомпилируется. Если лишний раз скопировали или переместили объект по дороге, заметим по счётчикам. Иногда проще сразу удалить нежелательные операции через `= delete` и получить ошибку в месте лишней копии.

### Два разных момента удаления

Для учебной однопоточной реализации удобно считать сильных владельцев и внешних слабых наблюдателей раздельно.

```text
shared = 2, weak = 1    объект жив, блок жив
shared = 1, weak = 1    объект жив, блок жив
shared = 0, weak = 1    объект уже уничтожен, блок ещё нужен для expired()
shared = 0, weak = 0    можно освободить блок
```

При `lock()` с нулём сильных ссылок возвращаем пустой указатель. При успехе надо присоединиться к существующему блоку и увеличить число владельцев. Создание нового блока из сырого адреса приведёт к повторному удалению. В стандартной библиотеке получение сильной ссылки через `lock` атомарно. Обычная проверка числа и последующий инкремент без синхронизации годятся только для нашего однопоточного разбора.

Подумайте, что произойдёт при исключении в `new ControlBlock`, когда сырой `T*` уже передали конструктору `shared_ptr`. Ответственность за него принял конструктор. Если блок создать не получилось, нельзя потерять объект. Удобно до успешного создания блока удерживать его временным уникальным владельцем.

### Как удалить объект неизвестного типа?

Дополнительная часть за 0,5 балла в `task_2_5_test.cpp`. Порядок объявлений в этом файле принципиален.

```cpp
struct DefinedLater;
cls10::shared_ptr<DefinedLater> make_object();

void use() {
    auto a = make_object();
    auto b = a;
}  // здесь полного определения DefinedLater ещё нет
```

У кода в `use` нет сведений о деструкторе `DefinedLater`. А в определении `make_object` ниже по файлу тип уже известен. В какой точке лучше запомнить, как удалять объект? Там, где получили указатель на объект полного типа и создаём блок управления.

```cpp
struct Control {
    void* object;
    void (*destroy)(void*);
};

template<class T>
Control remember(T* p) {
    return {p, [](void* raw) { delete static_cast<T*>(raw); }};
}
```

Фрагмент показывает только часть блока для изменяемого `T`. Удаление знает конкретный тип, а последнему владельцу достаточно вызвать `control->destroy(control->object)`. Это один из вариантов стирания типа.

Для пустого `shared_ptr<Foo>` с одним предварительным объявлением `Foo` создавать такое удаление не нужно. У `shared_ptr<void>` дополнительная сложность. Уже сама запись `T& operator*()` при подстановке `T = void` пытается образовать запрещённый `void&`. Можно отложить подстановку, сделав метод шаблонным с параметром `U = T` и ограничив его через `requires (!std::is_void_v<U>)`. Пустой указатель и `get()` при этом должны работать.

### Проверка на списке

В последнем тесте есть цепочка `123 → 456 → 789`. Указатели вперёд сильные, назад слабые. Сохраним `auto tail = list->forward->forward;`, затем выполним `list = nullptr;`. Сколько деструкторов сработает?

Два. У `123` исчез внешний владелец. Его разрушение отпустило `456`. У `789` ещё есть владелец `tail`, а `tail->backward.expired()` уже даёт `true`. Когда исчезнет `tail`, число вызовов деструкторов должно сравняться с числом созданных узлов.
