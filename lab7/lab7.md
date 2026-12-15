# ЛР7. Оптимизация и анализ выполнения запросов

Контрольный прогон в PostgreSQL 18.6. Генератор создал 100 039 сообщений, 114 975 версий, 639 955 событий доставки, 5 981 устройств и 3 000 пользователей. Для каждого варианта выполнено три EXPLAIN. В таблице приведены все времена выполнения, а подробные планы соответствуют среднему по порядку замеру. Cost приведён в условных единицах планировщика. Сравнение EXCEPT ALL в обе стороны дало 0 расхождений для каждой пары запросов.

Подготовить пустую учебную схему из `lab4/schema.sql`, указать PGDATABASE и запустить генератор:
```powershell
python lab4/gen.py --users 3000 --chats 600 --messages 100000 --complaints 200
```

Листинг выполняется по порядку. Для медианы каждый EXPLAIN перед переходом к следующему состоянию выполняется три раза.

## Сравнение

| Показатель | Запрос 1 до | Запрос 1 после | Запрос 2 до | Запрос 2 после |
| --- | --- | --- | --- | --- |
| Три запуска, мс | 1 769,469<br>1 589,632<br>2 069,925 | 14,727<br>10,308<br>13,936 | 20 109,567<br>18 795,753<br>12 100,620 | 1 459,898<br>1 192,979<br>1 334,239 |
| Медиана, мс | 1 769,469 | 13,936 | 18 795,753 | 1 334,239 |
| Ускорение | — | 126,97× | — | 14,09× |
| Cost корня | 862813.23 / 862814.60 | 1.25 / 1702.77 | 24234.40 / 24234.41 | 44991.04 / 44993.25 |
| Строки: оценка / факт | 546 / 1 000 | 1 000 / 1 000 | 1 / 163 | 884 / 163 |
| Shared hit / read | 816 875 / 4 465 | 9 018 / 0 | 0 / 0 | 0 / 0 |
| Temp read / written | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

## Запрос 1

Seq Scan оставляет 94 996 неудалённых сообщений. Nested Loop использует pk_version_of_messages для поиска версий. Оценка соединения — 546 строк при фактических 94 996. При такой оценке повторные индексные поиски выглядят дешевле. SubPlan вычисляет MAX через обратный проход по первичному индексу 109 932 раза. top-N heapsort обрабатывает выход соединения и отдаёт 1 000 строк.

NOT EXISTS пропускает версию, если у того же сообщения нет версии с бо́льшим номером. Первичный ключ (message_id, version_number) обеспечивает поиск более свежей версии. idx_versions_latest_order упорядочивает версии по created_at DESC, message_id и хранит version_number и content в INCLUDE. Статистика обновлена командами ANALYZE.

Упорядоченный Index Only Scan читает 1 196 версий. Nested Loop Anti Join проверяет более свежие версии через первичный индекс, затем Nested Loop с messages_pkey исключает удалённые сообщения. При получении 1 000 строк Limit завершает выполнение. Отдельная сортировка исчезла, а число обращений к буферам резко уменьшилось. Ускорение в контрольном прогоне — 126,97×.

Покрывающий индекс с content занимает место и увеличивает стоимость INSERT и UPDATE. В Index Only Scan по версиям зарегистрировано 1 196 Heap Fetches для проверки видимости. Если сортировка или LIMIT изменятся либо среди последних версий окажется много кандидатов, которые отбрасываются, выигрыш может уменьшиться.

## Запрос 2

Два Parallel Seq Scan выделяют события read и delivered. Parallel Hash Right Anti Join формирует доставки без чтения. На выходе Gather оценена 1 строка, получены 32 224. Низкая оценка объясняет выбор внешнего Nested Loop с Materialize. Для 2 651 активного пользователя перечитывается один набор кандидатов, Join Filter отклоняет 85 397 454 пары. GroupAggregate оставляет группы с количеством не менее 20, quicksort выдаёт 163 строки.

CTE отдельно получают доставки и уникальные пары прочтения. LEFT JOIN с проверкой IS NULL реализует антисоединение. Группировка по пользователю выполняется до соединения с users. Частичные индексы используют ключ (device_id, message_id), индекс доставок включает sent_at для MAX. Кандидат по (user_id, device_id) позволяет искать устройства пользователя по префиксу. Статистика обновлена командами ANALYZE.

Для read выбран Bitmap Index Scan по idx_delivery_read_pair, затем Bitmap Heap Scan. Доставки и устройства прочитаны через Seq Scan. Hash Right Anti Join возвращает 32 224 строки при оценке 119 656. HashAggregate оставляет 194 группы и Hash Join с активными пользователями возвращает 163 строки. Финальный quicksort занимает 35 кБ. Исчезли миллионы проверок Join Filter, а время снизилось в 14,09×.

Материализация и хеширование используют временные файлы. HashAggregate для read_pairs работает в пяти партиях. Два из трёх добавленных индексов в этом плане не задействованы, хотя требуют места и обслуживания при записи. В измерении совместно проверены новая форма запроса и добавленные индексы. COUNT(*) считает доставки на устройствах. Одно сообщение может дать несколько доставок.

## Дополнительное задание

Индекс idx_delivery_type_only по d_type создан и присутствует в pg_indexes. Для IN ('received_by_server', 'delivered', 'read') PostgreSQL выбрал Seq Scan и вернул 479 930 из 639 955 строк (75,0%) за 603,850 мс. Для SELECT * обращение к индексу всё равно потребовало бы читать данные таблицы. При такой доле совпадений планировщик оценивает последовательное чтение как более дешёвое.

## Запрос 1. Исходный план

```text
Limit  (cost=862813.23..862814.60 rows=546 width=171) (actual time=1768.515..1768.795 rows=1000.00 loops=1)
  Buffers: shared hit=816875 read=4465
  ->  Sort  (cost=862813.23..862814.60 rows=546 width=171) (actual time=1768.510..1768.637 rows=1000.00 loops=1)
        Sort Key: v.created_at DESC, m.message_id
        Sort Method: top-N heapsort  Memory: 513kB
        Buffers: shared hit=816875 read=4465
        ->  Nested Loop  (cost=0.42..862788.41 rows=546 width=171) (actual time=0.859..1684.486 rows=94996.00 loops=1)
              Buffers: shared hit=816875 read=4465
              ->  Seq Scan on messages m  (cost=0.00..2387.49 rows=95024 width=32) (actual time=0.647..77.263 rows=94996.00 loops=1)
                    Filter: (m_status <> 'deleted'::message_status)
                    Rows Removed by Filter: 5043
                    Buffers: shared hit=258 read=879
              ->  Index Scan using pk_version_of_messages on version_of_messages v  (cost=0.42..9.04 rows=1 width=155) (actual time=0.016..0.016 rows=1.00 loops=94996)
                    Index Cond: (message_id = m.message_id)
                    Filter: (version_number = (SubPlan 2))
                    Rows Removed by Filter: 0
                    Index Searches: 94996
                    Buffers: shared hit=816617 read=3586
                    SubPlan 2
                      ->  Result  (cost=8.44..8.45 rows=1 width=8) (actual time=0.006..0.006 rows=1.00 loops=109932)
                            Buffers: shared hit=439373 read=355
                            InitPlan 1
                              ->  Limit  (cost=0.42..8.44 rows=1 width=8) (actual time=0.005..0.005 rows=1.00 loops=109932)
                                    Buffers: shared hit=439373 read=355
                                    ->  Index Only Scan Backward using pk_version_of_messages on version_of_messages v2  (cost=0.42..8.44 rows=1 width=8) (actual time=0.004..0.004 rows=1.00 loops=109932)
                                          Index Cond: (message_id = v.message_id)
                                          Heap Fetches: 109932
                                          Index Searches: 109932
                                          Buffers: shared hit=439373 read=355
Planning:
  Buffers: shared hit=91 read=21 dirtied=1
Planning Time: 6.057 ms
Execution Time: 1769.469 ms
```

## Запрос 1. План после оптимизации

```text
Limit  (cost=1.25..1702.77 rows=1000 width=187) (actual time=0.186..13.732 rows=1000.00 loops=1)
  Buffers: shared hit=9018
  ->  Nested Loop  (cost=1.25..123813.66 rows=72766 width=187) (actual time=0.185..13.562 rows=1000.00 loops=1)
        Buffers: shared hit=9018
        ->  Nested Loop Anti Join  (cost=0.83..85780.70 rows=76650 width=155) (actual time=0.174..6.509 rows=1048.00 loops=1)
              Buffers: shared hit=4826
              ->  Index Only Scan using idx_versions_latest_order on version_of_messages v  (cost=0.42..20371.04 rows=114975 width=163) (actual time=0.154..2.260 rows=1196.00 loops=1)
                    Heap Fetches: 1196
                    Index Searches: 1
                    Buffers: shared hit=1090
              ->  Index Only Scan using pk_version_of_messages on version_of_messages newer  (cost=0.42..0.57 rows=1 width=24) (actual time=0.003..0.003 rows=0.12 loops=1196)
                    Index Cond: ((message_id = v.message_id) AND (version_number > v.version_number))
                    Heap Fetches: 148
                    Index Searches: 1196
                    Buffers: shared hit=3736
        ->  Index Scan using messages_pkey on messages m  (cost=0.42..0.50 rows=1 width=32) (actual time=0.004..0.004 rows=0.95 loops=1048)
              Index Cond: (message_id = v.message_id)
              Filter: (m_status <> 'deleted'::message_status)
              Rows Removed by Filter: 0
              Index Searches: 1048
              Buffers: shared hit=4192
Planning:
  Buffers: shared hit=32
Planning Time: 0.971 ms
Execution Time: 13.936 ms
```

## Запрос 2. Исходный план

```text
Sort  (cost=24234.40..24234.41 rows=1 width=43) (actual time=18791.401..18795.407 rows=163.00 loops=1)
  Sort Key: (count(*)) DESC
  Sort Method: quicksort  Memory: 35kB
  Buffers: shared hit=106134 read=5158
  ->  GroupAggregate  (cost=12590.59..24234.39 rows=1 width=43) (actual time=733.801..18794.563 rows=163.00 loops=1)
        Group Key: u.u_login
        Filter: (count(*) >= 20)
        Rows Removed by Filter: 2480
        Buffers: shared hit=106134 read=5158
        ->  Nested Loop  (cost=12590.59..24234.37 rows=1 width=35) (actual time=362.246..18729.259 rows=28370.00 loops=1)
              Join Filter: (u.user_id = dv.user_id)
              Rows Removed by Join Filter: 85397454
              Buffers: shared hit=106134 read=5158
              ->  Index Scan using users_u_login_key on users u  (cost=0.28..167.49 rows=2651 width=27) (actual time=0.026..32.731 rows=2651.00 loops=1)
                    Filter: (a_status = 'active'::account_status)
                    Rows Removed by Filter: 349
                    Index Searches: 1
                    Buffers: shared hit=74
              ->  Materialize  (cost=12590.31..24027.12 rows=1 width=24) (actual time=0.131..2.776 rows=32224.00 loops=2651)
                    Storage: Memory  Maximum Storage: 1767kB
                    Buffers: shared hit=106060 read=5158
                    ->  Nested Loop  (cost=12590.31..24027.12 rows=1 width=24) (actual time=345.006..496.033 rows=32224.00 loops=1)
                          Buffers: shared hit=106060 read=5158
                          ->  Gather  (cost=12590.02..24026.81 rows=1 width=24) (actual time=344.959..365.588 rows=32224.00 loops=1)
                                Workers Planned: 2
                                Workers Launched: 2
                                Buffers: shared hit=9388 read=5158
                                ->  Parallel Hash Right Anti Join  (cost=11590.02..23026.71 rows=1 width=24) (actual time=266.755..283.466 rows=10741.33 loops=3)
                                      Hash Cond: ((r.device_id = d.device_id) AND (r.message_id = d.message_id))
                                      Buffers: shared hit=9388 read=5158
                                      ->  Parallel Seq Scan on delivery_events r  (cost=0.00..10606.10 rows=66440 width=32) (actual time=0.224..67.911 rows=53303.33 loops=3)
                                            Filter: (d_type = 'read'::delivery_event_type)
                                            Rows Removed by Filter: 160015
                                            Buffers: shared hit=4835 read=2438
                                      ->  Parallel Hash  (cost=10606.10..10606.10 rows=65595 width=40) (actual time=142.622..142.623 rows=53330.67 loops=3)
                                            Buckets: 262144  Batches: 1  Memory Usage: 13376kB
                                            Buffers: shared hit=4553 read=2720
                                            ->  Parallel Seq Scan on delivery_events d  (cost=0.00..10606.10 rows=65595 width=40) (actual time=2.152..86.547 rows=53330.67 loops=3)
                                                  Filter: (d_type = 'delivered'::delivery_event_type)
                                                  Rows Removed by Filter: 159988
                                                  Buffers: shared hit=4553 read=2720
                          ->  Index Scan using devices_pkey on devices dv  (cost=0.28..0.30 rows=1 width=32) (actual time=0.003..0.003 rows=1.00 loops=32224)
                                Index Cond: (device_id = d.device_id)
                                Index Searches: 32224
                                Buffers: shared hit=96672
Planning:
  Buffers: shared hit=12
Planning Time: 0.855 ms
Execution Time: 18795.753 ms
```

## Запрос 2. План после оптимизации

```text
Sort  (cost=44991.04..44993.25 rows=884 width=43) (actual time=1305.861..1305.883 rows=163.00 loops=1)
  Sort Key: x.unread_count DESC
  Sort Method: quicksort  Memory: 35kB
  Buffers: shared hit=15640, temp read=1456 written=3601
  CTE delivered
    ->  Seq Scan on delivery_events d_1  (cost=0.00..15272.44 rows=159541 width=40) (actual time=0.051..155.344 rows=159992.00 loops=1)
          Filter: (d_type = 'delivered'::delivery_event_type)
          Rows Removed by Filter: 479963
          Buffers: shared hit=7273
  CTE read_pairs
    ->  HashAggregate  (cost=14830.51..15585.63 rows=75512 width=32) (actual time=249.146..367.457 rows=159910.00 loops=1)
          Group Key: r_1.device_id, r_1.message_id
          Batches: 5  Memory Usage: 9017kB  Disk Usage: 3600kB
          Buffers: shared hit=8239, temp read=362 written=712
          ->  Bitmap Heap Scan on delivery_events r_1  (cost=4741.29..14025.87 rows=160927 width=32) (actual time=19.637..79.650 rows=159910.00 loops=1)
                Recheck Cond: (d_type = 'read'::delivery_event_type)
                Heap Blocks: exact=7273
                Buffers: shared hit=8239
                ->  Bitmap Index Scan on idx_delivery_read_pair  (cost=0.00..4701.06 rows=160927 width=0) (actual time=16.745..16.746 rows=159910.00 loops=1)
                      Index Searches: 1
                      Buffers: shared hit=966
  ->  Hash Join  (cost=13991.24..14089.71 rows=884 width=43) (actual time=1304.632..1305.791 rows=163.00 loops=1)
        Hash Cond: (u.user_id = x.user_id)
        Buffers: shared hit=15640, temp read=1456 written=3601
        ->  Seq Scan on users u  (cost=0.00..91.50 rows=2651 width=27) (actual time=0.036..0.867 rows=2651.00 loops=1)
              Filter: (a_status = 'active'::account_status)
              Rows Removed by Filter: 349
              Buffers: shared hit=54
        ->  Hash  (cost=13978.74..13978.74 rows=1000 width=32) (actual time=1304.566..1304.573 rows=194.00 loops=1)
              Buckets: 1024  Batches: 1  Memory Usage: 21kB
              Buffers: shared hit=15586, temp read=1456 written=3601
              ->  Subquery Scan on x  (cost=13931.24..13978.74 rows=1000 width=32) (actual time=1304.008..1304.494 rows=194.00 loops=1)
                    Buffers: shared hit=15586, temp read=1456 written=3601
                    ->  HashAggregate  (cost=13931.24..13968.74 rows=1000 width=32) (actual time=1304.006..1304.472 rows=194.00 loops=1)
                          Group Key: dv.user_id
                          Filter: (count(*) >= 20)
                          Batches: 1  Memory Usage: 345kB
                          Rows Removed by Filter: 2797
                          Buffers: shared hit=15586, temp read=1456 written=3601
                          ->  Hash Join  (cost=7039.51..13033.82 rows=119656 width=24) (actual time=1136.049..1287.766 rows=32224.00 loops=1)
                                Hash Cond: (d.device_id = dv.device_id)
                                Buffers: shared hit=15586, temp read=1456 written=3601
                                ->  Hash Right Anti Join  (cost=6830.93..12510.92 rows=119656 width=24) (actual time=1132.928..1263.958 rows=32224.00 loops=1)
                                      Hash Cond: ((r.device_id = d.device_id) AND (r.message_id = d.message_id))
                                      Buffers: shared hit=15512, temp read=1456 written=3601
                                      ->  CTE Scan on read_pairs r  (cost=0.00..1510.24 rows=75512 width=32) (actual time=249.154..521.894 rows=159910.00 loops=1)
                                            Storage: Disk  Maximum Storage: 6552kB
                                            Buffers: shared hit=8239, temp read=362 written=1531
                                      ->  Hash  (cost=3190.82..3190.82 rows=159541 width=40) (actual time=462.861..462.863 rows=159992.00 loops=1)
                                            Buckets: 131072  Batches: 2  Memory Usage: 6655kB
                                            Buffers: shared hit=7273, temp written=1561
                                            ->  CTE Scan on delivered d  (cost=0.00..3190.82 rows=159541 width=40) (actual time=0.059..331.888 rows=159992.00 loops=1)
                                                  Storage: Disk  Maximum Storage: 7808kB
                                                  Buffers: shared hit=7273, temp written=976
                                ->  Hash  (cost=133.81..133.81 rows=5981 width=32) (actual time=3.060..3.061 rows=5981.00 loops=1)
                                      Buckets: 8192  Batches: 1  Memory Usage: 438kB
                                      Buffers: shared hit=74
                                      ->  Seq Scan on devices dv  (cost=0.00..133.81 rows=5981 width=32) (actual time=0.017..1.118 rows=5981.00 loops=1)
                                            Buffers: shared hit=74
Planning:
  Buffers: shared hit=6
Planning Time: 0.891 ms
Execution Time: 1334.239 ms
```

## Дополнительное задание. Seq Scan

```text
Seq Scan on delivery_events  (cost=0.00..16072.38 rows=480820 width=76) (actual time=0.223..532.515 rows=479930.00 loops=1)
  Filter: (d_type = ANY ('{received_by_server,delivered,read}'::delivery_event_type[]))
  Rows Removed by Filter: 160025
  Buffers: shared hit=444 read=6829
Planning:
  Buffers: shared hit=50 read=7
Planning Time: 8.895 ms
Execution Time: 603.850 ms
```

## Полный SQL-листинг

```sql
/* ================================================================
   ЗАПРОС 1. Последняя версия каждого сообщения
   ================================================================ */

DROP INDEX IF EXISTS idx_versions_message_latest;
DROP INDEX IF EXISTS idx_messages_not_deleted;
DROP INDEX IF EXISTS idx_versions_latest_order;

ANALYZE version_of_messages;
ANALYZE messages;

EXPLAIN (ANALYZE, BUFFERS, COSTS, FORMAT TEXT)
SELECT m.message_id,
       m.chat_id,
       v.content,
       v.created_at
FROM messages AS m
JOIN version_of_messages AS v
  ON v.message_id = m.message_id
WHERE m.m_status <> 'deleted'
  AND v.version_number = (
      SELECT MAX(v2.version_number)
      FROM version_of_messages AS v2
      WHERE v2.message_id = v.message_id
  )
ORDER BY v.created_at DESC,
         m.message_id
LIMIT 1000;

/* Индекс позволяет обойти версии в порядке итоговой выдачи. */
CREATE INDEX idx_versions_latest_order
ON version_of_messages (created_at DESC, message_id)
INCLUDE (version_number, content);

ANALYZE version_of_messages;
ANALYZE messages;

EXPLAIN (ANALYZE, BUFFERS, COSTS, FORMAT TEXT)
SELECT m.message_id,
       m.chat_id,
       v.content,
       v.created_at
FROM version_of_messages AS v
JOIN messages AS m
  ON m.message_id = v.message_id
WHERE m.m_status <> 'deleted'
  AND NOT EXISTS (
      SELECT 1
      FROM version_of_messages AS newer
      WHERE newer.message_id = v.message_id
        AND newer.version_number > v.version_number
  )
ORDER BY v.created_at DESC,
         v.message_id
LIMIT 1000;

/* ================================================================
   ЗАПРОС 2. Доставленные, но непрочитанные сообщения
   ================================================================ */

DROP INDEX IF EXISTS idx_delivery_delivered_pair;
DROP INDEX IF EXISTS idx_delivery_read_pair;
DROP INDEX IF EXISTS idx_devices_user_device;
DROP INDEX IF EXISTS idx_delivery_type_only;

ANALYZE delivery_events;
ANALYZE devices;
ANALYZE users;

EXPLAIN (ANALYZE, BUFFERS, COSTS, FORMAT TEXT)
SELECT u.user_id,
       u.u_login,
       COUNT(*) AS unread_count,
       MAX(d.sent_at) AS last_unread
FROM users AS u
JOIN devices AS dv
  ON dv.user_id = u.user_id
JOIN delivery_events AS d
  ON d.device_id = dv.device_id
WHERE u.a_status = 'active'
  AND d.d_type = 'delivered'
  AND NOT EXISTS (
      SELECT 1
      FROM delivery_events AS r
      WHERE r.device_id = d.device_id
        AND r.message_id = d.message_id
        AND r.d_type = 'read'
  )
GROUP BY u.user_id,
         u.u_login
HAVING COUNT(*) >= 20
ORDER BY unread_count DESC;

/*
  Индексы для отбора событий
*/

CREATE INDEX IF NOT EXISTS idx_delivery_delivered_pair
ON delivery_events (device_id, message_id)
INCLUDE (sent_at)
WHERE d_type IN ('received_by_server', 'delivered', 'read');

CREATE INDEX IF NOT EXISTS idx_delivery_read_pair
ON delivery_events (device_id, message_id)
WHERE d_type = 'read';

CREATE INDEX IF NOT EXISTS idx_devices_user_device
ON devices (user_id, device_id);

ANALYZE delivery_events;
ANALYZE devices;
ANALYZE users;

EXPLAIN (ANALYZE, BUFFERS, COSTS, FORMAT TEXT)
WITH delivered AS MATERIALIZED (
    SELECT d.device_id,
           d.message_id,
           d.sent_at
    FROM delivery_events AS d
    WHERE d.d_type = 'delivered'
),
read_pairs AS MATERIALIZED (
    SELECT DISTINCT
           r.device_id,
           r.message_id
    FROM delivery_events AS r
    WHERE r.d_type = 'read'
),
unread_by_user AS (
    SELECT dv.user_id,
           COUNT(*) AS unread_count,
           MAX(d.sent_at) AS last_unread
    FROM devices AS dv
    JOIN delivered AS d
      ON d.device_id = dv.device_id
    LEFT JOIN read_pairs AS r
      ON r.device_id = d.device_id
     AND r.message_id = d.message_id
    WHERE r.message_id IS NULL
    GROUP BY dv.user_id
    HAVING COUNT(*) >= 20
)
SELECT u.user_id,
       u.u_login,
       x.unread_count,
       x.last_unread
FROM unread_by_user AS x
JOIN users AS u
  ON u.user_id = x.user_id
WHERE u.a_status = 'active'
ORDER BY x.unread_count DESC;

/* ================================================================
   Доп, где индекс может не использоваться
   ================================================================ */

/*
  Индекс по d_type не гарантирует Index Scan.
  Если условие выбирает большую часть таблицы, Seq Scan может быть дешевле.
*/

CREATE INDEX IF NOT EXISTS idx_delivery_type_only
ON delivery_events (d_type);

ANALYZE delivery_events;

EXPLAIN (ANALYZE, BUFFERS, COSTS, FORMAT TEXT)
SELECT *
FROM delivery_events
WHERE d_type IN ('received_by_server', 'delivered', 'read');
```
