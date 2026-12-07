# Домашнее задание к занятию «Индексы» - Салмин евгений

### Задание 1
Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.

<img width="686" height="259" alt="image" src="https://github.com/user-attachments/assets/5de04254-d799-4fc9-8a75-da7ec59d05b2" />

### Задание 2
Выполните explain analyze следующего запроса:

select distinct concat(c.last_name, ' ', c.first_name), sum(p.amount) over (partition by c.customer_id, f.title)
from payment p, rental r, customer c, inventory i, film f
where date(p.payment_date) = '2005-07-30' and p.payment_date = r.rental_date and r.customer_id = c.customer_id and i.inventory_id = r.inventory_id
перечислите узкие места;
оптимизируйте запрос: внесите корректировки по использованию операторов, при необходимости добавьте индексы.
Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

<img width="922" height="933" alt="image" src="https://github.com/user-attachments/assets/871b510b-e15d-44b5-980b-bc47f9437c6e" />

<img width="922" height="933" alt="image" src="https://github.com/user-attachments/assets/46fb1419-a6f6-4873-a553-bd69e640a944" />

<img width="891" height="625" alt="image" src="https://github.com/user-attachments/assets/1f2b7b91-5831-47eb-8a22-b7f7a3e212b8" />


