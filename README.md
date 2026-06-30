# pz-gof-yarema-
pz-gof-yarema⁠
# pz-GOF — Gang of Four Design Patterns (TypeScript)

8 класичних GoF-патернів з реальними прикладами, антиприкладами та поясненнями.

---

## Запуск

```bash
npm install

# Усі патерни одразу:
npm start

# Окремий патерн:
npm run factory
npm run builder
npm run singleton
npm run adapter
npm run facade
npm run decorator
npm run strategy
npm run observer
```

---

## Реалізовані патерни

### 🟦 CREATIONAL — Породжувальні

#### 1. Factory Method
**Файл:** `src/creational/factory-method/index.ts`

**Проблема:** код залежить від конкретних класів сповіщень — додати новий канал неможливо без редагування.

**Рішення:** `NotificationCreator` визначає `createNotification()`, підкласи вирішують який клас повернути.

```
Антиприклад:                    Factory Method:
function send(type) {           class EmailCreator extends NotificationCreator {
  if(type==='email') new Email    createNotification() { return new Email() }
  if(type==='sms')   new Sms    }
  // add push → EDIT HERE       // add Push → NEW class, nothing changed
}
```

---

#### 2. Builder
**Файл:** `src/creational/builder/index.ts`

**Проблема:** `new HttpRequest('GET', url, undefined, undefined, true, 30000)` — телескопічний конструктор, незрозумілий порядок параметрів.

**Рішення:** `HttpRequestBuilder` будує об'єкт крок за кроком через fluent API. `RequestDirector` містить готові рецепти.

```ts
// Замість: new HttpRequest('POST', url, headers, body, true, 10000, token)
const req = new HttpRequestBuilder()
  .setMethod('POST').setUrl(url).setBody(data).setBearerAuth(token).build();
```

---

#### 3. Singleton
**Файл:** `src/creational/singleton/index.ts`

**Проблема:** `new Config()` в різних місцях — кожен отримує незалежну копію, зміни не синхронізовані.

**Рішення:** `AppCache.getInstance()` завжди повертає один і той самий об'єкт.

```ts
const c1 = AppCache.getInstance();
const c2 = AppCache.getInstance();
c1 === c2 // → true
```

---

### 🟩 STRUCTURAL — Структурні

#### 4. Adapter
**Файл:** `src/structural/adapter/index.ts`

**Проблема:** `LegacyPaymentSystem` має несумісний API (`sum_cents`, `curr_code`, `card_hash`) — клієнт не може використати напряму.

**Рішення:** `LegacyPaymentAdapter` обгортає Legacy і реалізує `PaymentGateway`. Клієнт не знає про старий API.

```
LegacyPaymentSystem         PaymentGateway (target)
  processPayment({          charge(amount, currency, token)
    sum_cents,         ← LegacyPaymentAdapter →    ✅
    curr_code,
    card_hash
  })
```

---

#### 5. Facade
**Файл:** `src/structural/facade/index.ts`

**Проблема:** щоб запустити програму потрібно викликати Lexer → Parser → Analyzer → Optimizer → CodeGen → VM у правильному порядку.

**Рішення:** `CompilerFacade.run(source)` — один виклик приховує 6-крокову підсистему.

---

#### 6. Decorator
**Файл:** `src/structural/decorator/index.ts`

**Проблема:** `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`... = 2ⁿ підкласів.

**Рішення:** обгортки `MilkDecorator`, `SugarDecorator`, `WhipDecorator` комбінуються довільно без нових класів.

```ts
const fancy = new WhipDecorator(new VanillaDecorator(new MilkDecorator(new Espresso())));
fancy.description() // "Espresso + Milk + Vanilla + Whip"
fancy.cost()        // $3.20
```

---

### 🟧 BEHAVIORAL — Поведінкові

#### 7. Strategy
**Файл:** `src/behavioral/strategy/index.ts`

**Проблема:** `if(type==='card')... else if(type==='paypal')...` — додавання `crypto` вимагає редагування методу.

**Рішення:** `PaymentStrategy` — інтерфейс. `ShoppingCart` отримує стратегію ззовні і може змінити її в runtime.

```ts
cart.setStrategy(new CryptoStrategy()); // ← без зміни ShoppingCart
```

---

#### 8. Observer
**Файл:** `src/behavioral/observer/index.ts`

**Проблема:** `updatePrice()` напряму викликає `dashboard`, `alerts`, `logger` — додати новий споживач → редагувати метод.

**Рішення:** `StockMarket` емітує подію `tick`. Будь-який `Observer` підписується/відписується незалежно.

```ts
market.subscribe('tick', dashboard);
market.subscribe('tick', alerts);
market.subscribe('tick', logger);
market.unsubscribe('tick', dashboard); // ← без зміни StockMarket
```

---

## Порівняльна таблиця

| Патерн | Група | Проблема | Що вирішує |
|---|---|---|---|
| Factory Method | Creational | жорстка прив'язка до класів | підкласи вирішують що створювати |
| Builder | Creational | телескопічний конструктор | покрокова побудова об'єкта |
| Singleton | Creational | кілька копій глобального стану | гарантія одного екземпляру |
| Adapter | Structural | несумісні інтерфейси | обгортка для старого API |
| Facade | Structural | складна підсистема | спрощена точка входу |
| Decorator | Structural | вибух підкласів | динамічне розширення поведінки |
| Strategy | Behavioral | if/else для алгоритмів | взаємозамінні алгоритми |
| Observer | Behavioral | тісна зв'язка між об'єктами | подійна підписка |

---

## Структура

```
pz-GOF/
├── src/
│   ├── creational/
│   │   ├── factory-method/index.ts
│   │   ├── builder/index.ts
│   │   └── singleton/index.ts
│   ├── structural/
│   │   ├── adapter/index.ts
│   │   ├── facade/index.ts
│   │   └── decorator/index.ts
│   └── behavioral/
│       ├── strategy/index.ts
│       └── observer/index.ts
└── examples/
    └── run-all.ts
```
