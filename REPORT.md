# Лабораторна 1 — звіт

Датасет: Kaggle *House Prices* `train.csv` (1460 рядків, копія OpenML id 42165), 7 потрібних колонок
у `forecast-service/data/ames_train.csv`. Усі виводи нижче — реальні, отримані 26.11.2026 (Docker 29.8).

## 1. Архітектурна проблема

**Симптом.** Якщо `forecast-api` не стартує / «нездоровий», `orders-api` теж не запускається.

**Причина.** У `docker-compose.yaml` для `orders-api` було:
```yaml
depends_on:
  postgres:     { condition: service_healthy }
  forecast-api: { condition: service_healthy }   # <-- проблема
```
Це **жорстка залежність на етапі запуску**. У коді ж замовлення створюється навіть без прогнозу
(`predicted_price = null`, `try/except` + `tenacity`), тобто код реалізує graceful degradation,
а оркестрація його **нівелює**: резервний шлях у коді недосяжний, коли forecast лежить на старті.
БД — справді обов'язкова залежність (без неї замовлень не зберегти), прогноз — ні.

**Рішення.** Прибрати `forecast-api` з `depends_on` (залишити лише `postgres`), додати
`restart: unless-stopped`. Тепер `orders-api` стартує незалежно, а прогноз з'являється, коли forecast доступний.

### Експеримент
```bash
# ДО змін (git stash / оригінальний compose): зупинити forecast
docker compose up -d postgres orders-api        # -> orders-api тягне forecast-api і чекає його healthy
# ПІСЛЯ змін:
docker compose up -d --build
docker compose stop forecast-api
curl -X POST localhost:8000/orders -H 'Content-Type: application/json' -d '{
  "client_name":"John Smith","gr_liv_area":1800,"total_bsmt_sf":1000,
  "garage_area":500,"year_built":2005,"overall_qual":7,"ms_zoning":"RL"}'
# Очікується: 201, "predicted_price": null  (відповідь за ~3 спроби × FORECAST_TIMEOUT)
docker compose start forecast-api
```
Додатково: `docker compose up -d postgres orders-api` (без forecast взагалі) тепер має працювати.

**Результати (реальні):**
```text
POST /orders (forecast працює)     -> 201, predicted_price = 226443.25, 0.80 s
docker compose stop forecast-api
POST /orders (forecast зупинено)   -> 201, predicted_price = null, 12.96 s
   (3 спроби tenacity × (DNS-помилка/timeout) + експоненційна пауза)
docker compose up -d postgres orders-api   (forecast-api не запускався взагалі)
   orders-api   Up      ;  GET /health -> 200 {"status":"ok"}
```

## 2. PATCH з параметрами нерухомості
- `OrderUpdate` містить усі 6 параметрів нерухомості з тими ж обмеженнями, що й `OrderCreate`.
- Явний `null` у тілі заборонено (поля в БД `NOT NULL`) → `422`; відсутнє поле = «не змінювати».
- Якщо змінився хоча б один параметр (**і значення реально відрізняється**), робиться новий запит до forecast
  зі **злитими** значеннями (старі + нові).
  - Успіх → `predicted_price` оновлюється.
  - forecast недоступний → зміни **зберігаються**, `predicted_price = null` (старий прогноз стосувався інших
    параметрів, тож залишати його було б оманливо). Це свідоме рішення, змінити можна в `main.py`.
- PATCH лише з `client_name` forecast не викликає, ціна не змінюється.

```bash
curl -X PATCH localhost:8000/orders/1 -H 'Content-Type: application/json' -d '{"gr_liv_area": 2500, "overall_qual": 9}'
curl -X PATCH localhost:8000/orders/1 -H 'Content-Type: application/json' -d '{"client_name":"Jane Smith"}'   # ціна та сама
curl -X PATCH localhost:8000/orders/1 -H 'Content-Type: application/json' -d '{"overall_qual": 11}'            # 422
curl -X PATCH localhost:8000/orders/1 -H 'Content-Type: application/json' -d '{"garage_area": null}'           # 422
```

**Результати (реальні):**
| Запит | Код | predicted_price |
|---|---|---|
| POST (1800 sqft, qual 7) | 201 | 226443.25 |
| PATCH `gr_liv_area=2500, overall_qual=9` | 200 | **304895.89** (перераховано) |
| PATCH `client_name` | 200 | 304895.89 (без змін, forecast не викликався) |
| PATCH `overall_qual=11` | 422 | — |
| PATCH `garage_area=null` | 422 | — |
| PATCH `gr_liv_area=2000` при зупиненому forecast | 200 | null (зміни збережено, старий прогноз скинуто) |

## 3. Коректна оцінка моделі
`train.py` тепер рахує: in-sample (для порівняння), hold-out 80/20 (`random_state=42`) та 5-fold CV.
Фінальний артефакт донавчається на всіх даних. `model.py` розділено на `build_pipeline()` і `train_model(df)`;
завантаження CSV приймає обидва стилі назв колонок (`Gr Liv Area` і `GrLivArea`).

Реальний вивід під час `docker compose build`:
```
[train] rows: 1460
[train] in-sample (optimistic): R2=0.7709, MAE=23953 USD
[train] hold-out 80/20: R2=0.7994 (train R2=0.7605), MAE=24276 USD
[train] 5-fold CV: R2=0.7408 +- 0.1392, MAE=24299 +- 2205 USD
[train] R2 gap in-sample vs CV: +0.0301, MAE change: +346 USD
[train] artifact persisted: /app/artifacts/model.pkl
```

| Метрика | In-sample | Hold-out 80/20 | CV (5-fold) |
|---|---|---|---|
| R² | 0.7709 | 0.7994 | 0.7408 ± 0.1392 |
| MAE, USD | 23 953 | 24 276 | 24 299 ± 2 205 |

**Висновок.** MAE на невідомих даних лише на ~350 USD (1.4 %) гірша за in-sample, R² падає на 0.03 —
перенавчання немає. Модель (Ridge, 6 ознак) радше **недонавчена**: R² ≈ 0.74–0.80 і однаковий рівень
помилки на train і test. Великий std R² між фолдами (0.14) пояснюється кількома дуже дорогими будинками
з великою площею (викиди Ames), які лінійна модель передбачає погано: фолд, куди вони потрапляють,
має помітно нижчий R². Hold-out R² вищий за in-sample випадково — через конкретне розбиття (саме тому
додатково рахується CV).

### Як робити висновок
- Hold-out/CV гірші за in-sample, але **незначно** (різниця R² у соті) → перенавчання немає, модель проста
  (Ridge, 6 ознак) і має радше **недонавчання/обмежену ємність**.
- Різка різниця (R² падає на 0.1+, MAE суттєво росте) → перенавчання.
- Std між фолдами показує стабільність оцінки.
