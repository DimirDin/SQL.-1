# Домашнее задание «SQL. Часть 1»

Фамилия Имя: Гридин Владимир

---

## Задание 1  

Получите уникальные названия районов из таблицы с адресами, которые начинаются на «K», заканчиваются на «a» и не содержат пробелов.

### Решение

```sql
SELECT DISTINCT district
FROM address
WHERE district LIKE 'K%a'          -- начинается на K, заканчивается на a
  AND district NOT LIKE '% %';     -- без пробелов
```

Скриншот результата:

![Задание 1](screenshots/task1.png)

## Задание 2

Получите из таблицы платежей за прокат информацию по платежам, выполненным с 15 по 18 июня 2005 года включительно, сумма которых > 10.

### Решение

```sql
Copy
SELECT *
FROM payment
WHERE payment_date BETWEEN DATE '2005-06-15' AND DATE '2005-06-18'
  AND amount > 10;
```

Скриншот результата:

![Задание 2](screenshots/task2.png)

## Задание 3

Получите последние пять аренд фильмов.

### Решение

```sql
Copy
SELECT *
FROM rental
ORDER BY rental_date DESC
LIMIT 5;
```

Скриншот результата:

![Задание 3](screenshots/task3.png)

## Задание 4

Одним запросом получите активных покупателей (active = 1), имена которых Kelly или Willie.
Приведите фамилию и имя к нижнему регистру, а в имени замените «ll» на «pp».

### Решение

```sql
Copy
SELECT
    LOWER(REPLACE(first_name, 'll', 'pp')) AS first_name,
    LOWER(last_name)                       AS last_name
FROM customer
WHERE active = 1
  AND first_name IN ('Kelly', 'Willie');
```

Скриншот результата:

![Задание 4](screenshots/task4.png)
