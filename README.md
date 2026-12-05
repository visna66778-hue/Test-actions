# Time Server API

Простое API на FastAPI для получения текущего времени сервера.

## Установка и запуск

Создайте виртуальное окружение и установите зависимости:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

Скопируйте `.env.example` в `.env` и при необходимости измените параметры:

```env
HOST=0.0.0.0
PORT=8000
DEBUG=false
```

Запустите приложение:

```bash
python main.py
```

Либо запустите сервер напрямую для разработки:

```bash
uvicorn main:app --reload
```

## Эндпоинты

- `GET /` — приветственное сообщение и подсказка.
- `GET /time` — текущее время в ISO 8601, Unix timestamp, читаемом формате и с часовым поясом сервера.
- `GET /date` — текущая дата сервера в формате ISO 8601, а также читаемая дата и день недели.
- `GET /health` — состояние API и время проверки.

Интерактивная документация доступна по адресу `http://127.0.0.1:8000/docs`.
