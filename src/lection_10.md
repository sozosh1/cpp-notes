# Лекция 10. Universal References. Perfect Forwarding.

[Слайды](https://htmlpreview.github.io/?https://github.com/cpp-practice/moderncpp-course-2627-public/blob/main/semester-01/lec-01-10/main.html) · [Семинар 9](./seminar_9.md) · [Семинар 10](./seminar_10.md) · 15.12.2026

[Летучка](#летучка) · [Универсальная ссылка](#что-выведется-вместо-t) · [Схлопывание](#ссылка-на-ссылку) · [move](#как-написан-stdmove) · [const T&&](#зачем-нужна-const-t) · [forward](#идеальная-передача) · [forward_like](#как-передать-поле) · [Конструктор](#кто-украл-копирование)

## Летучка

С **15:10** разбирают вопросы по трём предыдущим лекциям. Прежде чем писать свои `move` и `forward`, попробуем восстановить несколько ответов.

| Вопрос | Где искать причину |
|---|---|
| У `C*` и `B*` напечатались разные адреса. Почему `pc == pb`? | Для [сравнения](./lection_7.md#почему-адреса-разные-а-указатели-равны) сначала получили два `B*` |
| Как вернуться из общей виртуальной базы `A` в `D`? | Для полиморфной `A` возможен проверяемый [`dynamic_cast`](./lection_8.md#rtti-и-dynamic_cast) |
| Первая ветка ведёт к виртуальной базе `V2`, вторая к `V1`. Кто раньше? | При [обходе в глубину слева направо](./lection_8.md#кто-строит-общую-базу) первой встретили `V2` |
| Есть `g(double)` и `template<class T> g(T)`. Что вызывается для `42`? | У шаблона [точное совпадение](./lection_8.md#какая-перегрузка-победит), для обычной функции нужно преобразование |

### Сколько раз увеличится counter?

Вариант вопроса с **18:20**. Оба раза внутри `typeid` написан вызов функции.

```cpp
#include <cassert>
#include <typeinfo>

struct Base { virtual ~Base() = default; };
struct Derived : Base {};
int counter = 0;

Base* getPtr(Derived& d) {
    ++counter;
    return &d;
}

int main() {
    Derived d;
    assert(typeid(getPtr(d)) == typeid(Base*));
    assert(counter == 0);
    assert(typeid(*getPtr(d)) == typeid(Derived));
    assert(counter == 1);
}
```

В первом случае тип указателя известен без вызова. Во втором случае `*getPtr(d)` обозначает полиморфный объект. Чтобы выяснить его динамический тип, нужно [вычислить выражение](./lection_8.md#вызовется-ли-функция-внутри-typeid). Получили `Derived` и один вызов.

### Передали временный буфер. Почему он копируется?

Задача на **24:11**. Обе операции присваивания получают один и тот же объект.

```cpp
#include <iostream>
#include <utility>

struct Buffer {
    Buffer& operator=(const Buffer&) {
        std::cout << "copy ";
        return *this;
    }
    Buffer& operator=(Buffer&&) {
        std::cout << "move ";
        return *this;
    }
};

Buffer makeBuffer() { return Buffer{}; }

void process(Buffer&& b) {
    Buffer local;
    local = b;
    local = std::move(b);
}

int main() {
    process(makeBuffer());
}
```

Вывод **copy move**. Функция `makeBuffer` вернула объект по значению. В `process` параметр объявлен как `Buffer&&`. Но выражение `b` — [lvalue](./lection_9.md#какая-категория-у-имени-rvalue-ссылки). Для второго присваивания явно получили xvalue через `std::move`.

### А если функция возвращает ссылку?

```cpp
#include <iostream>
#include <utility>

void f(const int&) { std::cout << 1; }
void f(int&&)      { std::cout << 2; }

int&& pass(int&& x) { return std::move(x); }

int main() {
    int i = 10;
    int&& r = 20;
    f(i);
    f(r);
    f(pass(30));
}
```

Ответ на **27:04** — **112**. У `i` и `r` разные объявления, но оба выражения — lvalue. Вызов `pass(30)` возвращает `int&&`, поэтому само выражение вызова — xvalue. Объект со значением 30 жив до конца полного выражения, включая вызов `f`.

Заманчиво вынести последнюю строку в две.

```cpp
int&& saved = pass(30);
// f(saved);  // UB
```

Повторная привязка ссылки через результат функции [не продлевает жизнь временного объекта](./lection_9.md#а-если-сохранить-результат). У `int&& r = 20;` временный объект привязали напрямую. Разница между этими двумя записями станет важна, когда начнём возвращать ссылки из обёрток.

## Что выведется вместо T?

На **31:00** меняем одно условие. Раньше в `process(Buffer&&)` мы с самого начала знали тип параметра. Теперь хочется принять и переменную, и результат функции, причём запомнить, **как именно** передали аргумент.

```cpp
template<class T>
void f(T&& t) {}
```

На слайдах это называется *universal reference*. Термин в [стандарте](https://eel.is/c++draft/temp.deduct.call#def:forwarding_reference) — **forwarding reference**, передающая ссылка. Разведём три записи, которые постоянно встречаются вместе.

* `T` — параметр шаблона функции.
* `T&&` — объявленный тип параметра до подстановки.
* `t` — имя параметра. Внутри функции выражение `t` обозначает lvalue.

У обычного [вывода по значению](./lection_8.md#какая-перегрузка-победит) мы отбрасывали ссылку. Здесь есть специальное правило. Если при выводе для `T&&` передали lvalue типа `U`, в качестве `T` получим **`U&`**. Для rvalue типа `U` получим `U`.

Проверим на компиляторе. Вынесем `T` в результат в виде `std::type_identity<T>`. Эта обёртка сохранит тип, даже если он ссылочный.

```cpp
#include <type_traits>
#include <utility>

template<class T>
std::type_identity<T> deduce(T&&);

int main() {
    int i = 10;
    const int ci = 20;
    int&& r = 30;

    static_assert(std::is_same_v<decltype(deduce(10))::type, int>);
    static_assert(std::is_same_v<decltype(deduce(i))::type, int&>);
    static_assert(std::is_same_v<decltype(deduce(std::move(i)))::type, int>);
    static_assert(std::is_same_v<decltype(deduce(ci))::type, const int&>);
    static_assert(std::is_same_v<decltype(deduce(r))::type, int&>);
}
```

Определения `deduce` у нас вообще нет. Внутри `decltype` нужно определить тип вызова, выполнять вызов не приходится. [Пример в C++ Insights](https://cppinsights.io/s/e652eac4).

| Вызов | Категория аргумента | Вывели `T` | Получили параметр `T&&` |
|---|---|---|---|
| `f(10)` | prvalue | `int` | `int&&` |
| `f(i)` | lvalue | `int&` | `int&` |
| `f(std::move(i))` | xvalue | `int` | `int&&` |
| `f(ci)` | lvalue | `const int&` | `const int&` |
| `f(std::move(ci))` | xvalue | `const int` | `const int&&` |
| `f(r)` | lvalue | `int&` | `int&` |

Вызовы `f(10)` и `f(std::move(i))` попали в одну специализацию. По `T` здесь можно отличить lvalue от rvalue. Различие между prvalue и xvalue при таком выводе уже потеряли.

## Ссылка на ссылку

На **37:02** возникает странность. Для `f(i)` вывели `T = int&`. Если механически подставить в `T&&`, получим `int& &&`. Как это записать в коде?

```cpp
#include <type_traits>

using L = int&;
using R = int&&;

static_assert(std::is_same_v<L&,  int&>);
static_assert(std::is_same_v<L&&, int&>);
static_assert(std::is_same_v<R&,  int&>);
static_assert(std::is_same_v<R&&, int&&>);

int main() {
    int i = 42;
    L&& ref = i;
    ref = 7;
    return i != 7;
}
```

Напрямую объявить `int& && ref` нельзя. Если такие сочетания получаются через псевдонимы типов или подстановку шаблонных аргументов, срабатывает [схлопывание ссылок](https://eel.is/c++draft/dcl.ref) (*reference collapsing*).

| Подставили | `T&` | `T&&` |
|---|---|---|
| `T = U&` | `U&` | `U&` |
| `T = U&&` | `U&` | `U&&` |

Два амперсанда останутся только на пересечении `&&` и `&&`. В остальных трёх клетках получаем lvalue-ссылку. Вывод `T` и схлопывание — два разных шага. В примере с `L&&` вывода вообще не было.

### Найдите универсальную ссылку

На **38:22** в аудитории голосуют за каждую строку.

```cpp
#include <vector>

void f(int&&);                              // 1
template<class T> void g(T&&);              // 2
template<class T> void h(const T&&);        // 3
template<class T> void p(std::vector<T>&&); // 4

template<class T>
struct S {
    void first(T&&);                        // 5
    template<class U> void second(U&&);     // 6
};
```

Подходят **2 и 6**. Разберём на вызовах с переменной `int i = 0;`.

| Вызов | Что произошло |
|---|---|
| `f(i)` | Уже задано `int&&`. Привязать к `i` нельзя |
| `g(i)` | Вывели `T = int&`, получили `int&` |
| `h(i)` | В параметре написано `const T&&`. Специального правила для lvalue нет |
| `p(v)` для `std::vector<int> v` | Вывели тип элемента `int`. Сам параметр остался `std::vector<int>&&` |
| `s.first(i)` для `S<int> s` | Ещё при выборе класса зафиксировали `T = int`. Получили `first(int&&)` |
| `s.second(i)` | У метода свой параметр `U`, из `i` вывели `int&` |

На **42:17** уточняют, что `S<int&>` тоже можно создать. Тогда `first` примет `int&` в результате схлопывания. Это произойдёт при подстановке аргумента класса. У каждого вызова `second` свой вывод `U`.

А если написать `g<int>(i)`? Мы уже зафиксировали `T = int` и получили `int&&`, поэтому такой вызов не пройдёт. У `g<int&>(i)` всё получится. Специальное правило помогает именно при выводе типа из аргумента.

## Как написан std::move?

На **43:02** заглядываем внутрь знакомой функции. Давайте попробуем получить xvalue одним приведением.

```cpp
template<class T>
T&& attempt(T&& t) {
    return static_cast<T&&>(t);
}
```

Подставим `int i = 42; attempt(i);`. Вывели `T = int&`. К чему привели `t`? После схлопывания получили опять `int&`. А от `move(i)` хотели получить `int&&`. Нужно снять исходную ссылку **до** того, как припишем два амперсанда.

### Пишем remove_reference

В [лекции 8](./lection_8.md#специализация) мы уже выбирали частичную специализацию по форме типа. Теперь пригодятся сразу две.

```cpp
#include <type_traits>

template<class T>
struct RemoveReference { using type = T; };

template<class T>
struct RemoveReference<T&> { using type = T; };

template<class T>
struct RemoveReference<T&&> { using type = T; };

template<class T>
using Bare = typename RemoveReference<T>::type;

static_assert(std::is_same_v<Bare<int>, int>);
static_assert(std::is_same_v<Bare<int&>, int>);
static_assert(std::is_same_v<Bare<const int&&>, const int>);

int main() {}
```

В `RemoveReference<const int&>` подошла специализация `RemoveReference<T&>`. Сама ссылка уже учтена в образце, для `T` осталось `const int`. Через `::type` достали этот тип. Псевдоним `Bare<T>` в нашем примере играет роль `std::remove_reference_t<T>` из `<type_traits>`.

### Теперь добавим &&

```cpp
#include <cassert>
#include <type_traits>

template<class T>
constexpr std::remove_reference_t<T>&& my_move(T&& t) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(t);
}

struct Object { int value = 42; };

int main() {
    Object obj;
    const Object cobj;
    static_assert(std::is_same_v<decltype(my_move(obj)), Object&&>);
    static_assert(std::is_same_v<decltype(my_move(Object{})), Object&&>);
    static_assert(std::is_same_v<decltype(my_move(cobj)), const Object&&>);

    Object&& r = my_move(obj);
    assert(&r == &obj && obj.value == 42);
}
```

Где здесь код, который забрал данные? Мы всего лишь получили другой способ обратиться к `obj`. Адрес тот же, число на месте. Работа с ресурсами начнётся, если результат попадёт, например, в перемещающий конструктор. [Разбор в C++ Insights](https://cppinsights.io/s/ade76107).

Обратите внимание на `const Object&&` в третьей проверке. Сняли ссылку, сохранили `const`. Какая из двух перегрузок сможет его принять?

```cpp
#include <iostream>
#include <utility>

struct Object {
    Object() = default;
    Object(const Object&) { std::cout << "copy "; }
    Object(Object&&)      { std::cout << "move "; }
};

int main() {
    Object a;
    const Object b;
    Object x(std::move(a));
    Object y(std::move(b));
}
```

Напечатается **move copy**. Привязка `Object&&` к константному объекту отбросила бы `const`. Остаётся `const Object&`. Это частая причина неожиданного копирования при работе с константными объектами.

## Зачем нужна const T&&?

На **50:23** нашли интересное применение. Такая перегрузка может понадобиться, чтобы **запретить** вызов. Допустим, мы возвращаем ссылку на аргумент и боимся, что нам передадут временный объект.

```cpp
#include <cassert>
#include <functional>
#include <string>
#include <utility>

template<class T>
const T& view(const T& x) { return x; }

template<class T>
const T& view(const T&&) = delete;

int main() {
    std::string s = "hello";
    assert(&view(s) == &s);
    auto r = std::ref(s);
    r.get() += '!';
    assert(std::cref(s).get() == "hello!");
    assert(&std::as_const(s) == &s);

    // view(std::string{"temp"});
    // std::cref(std::string{"temp"});
    // std::as_const(std::string{"temp"});
}
```

Для временной строки подошла бы и `const T&`. Но при выборе между двумя этими привязками для rvalue предпочтительнее `const T&&`. Её объявили удалённой. Компилятор остановится на строке вызова. Без запрета клиент мог бы сохранить ссылку, которая повиснет в конце этой же строки.

У [`std::ref` и `std::cref`](https://eel.is/c++draft/refwrap.helpers) получаем копируемую обёртку над ссылкой. `.get()` возвращает саму ссылку. [`std::as_const`](https://eel.is/c++draft/utility.as.const) даёт константную lvalue-ссылку на исходный объект. Все эти операции требуют следить за временем жизни объекта.

## Идеальная передача

На **55:01** хотим написать обёртку над двумя перегрузками `processImpl`. Требование простое. Если заменить прямой вызов на вызов через обёртку, должна выбираться та же версия.

```cpp
#include <iostream>
#include <utility>

struct Object {};
int processImpl(const Object&) { return 1; }
int processImpl(Object&&)      { return 2; }

template<class T>
int by_name(T&& t) {
    return processImpl(t);
}

template<class T>
int always_move(T&& t) {
    return processImpl(std::move(t));
}

template<class T>
int process(T&& t) {
    return processImpl(std::forward<T>(t));
}

int main() {
    Object obj;
    std::cout << by_name(obj) << by_name(std::move(obj))
              << by_name(Object{}) << '\n';
    std::cout << always_move(obj) << always_move(std::move(obj))
              << always_move(Object{}) << '\n';
    std::cout << process(obj) << process(std::move(obj))
              << process(Object{}) << '\n';
}
```

```text
111
222
122
```

В этой задаче обе реализации только возвращают номер. Поэтому можно сколько угодно раз проделывать опыт с одним `obj`.

* `by_name` в каждом вызове передаёт дальше именованное `t`. Это всегда lvalue.
* `always_move` безусловно получает xvalue. Теперь даже для `obj` выбрана вторая перегрузка. А вызывающий код мог рассчитывать, что продолжит пользоваться его данными.
* `process` использует `T`, выведенный **до входа в обёртку**. При передаче `obj` сохранили lvalue. В двух остальных случаях передали xvalue. Для этих перегрузок получился тот же выбор, что при прямых вызовах.

### Попробуем сделать через if

На **57:46** из зала предлагают разобрать два случая вручную.

```cpp
template<class T>
int process(T&& t) {
    if constexpr (std::is_lvalue_reference_v<T>)
        return processImpl(t);
    else
        return processImpl(std::move(t));
}
```

Тип `T` уже известен при компиляции. Откуда взять условие, если хочется написать его самому?

```cpp
template<class T>
inline constexpr bool is_lref = false;

template<class T>
inline constexpr bool is_lref<T&> = true;

static_assert(is_lref<int&>);
static_assert(is_lref<const int&>);
static_assert(!is_lref<int>);
static_assert(!is_lref<int&&>);
```

Выбираем частичную специализацию по типу. Ни RTTI, ни проверка адресов не понадобились. Но мы уже написали в начале главы функцию, которая делает ровно нужное нам условное приведение. Посмотрим ещё раз на `attempt`.

### Почему нужно писать `forward<T>(t)`?

В `attempt` результат `static_cast<T&&>(t)` для lvalue остался lvalue. Как раз это и требуется от `forward`. Осталось разобраться, какой `T` использовать.

```cpp
template<class T>
constexpr T&& my_forward(std::remove_reference_t<T>& t) noexcept {
    return static_cast<T&&>(t);
}
```

На **1:04:04** разбирают, зачем снова появился `remove_reference_t`. В `move` ссылку убирали у **результата**. В `forward` — у **параметра**. Сравним две подстановки в вызове `my_forward<T>(t)`.

| Исходный аргумент | `T` снаружи | Параметр `my_forward` | Возвращаемый `T&&` |
|---|---|---|---|
| `obj` | `Object&` | `Object&` | `Object&` |
| `Object{}` | `Object` | `Object&` | `Object&&` |
| `std::move(obj)` | `Object` | `Object&` | `Object&&` |
| `const Object c;` и `process(c)` | `const Object&` | `const Object&` | `const Object&` |

В первых трёх строках внутрь `my_forward` пришёл один и тот же `Object&`. По нему невозможно узнать, как был вызван `process`. Чтобы не вывести тип заново из имени `t`, в параметре создан [невыводимый контекст](https://eel.is/c++draft/temp.deduct.type). Через `std::remove_reference_t<T>` компилятор не будет восстанавливать исходный `T`. Мы явно передаём его из внешнего шаблона.

```cpp
template<class T>
int process(T&& t) {
    // return processImpl(std::forward(t));  // нельзя вывести T
    return processImpl(std::forward<T>(t));
}
```

А если вместо `T` подставить `decltype((t))`? Внутренние скобки заставят посмотреть на категорию выражения `t`. Она lvalue при любом вызове. Снова получим первую строку `111`.

### Откуда у forward вторая перегрузка?

В обычном `process` мы передавали имя параметра. На **1:11:04** меняем задачу. Внутри обёртки есть ещё один вызов, и его результат может сам оказаться rvalue.

```cpp
#include <cassert>
#include <type_traits>
#include <utility>

template<class T>
constexpr T&& my_forward(std::remove_reference_t<T>& t) noexcept {
    return static_cast<T&&>(t);
}

template<class T>
constexpr T&& my_forward(std::remove_reference_t<T>&& t) noexcept {
    static_assert(!std::is_lvalue_reference_v<T>);
    return static_cast<T&&>(t);
}

struct Object {};
int take(const Object&) { return 1; }
int take(Object&&)      { return 2; }

Object getObj() { return {}; }

int main() {
    Object obj;
    assert(take(my_forward<Object&>(obj)) == 1);
    assert(take(my_forward<Object>(obj)) == 2);
    assert(take(my_forward<Object>(getObj())) == 2);
    // my_forward<Object&>(getObj());
}
```

В первых двух строках работала первая перегрузка. `getObj()` в третьей строке возвращает объект по значению. К обычной `Object&` такой аргумент не привязать, срабатывает вторая перегрузка.

Почему в ней нужен `static_assert`? При `T = Object&` выражение `static_cast<T&&>(t)` превратилось бы в `static_cast<Object&>(t)`. Внутри функции `t` имеет имя, такой cast сам по себе возможен. Но мы бы отдали наружу обычную изменяемую lvalue-ссылку на временный объект. [`std::forward`](https://eel.is/c++draft/forward) запрещает именно это направление. [Заготовка для тренировки](https://cppinsights.io/s/644498bd).

## Как передать поле?

На **1:15:01** ставим задачу посложнее. Функции `consume` нужен вектор из `w.data`. Для изменяемой обёртки хотим вызывать первую версию, для константной — вторую, для временной — третью.

```cpp
#include <cassert>
#include <utility>
#include <vector>

using V = std::vector<int>;

int consume(V&)       { return 1; }
int consume(const V&) { return 2; }
int consume(V&&)      { return 3; }

struct Owner { V data; };
struct View  { V& data; };

template<class T>
int forwardData(T&& w) {
    return consume(std::forward<T>(w).data);
}

int main() {
    Owner owner{{1, 2}};
    assert(forwardData(owner) == 1);
    assert(forwardData(std::as_const(owner)) == 2);
    assert(forwardData(std::move(owner)) == 3);

    V values{1, 2};
    View view{values};
    assert(forwardData(view) == 1);
    assert(forwardData(std::as_const(view)) == 1);
    assert(forwardData(std::move(view)) == 1);
}
```

Для `Owner` приём с **1:19:32** сработал. Сначала передали саму обёртку с нужной категорией, потом обратились к её полю.

```text
Owner&         →  data обозначает вектор внутри owner, lvalue
const Owner&   →  data обозначает константный вектор, lvalue
Owner&&        →  у xvalue типа Owner обращение к data даёт xvalue
```

А где потеряли `const` и `&&` во втором случае? У `View` поле — **ссылка**. Переход к константной обёртке не делает внешний `values` константным. Переход к временной обёртке не делает внешний `values` временным. По [правилам доступа к члену](https://eel.is/c++draft/expr.ref) выражение для такого ссылочного поля остаётся lvalue. Это тот же эффект, который видели [у указателя внутри класса](./lection_5.md#что-защищает-const).

### std::forward_like в C++23

Задача на слайде 24 относится именно к полю-ссылке. По условию **хотим** перенести на внешний вектор свойства обёртки. У `std::forward<T>(w.data)` сразу проблема с типом. Параметр `T` описывает `View`, а передаём мы вектор. `std::forward<decltype(w.data)>` тоже не поможет. Объявленный тип этого поля всегда `V&`.

С **1:21:34** используем [`std::forward_like`](https://en.cppreference.com/w/cpp/utility/forward_like.html). Для следующего примера нужен `-std=c++23`.

```cpp
// C++23
#include <cassert>
#include <type_traits>
#include <utility>
#include <vector>

using V = std::vector<int>;
struct Wrapper { V& data; };

int consume(V&)       { return 1; }
int consume(const V&) { return 2; }
int consume(V&&)      { return 3; }

template<class T>
int forwardData(T&& w) {
    return consume(std::forward_like<T>(w.data));
}

int main() {
    V v;
    Wrapper w{v};
    const Wrapper& cw = w;
    assert(forwardData(w) == 1);
    assert(forwardData(cw) == 2);
    assert(forwardData(std::move(w)) == 3);
    assert(forwardData(std::move(cw)) == 2);

    static_assert(std::is_same_v<
        decltype(std::forward_like<const Wrapper&&>(v)), const V&&>);
}
```

| Передали | Тип результата `decltype(std::forward_like<T>(w.data))` | Номер |
|---|---|---|
| `w` | `V&` | 1 |
| `cw` | `const V&` | 2 |
| `std::move(w)` | `V&&` | 3 |
| `std::move(cw)` | `const V&&` | 2 |

Почему в конце снова 2? Для `const V&&` нет отдельной перегрузки. Убрать `const` и передать его в `V&&` нельзя. Осталась `const V&`. При этом `forward_like` не снимает уже имеющуюся константность самого аргумента.

Прежде чем делать так в настоящем классе, стоит спросить, даёт ли временная обёртка право забрать содержимое **чужого** вектора. Если написать `forwardData(Wrapper{v})`, обёртка исчезнет сразу, а переменная `v` останется у вызывающего кода. Для невладеющего представления часто правильно сохранить обычную ссылку.

## Кто украл копирование?

На **1:24:06** возвращаемся к [задаче про шаблонный конструктор](./lection_8.md#какой-конструктор-вызовется). Тогда параметр был `const P&` и обычный конструктор копирования выигрывал. Заменим параметр на `T&&`.

```cpp
#include <string>
#include <utility>

class Person {
public:
    template<class T>
    explicit Person(T&& name) : name_(std::forward<T>(name)) {}

    Person(const Person&) = default;

private:
    std::string name_;
};

int main() {
    Person p1("Alice");
    // Person p2(p1);
    const Person cp1("Bob");
    Person p3(cp1);
}
```

Включим `Person p2(p1);`. Почему теперь в ошибке компиляции фигурирует конструктор `std::basic_string`? Мы же пытаемся скопировать человека.

| Кандидат для `p2(p1)` | Тип параметра после подстановки |
|---|---|
| `Person(const Person&)` | `const Person&` |
| `template<class T> Person(T&&)` | `T = Person&`, значит `Person&` |

Для неконстантного `p1` вторая привязка лучше. Компилятор выбирает шаблон, затем инстанцирует его тело. А там получилось примерно `std::string name_(p1)`. Строка не умеет строиться из `Person&`. Возвращаться к предыдущему кандидату компилятор уже не будет.

С `cp1` оба кандидата получили бы `const Person&`. При равном качестве привязки побеждает нешаблонная версия. И ещё одна тонкость. `explicit` не мешает вызову через прямую инициализацию `Person p2(p1)`.

### Два способа разделить вызовы

**Ограничение на аргумент.** На **1:27:36** упоминают `requires`. Раз конструктор передаёт аргумент в строку, можно прямо проверить, получится ли такую строку построить. Начиная с C++20 эта проверка участвует в выборе кандидатов.

```cpp
#include <cassert>
#include <concepts>
#include <string>
#include <utility>

struct Person {
    std::string name;

    template<class T>
        requires std::constructible_from<std::string, T&&>
    explicit Person(T&& s) : name(std::forward<T>(s)) {}

    Person(const Person&) = default;
};

int main() {
    Person alice("Alice");
    Person copy(alice);
    assert(copy.name == "Alice");
}
```

Для `T = Person&` ограничение ложно, шаблон отбрасывается вовремя. Если требуется исключить именно свой тип, можно записать `requires (!std::same_as<std::remove_cvref_t<T>, Person>)`.

**Отдельный тег.** На **1:28:40** вспоминают `std::optional`. Можно отличать конструирование внутреннего объекта по дополнительному аргументу `std::in_place`.

```cpp
#include <cassert>
#include <string>
#include <utility>

struct Person {
    std::string name;

    template<class T>
    Person(std::in_place_t, T&& s) : name(std::forward<T>(s)) {}
};

int main() {
    Person alice(std::in_place, "Alice");
    Person copy(alice);
    assert(copy.name == "Alice");
}
```

У шаблонного конструктора теперь два параметра. При `Person copy(alice)` он вообще не подходит по числу аргументов. А если для имени нужны несколько аргументов, например длина и символ, на [лекции 11](./lection_11.md#сколько-конструкторов-нужно-wrapper) научимся передавать их все сразу.

## Что выбрать в своём коде?

| Что хотим сделать | Запись |
|---|---|
| Передать именованный `Object&& x` дальше как rvalue | `std::move(x)` |
| Сохранить способ передачи аргумента в `template<class T> f(T&& x)` | `std::forward<T>(x)` |
| Обратиться к обычному полю переданного объекта | `std::forward<T>(x).field` |
| Применить свойства одного типа к другому выражению | `std::forward_like<T>(expr)` с C++23 |
| Вернуть локальный объект по значению | Обычно `return x;`, чтобы [оставить возможность NRVO](./lection_9.md#писать-ли-move-в-return) |

На **1:30:42** обсуждают повторное использование объекта. Само приведение в `move` или `forward` не меняет ни одного поля. Важно, что сделал получатель. Если он действительно переместил данные, для объектов стандартной библиотеки обычно действует правило [valid but unspecified](https://eel.is/c++draft/lib.types.movedfrom). Можно присвоить новое значение, уничтожить объект или вызвать операцию, чьи предусловия выполнены. Например, у перемещённого вектора можно спросить `empty()`, а перед `front()` нужно проверить, что вектор непуст.

В записи дальше идут [семинар 9](./seminar_9.md#почему-builder-копирует-строку) с категориями значений и [семинар 10](./seminar_10.md#как-передать-аргумент-дальше) с практикой передачи аргументов и владения ресурсами.
