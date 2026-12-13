# Swagger и OpenAPI для API заметок

Цели:

1.	Освоить основы спецификации OpenAPI (Swagger) для REST API.
2.	Подключить автогенерацию документации к проекту из ПЗ 11 (notes-api).
3.	Научиться публиковать интерактивную документацию (Swagger UI / ReDoc) на эндпоинте GET /docs.
4.	Синхронизировать код и спецификацию (комментарии-аннотации → генерация) и/или «schema-first» (генерация кода из openapi.yaml).
5.	Подготовить процесс обновления документации (Makefile/скрипт).


> 📌 В этом задании был реализован Swagger для описания HTTP-сервисов, обеспечивающий визуализацию и удобное тестирование API.  

---

## 🗂 Структура проекта

Проект взят за основу из практического задания №12 и расширен для поддержки Swagger-документации.  
Файловая структура разделена на модули: `cmd/api` — точка входа, `internal/http/handlers` — обработчики, `internal/core` — DTO и бизнес-логика.

<img width="179" height="450" alt="project-structure" src="https://github.com/user-attachments/assets/9911afb8-b561-4901-9a10-0f3c7bf57b6d" />

---

### 🧩 Среда разработки

Для удобной работы с проектом были установлены необходимые расширения и инструменты Go.

<img width="790" height="587" alt="extensions" src="https://github.com/user-attachments/assets/6428027e-5f90-4b5d-9012-ffaddada774e" />

---

## 📝 Верхнеуровневые аннотации

Аннотации добавлены в `cmd/api/main.go` для описания всей API системы, включая базовую информацию и параметры сервиса.

<img width="492" height="321" alt="main-annotations" src="https://github.com/user-attachments/assets/9ba281ad-92e3-4062-8a9f-1a0bd6aa3e75" />

---

## ✍ Аннотации над хэндлерами

Каждая функция-обработчик снабжена аннотациями для Swagger: описание маршрута, параметры запроса, ответы и коды статуса.

**Пример для функции обновления заметки (`internal/http/handlers/notes.go`):**

<img width="616" height="499" alt="handler-annotation" src="https://github.com/user-attachments/assets/9510213e-f528-405a-84f0-d7b62d9b8c7c" />

---

### 📦 DTO модели

Для корректного отображения данных в документации были добавлены DTO-модели в `internal/core`.

<img width="576" height="460" alt="dto-models" src="https://github.com/user-attachments/assets/475167a5-bb4a-4f84-a812-45cd82ac3738" />

---

## 🚀 Генерация Swagger-документации

С помощью встроенных инструментов Go была автоматически сгенерирована Swagger документация.

<img width="1440" height="190" alt="swagger-generation" src="https://github.com/user-attachments/assets/f9288891-19f3-46f9-b682-de04ff7faf89" />

---

## 🌐 Подключение Swagger UI

Для визуализации API был подключен Swagger UI через маршрут `/docs`.  
Файл `cmd/api/main.go` обновлён для поддержки статических ресурсов и UI.

<img width="525" height="661" alt="swagger-ui-setup" src="https://github.com/user-attachments/assets/77d7cb6d-498b-437e-b723-cffca9a36b01" />

**Результат подключения:**

<img width="1811" height="827" alt="swagger-ui-result" src="https://github.com/user-attachments/assets/8a7246f2-a854-483c-b67d-9f51845b0a94" />

---

## ⚙️ Автоматизация через Makefile

Для ускорения сборки, генерации документации и запуска сервиса был создан `Makefile`.

<img width="382" height="227" alt="makefile" src="https://github.com/user-attachments/assets/0f0e7275-8bc6-4fb3-b4a7-dbecfdc78f45" />

---

## 🏁 Итог

- Добавлены аннотации на верхнем уровне и над хэндлерами  
- Подключен Swagger UI для удобного тестирования и визуализации API  
- Внедрена автоматизация через Makefile для быстрого запуска и генерации документации  

Проект готов для дальнейшего расширения и интеграции с внешними сервисами.
