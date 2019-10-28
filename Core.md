Набор базовых интерфейсов для работы с рекламой.

## Установка
Не требуется.

## Инициализация
Не требуется.

## Основные интерфейсы

### IAdvertisement
Интерфейс для работы с объявлением.

```csharp
// Получить идентификатор.
string Id { get; }

// Готово к показу.
bool IsReady { get; }

// Подготовить.
void Prepare(Action onComplete, Action onFailure);

// Показать.
void Show(Action onComplete, Action onFailure);
```

### IPromoter
Интерфейс для работы с рекламой.

```csharp
// Объявления.
IEnumerable<IAdvertisement> Advertisements { get; }

// Инициализировать.
void Initialize(Action onComplete, Action onFailure);
```

## Расширения

TODO