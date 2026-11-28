# pr8-online-store-nestjs-relations

## Практична робота №8

**Тема:** Робота зі зв'язками між сутностями та міграціями в NestJS за допомогою TypeORM.

**Варіант 4:** Доставка їжі та ресторани.

**Студент:** Феделеш Андрій КН-41

## Мета роботи

Ознайомитися з реалізацією зв'язків між сутностями за допомогою TypeORM, навчитися створювати та виконувати міграції бази даних PostgreSQL, використовувати QueryBuilder для отримання пов'язаних і відфільтрованих даних.

## Виконані завдання

### Рівень 1. Зв'язок OneToMany / ManyToOne та міграції

- Налаштовано TypeORM CLI через окремий файл `data-source.ts`.
- Вимкнено автоматичну синхронізацію структури бази даних (`synchronize: false`).
- Створено сутність `MenuCategoryEntity` для категорій меню.
- Реалізовано зв'язок OneToMany між категоріями та стравами.
- Реалізовано зв'язок ManyToOne зі сторони страви.
- Створено та виконано міграцію `CreateRelations`.
- Налаштовано отримання страви разом із пов'язаною категорією.

### Рівень 2. Зв'язок ManyToMany та QueryBuilder

- Створено сутність `AllergenEntity` для алергенів.
- Реалізовано зв'язок ManyToMany між стравами та алергенами.
- Створено проміжну таблицю `dish_allergens` за допомогою `@JoinTable`.
- Налаштовано каскадне збереження через `cascade: true`.
- Створено та виконано міграцію `AddAllergens`.
- Перевірено відкат міграції командою `migration:revert` та повторне застосування через `migration:run`.
- Реалізовано фільтрацію страв за назвою алергену за допомогою QueryBuilder.

## Використані технології

- Node.js
- TypeScript
- NestJS
- TypeORM
- PostgreSQL 16
- Docker Compose
- Thunder Client

## Перевірка роботи

Перевірено роботу API за допомогою Thunder Client:

| Метод | Endpoint | Результат |
|---|---|---|
| POST | `/dishes` | Створення нової страви |
| GET | `/dishes/:id` | Отримання страви разом із категорією |
| GET | `/dishes?allergen=gluten` | Фільтрація страв за алергеном |

Cтворення страви «Піца Маргарита» через POST-запит `/dishes`

<img width="883" height="364" alt="зображення" src="https://github.com/user-attachments/assets/5c87d120-8833-483f-a129-f2d4330e68ee" />

Отримання страви разом із пов'язаною категорією «Піца» через GET-запит `/dishes/:id`

<img width="903" height="389" alt="зображення" src="https://github.com/user-attachments/assets/18d18ea3-106b-4d2d-a3a1-4aa5da037cd4" />

Фільтрація страв за алергеном `gluten` через GET-запит `/dishes?allergen=gluten`

<img width="909" height="404" alt="зображення" src="https://github.com/user-attachments/assets/ed0e6e56-54cb-4ff6-aa3b-1c06df14c212" />


## Висновок

Під час виконання практичної роботи було реалізовано зв'язки OneToMany, ManyToOne та ManyToMany між сутностями системи доставки їжі.
