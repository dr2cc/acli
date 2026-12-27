**Встраивание структур (struct embedding)** в Go — это механизм композиции, когда одна структура помещается внутрь другой **без указания имени поля** (анонимное поле).

Это позволяет переиспользовать поля и методы без классического наследования. Давайте разберём все возможности и важные подводные камни на примерах.

---

### 1. Базовый пример: «поднятие» полей и методов
Когда вы встраиваете структуру `Address` в `User`, её поля и методы **продвигаются (promoted)** на уровень `User` — к ним можно обращаться напрямую.

```go
package main

import "fmt"

type Address struct {
	City    string
	Country string
}

func (a Address) FullAddress() string {
	return a.City + ", " + a.Country
}

type User struct {
	Name    string
	Address // встраивание (нет имени поля, только тип!)
}

func main() {
	u := User{
		Name: "Алиса",
		Address: Address{
			City:    "Амстердам",
			Country: "Нидерланды",
		},
	}

	// Поля и методы Address доступны прямо через u:
	fmt.Println(u.Name)          // Алиса
	fmt.Println(u.City)          // Амстердам (вместо u.Address.City)
	fmt.Println(u.FullAddress()) // Амстердам, Нидерланды

	// Но явный путь через имя встроенного типа тоже работает:
	fmt.Println(u.Address.City) // Амстердам
}
```
> При инициализации литералом (`User{...}`) имя поля совпадает с именем встроенного типа: `Address: Address{...}`.

---

### 2. Перекрытие методов (Shadowing)
Внешняя структура может объявить метод или поле с тем же именем, что и у встроенной. При этом метод внешней структуры просто «заслоняет» внутренний, но не уничтожает его.

```go
type Logger struct{}

func (l Logger) Log(msg string) {
	fmt.Println("[LOG]:", msg)
}

type Service struct {
	Logger
	Name string
}

// Перекрываем метод Log для Service
func (s Service) Log(msg string) {
	fmt.Printf("[%s]: %s\n", s.Name, msg)
}

func main() {
	s := Service{Name: "Auth"}

	s.Log("старт")        // [Auth]: старт (вызвался метод Service)
	s.Logger.Log("старт") // [LOG]: старт (вызвался метод Logger)
}
```

---

### 3. Встраивание и интерфейсы (паттерн «Декоратор»)
Если встроенный тип реализует какой-то интерфейс, то и внешняя структура **автоматически** начинает удовлетворять этому интерфейсу (потому что методы «поднялись»).

Более того, в Go можно встраивать **сам интерфейс** прямо в структуру! Это идеальный способ сделать обёртку-декоратор (и приём, часто используемый в тестах для моков):

```go
type Notifier interface {
	Send(msg string) error
	Ping() error
}

type EmailNotifier struct{}

func (e EmailNotifier) Send(msg string) error {
	fmt.Println("Email:", msg)
	return nil
}
func (e EmailNotifier) Ping() error { return nil }

// Встраиваем интерфейс Notifier!
// LoggingNotifier автоматически получает оба метода (Send и Ping).
type LoggingNotifier struct {
	Notifier
}

// Перекрываем только Send, а Ping остаётся как есть
func (l LoggingNotifier) Send(msg string) error {
	fmt.Println("Логируем перед отправкой...")
	return l.Notifier.Send(msg)
}

func Notify(n Notifier) {
	_ = n.Send("Заказ оформлен")
}

func main() {
	email := EmailNotifier{}
	decorated := LoggingNotifier{Notifier: email}

	Notify(decorated) // LoggingNotifier подходит там, где ждут Notifier
}
```

---

### 4. Главный подвох: встраивание — это НЕ наследование!
Разработчики из Java/C++/Python часто обжигаются на двух вещах:

#### А. У продвинутых методов получатель (receiver) остаётся прежним
Внутри метода `Base` ничего не знает о существовании `Child`, поэтому виртуального вызова (полиморфизма, как в ООП) нет:

```go
type Base struct{}

func (b Base) WhoAmI() string { return "Base" }
func (b Base) Greet() {
	// Здесь b — это всегда Base, даже если метод вызвали через Child!
	fmt.Println("Привет, я", b.WhoAmI())
}

type Child struct {
	Base
}

func (c Child) WhoAmI() string { return "Child" }

func main() {
	c := Child{}
	fmt.Println(c.WhoAmI()) // Child
	c.Greet()               // Выведет: "Привет, я Base" (а не Child!)
}
```

#### Б. `Child` нельзя передать туда, где ждут конкретный тип `Base`
Встраивание не делает типы родственными:
```go
func PrintBase(b Base) {}

func main() {
	c := Child{}
	// PrintBase(c)   // Ошибка компиляции: cannot use c (type Child) as type Base
	PrintBase(c.Base) // А вот так можно — передаём встроенную часть явно
}
```
*(Полиморфизм в Go работает только через **интерфейсы**, а не через структуры).*

---

### 5. Частые грабли: конфликты имён и `nil`-указатели

1. **Конфликт имён (неоднозначность):**
   Если вы встроили две структуры, у которых есть одинаковое поле или метод, компилятор не позволит обратиться к нему напрямую — придётся уточнять путь:
   ```go
   type A struct{ ID int }
   type B struct{ ID int }
   type C struct {
   	A
   	B
   }

   c := C{}
   // fmt.Println(c.ID) // Ошибка компиляции: ambiguous selector c.ID
   fmt.Println(c.A.ID)  // Ок
   ```
   *(Кстати, если у `C` объявить собственное поле `ID`, конфликт исчезнет — оно перекроет оба встроенных).*

2. **Встраивание указателя (`*Logger`):**
   Встраивать можно и указатель на структуру (это удобно, чтобы не копировать тяжёлый объект или разделять одно состояние между несколькими структурами). Но если вы забудете проинициализировать этот указатель, программа упадёт с паникой `nil pointer dereference` при обращении к его полям или методам:
   ```go
   type Server struct {
   	*Logger // по умолчанию nil!
   }

   s := Server{}
   // s.Log("привет") // Может вызвать panic, если Logger внутри nil
   ```

---

### Когда стоит использовать встраивание:
* Чтобы быстро добавить «примесь» (например, `sync.Mutex` внутрь структуры — но осторожно, в публичных API это выставит `Lock()`/`Unlock()` наружу, что не всегда хорошо).
* Чтобы реализовать декоратор или адаптер поверх интерфейса.
* Чтобы сгруппировать общие метаданные (например, `Timestamps` с полями `CreatedAt`, `UpdatedAt` в моделях БД).

Если же вы не хотите, чтобы методы и поля внутренней структуры «торчали» наружу у вашего типа, используйте обычное именованное поле (`logger *Logger` вместо `*Logger`) — это избавит от случайного раздувания публичного API.