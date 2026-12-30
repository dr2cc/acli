В **Go** нет классов и классического наследования, поэтому принципы SOLID здесь работают иначе, чем в Java или C#. Вместо иерархии классов Go опирается на **структуры, композицию, пакеты и неявные интерфейсы** (утиную/структурную типизацию).

На самом деле идиоматичный Go практически подталкивает к SOLID «из коробки». Вот как каждый принцип можно проиллюстрировать на Go.

---

## Srp — Single Responsibility Principle (Принцип единственной ответственности)

> **Формулировка:** *У модуля (класса) должна быть одна и только одна причина для изменения.* (В более поздней трактовке Мартина: **модуль должен отвечать** *перед одним и только **одним** актором — **группой пользователей** или **заказчиков***).

* **Частое заблуждение:** многие думают, что принцип означает «класс или функция должны делать только одно действие». На самом деле это принцип про функции (clean code), а не про SOLID.
* **Суть на практике:** не смешивайте в одном классе логику, нужную разным отделам или подсистемам.
* **Пример:** класс (в случае GO- структура или пакет) `Employee` (Сотрудник) с методами `calculatePay()` (нужен бухгалтерии), `reportHours()` (нужен отделу кадров) и `saveToDatabase()` (нужен программистам/администраторам).
  Если **бухгалтерия** (пользователь/ заказчик) изменит правила расчёта зарплаты, вы рискуете случайно сломать код сохранения в базу или отчёт для HR. Эти зоны ответственности нужно разнести по разным классам.

**Одна структура (** в GO- **и один пакет) должна отвечать за одну зону ответственности (один актор изменений—** ***группа пользователей** или ****заказчиков******).***

**Плохо:** структура (или пакет) смешивает бизнес-логику, работу с БД и форматирование отчёта.

```go
type Employee struct {
	Name   string
	Salary float64
}

func (e Employee) calculatePay() float64 { return e.Salary * 0.1 }
func (e Employee) saveToDatabase() error   { /* SQL-запрос */ return nil }
func (e Employee) reportHours() string      { /* строка */ return "" }
```

**Хорошо:** разделяем ответственности по разным структурам (а в крупных проектах — по разным пакетам: `domain`, `storage`, `report`).

```go
// Бизнес-сущность и её правила
type Employee struct {
	Name   string
	Salary float64
}

func (e Employee) calculatePay() float64 { return e.Salary * 0.1 }

// Отдельная ответственность — хранение
type EmployeeRepo struct{ /* *sql.DB */ }

func (r *EmployeeRepo) Save(e Employee) error { return nil }

// Отдельная ответственность — кадровые данные
type EmployeeHR struct{}

func (f EmployeeHR) reportHours(e Employee) string { return "" }
```

---

## Ocp — Open-Closed Principle (Принцип открытости/закрытости)

> **Формулировка:** *Программные сущности (модули, функции) должны быть открыты для расширения, но закрыты для модификации.*

Поскольку в Go нет наследования, расширение поведения делается через **интерфейсы (polymorphism)** и **встраивание структур (embedding)**.

**Плохо:** для каждого нового способа оплаты приходится менять код самой функции `ProcessOrder`.

```go
func ProcessOrder(amount float64, method string) error {
	switch method {
	case "card":
		// логика оплаты картой
	case "crypto":
		// логика оплаты криптой
	}
	return nil
}
```

**Хорошо:** выносим поведение в интерфейс. Функция `ProcessOrder` закрыта для модификации, но открыта для любых новых способов оплаты.

```go
type PaymentMethod interface {
	Pay(amount float64) error
}

type CardPayment struct{}

func (c CardPayment) Pay(amount float64) error {
	fmt.Println("Оплата картой:", amount)
	return nil
}

type CryptoPayment struct{}

func (c CryptoPayment) Pay(amount float64) error {
	fmt.Println("Оплата криптой:", amount)
	return nil
}

// Код функции больше не нужно менять при появлении ApplePay или SBP
func ProcessOrder(amount float64, pm PaymentMethod) error {
	return pm.Pay(amount)
}
```

Теперь добавляем **встраивание структур**, чтобы расширить поведение, не меняя уже написанный код `CardPayment` и `ProcessOrder`.

**Встраивание структур (struct embedding)** в Go — это механизм композиции, когда одна структура помещается внутрь другой **без указания имени поля** (анонимное поле). Это позволяет переиспользовать поля и методы без классического наследования.

### Базовый пример embedding: «поднятие» полей и методов структур (выносим общую логику для разных способов оплаты).

Когда мы встраиваем структуру `ReceiptPrinter` в `CardPayment`, её поля и методы **продвигаются (promoted)** на уровень `CardPayment` и к ним можно будет обращаться напрямую.

Если и `CardPayment`, и `CryptoPayment` нужна общая функциональность (например, валюта и генерация чека), можно встроить общую структуру в обе реализации:

```go
type ReceiptPrinter struct {
	Currency string
}

func (r ReceiptPrinter) PrintReceipt(amount float64) {
	fmt.Printf("Чек на сумму %.2f %s\n", amount, r.Currency)
}

func (r ReceiptPrinter) PrintReceipt(amount float64) {
	// Когда мы вызовем c.PrintReceipt(amount) (из Pay()) , то r — по-прежнему будет ReceiptPrinter, а НЕ CardPayment!
	fmt.Printf("Чек на сумму %.2f %s\n", amount, r.Currency)
}

type CardPayment struct {
	ReceiptPrinter // встраиваем общий функционал
}

func (c CardPayment) Pay(amount float64) error {
	fmt.Println("Оплата картой:", amount)
	c.PrintReceipt(amount) // метод доступен напрямую благодаря встраиванию (method promotion)
	return nil
}
```

В строке `c.PrintReceipt(amount)` используется **продвижение метода (method promotion)**:

* Метод `PrintReceipt` объявлен только для типа `ReceiptPrinter`.
* Но поскольку `ReceiptPrinter` встроен в `CardPayment` анонимно, Go «поднимает» этот метод на уровень `CardPayment`.
* Благодаря этому мы пишем коротко `c.PrintReceipt(amount)` вместо полного пути `c.ReceiptPrinter.PrintReceipt(amount)`.

Два важных нюанса, которые здесь происходят под капотом:

1. **Что делает компилятор:** вызов `c.PrintReceipt(amount)` Go просто автоматически преобразует в `c.ReceiptPrinter.PrintReceipt(amount)` — получателем (`receiver`) внутри метода по-прежнему остаётся `ReceiptPrinter`.
2. **Метод продвигается и наружу:** вызывать `PrintReceipt` (и читать поле `Currency`) напрямую можно не только внутри метода `Pay`, но и из любого места, где используется `CardPayment`:

   ```go
   card := CardPayment{
   	ReceiptPrinter: ReceiptPrinter{Currency: "EUR"},
   }
   fmt.Println(card.Currency) // тоже работает (продвижение поля)
   card.PrintReceipt(50)      // и метод доступен снаружи напрямую
   ```

   *(Если не желательно, чтобы `PrintReceipt` и `Currency` стали частью публичного API структуры `CardPayment`, тогда `ReceiptPrinter` нужно делать обычным именованным полем, например `printer ReceiptPrinter`, а не встраивать).*

---

## Lsp — Liskov Substitution Principle (Принцип подстановки Лисков)

Принцип Лисков в GO означает: **любая структура, реализующая интерфейс, должна соблюдать не только его сигнатуру, но и контакт** (разделение ответственности (в рамках ожидаемого поведения) между клиентом и поставщиком), **без заглушек, хитрых проверок** и внезапных исключений.

Здесь "***подстановка***" состоит в возможности добавления (или замены) в код новой структуры реализующей данный интерфейс.

**Плохо:** формально структура реализует интерфейс, но ломает ожидания вызывающего кода (возвращает заглушку «не поддерживается» или паникует).

```go
type Storage interface {
	Read(id string) (string, error)
	Write(id, data string) error
}

type ReadOnlyCache struct{}

func (c ReadOnlyCache) Read(id string) (string, error) {
	return "cached data", nil
}

// Нарушение LSP: компилятор пропустит, но контракт Storage сломан
func (c ReadOnlyCache) Write(id, data string) error {
	return errors.New("not supported") // или panic("cannot write")
}

// Эта функция ожидает любой Storage и упадёт, если ей подсунуть ReadOnlyCache
func SaveBackup(s Storage) error {
	return s.Write("backup", "payload")
}
```

В стандартной библиотеке Go отличный пример LSP — интерфейс `io.Reader`. Любой код ожидает, что если `Read` вернул `0, io.EOF`, то данные закончились, а не что реализация начнёт паниковать или менять переданный срез за пределами прочитанных байт.

---

## Isp — Interface Segregation Principle (Принцип разделения интерфейсов)

> **Формулировка:** *Клиенты не должны зависеть от методов, которые они не используют.* (Много узкоспециализированных интерфейсов лучше, чем один универсальный «толстый» интерфейс).

Go — буквально эталонный язык для этого принципа. В Go действует правило Роба Пайка: *«Чем больше интерфейс, тем слабее абстракция»*, а также правило **объявлять интерфейсы на стороне потребителя** (там, где они используются), а не там, где реализуются.

**Плохо:** один «толстый» интерфейс, который вынуждает потребителей зависеть от лишних методов (и провоцирует нарушение L(iskov)SP, как в примере выше).

```go
type Storage interface {
	Read(id string) (string, error)
	Write(id, data string) error
	Delete(id string) error
}
```

**Хорошо:** маленькие интерфейсы из 1–2 методов (как `io.Reader`, `io.Writer`, `io.Closer` в стандартной библиотеке).

```go
type Reader interface {
	Read(id string) (string, error)
}

type Writer interface {
	Write(id, data string) error
}

// Если функции нужно только чтение, она требует только Reader.
// Теперь сюда безопасно передать и ReadOnlyCache, и полноценную БД.
func PrintItem(r Reader, id string) error {
	data, err := r.Read(id)
	if err != nil {
		return err
	}
	fmt.Println(data)
	return nil
}
```

А если кому-то вдруг понадобятся оба метода, интерфейсы легко комбинируются:

```go
type ReadWriter interface {
	Reader
	Writer
}
```

---

## Dip — Dependency Inversion Principle (Принцип обратной зависимости)

букв. Обратного направления зависимостей. "Нижние" модули зависят от того как работа с ними реализована в верхних модулях.

> **Формулировка:**
>
> 1. **Модули верхних уровней (бизнес-логика) не должны зависеть от модулей нижних уровней (детали реализации).**
>    *Отсюда вытекает определение интерфейсов на верхнем уровне (где они используются). Это уменьшение зависимости верхнего уровня.
>    **Оба** эти типа **должны** зависеть от **абстракций** (контрактов (?!) 📍Уточнить у Мартина!).*
> 2. **Абстракции не должны зависеть от деталей***.* **Детали должны зависеть от абстракций***.*

Благодаря **неявной реализации интерфейсов** (в Go не нужно писать `implements`) принцип DIP реализуется максимально чисто: пакет нижнего уровня (БД) вообще не знает о пакете верхнего уровня (бизнес-логике) и даже не импортирует его.

**Хорошо:** пакет бизнес-логики сам описывает, какой интерфейс ему нужен, а конкретная БД просто имеет нужный метод.

```go
// 1. Пакет service (верхний уровень / бизнес-логика)
package service

// Потребитель сам определяет абстракцию, от которой зависит
type OrderSaver interface {
	Save(orderID string) error
}

type OrderService struct {
	saver OrderSaver // зависимость от интерфейса, а не от Postgres!
}

func NewOrderService(s OrderSaver) *OrderService {
	return &OrderService{saver: s}
}

func (s *OrderService) Create(orderID string) error {
	// бизнес-проверки...
	return s.saver.Save(orderID)
}
```

```go
// 2. Пакет postgres (нижний уровень / детали)
package postgres

// Обратите внимание: здесь НЕТ импорта пакета service!
type PostgresRepo struct { /* *sql.DB */ }

func (r *PostgresRepo) Save(orderID string) error {
	// INSERT INTO orders ...
	return nil
}
```

```go
// 3. Пакет main (точка сборки зависимостей)
package main

import (
	"app/postgres"
	"app/service"
)

func main() {
	repo := &postgres.PostgresRepo{}
	// PostgresRepo автоматически удовлетворяет интерфейсу service.OrderSaver
	srv := service.NewOrderService(repo)
	_ = srv.Create("order-42")
}
```

В тестах вместо `PostgresRepo` вы точно так же подставляете легкий `MockSaver` с одним методом `Save` — и бизнес-логика тестируется без поднятия базы данных.

---

## Три SOLID Go-поговорки:

#### 1. **«Accept interfaces, return structs»** (*Принимай интерфейсы, возвращай структуры*) — даёт **OCP** и **DIP**.

#### 2. **«The bigger the interface, the weaker the abstraction»** (*Чем больше интерфейс, тем слабее абстракция*) — даёт **ISP** и защищает **LSP**.

#### 3. **«Define interfaces where they are used, not where they are implemented»** (*Определяй интерфейс там, где он используется, а не там, где реализуется*) — убирает прямую зависимость (жёсткую сцепку, развязывает- decouples, loose coupling) между пакетами в духе **DIP** и **SRP**.
