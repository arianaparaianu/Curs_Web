# Student Directory

Exercițiu de aprofundare pentru cursurile 7 și 8 de Tehnologii Web.

Proiectul implementează un serviciu REST folosind Python și Django, care permite consultarea informațiilor despre studenți și verificarea disponibilității serviciului.

## Instalare și pornire

Cerințe: Python 3.10+ (versiune compatibilă cu Django 5.2).

Se deschide folderul proiectului în Visual Studio Code și se execută următoarele comenzi în terminalul Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

După pornirea serverului, aplicația poate fi accesată la adresa:

http://127.0.0.1:8000/api/students/

Serverul returnează lista studenților în format JSON.

Pentru oprirea serverului se utilizează combinația de taste `Ctrl + C`.

Ruta `/` nu este definită, astfel încât accesarea acesteia returnează HTTP 404.

Datele studenților sunt fictive și sunt stocate în lista Python `STUDENTS`. Baza de date SQLite este utilizată pentru componentele standard Django.

## Structura proiectului

```text
Student-Directory/
├── .gitignore
├── manage.py
├── requirements.txt
├── README.md
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── students/
    ├── __init__.py
    ├── apps.py
    ├── admin.py
    ├── models.py
    ├── migrations/
    │   └── __init__.py
    ├── urls.py
    ├── views.py
    └── tests.py
```

## E1 – Analiza structurii proiectului

| Fișier | Rol |
|---|---|
| `config/settings.py` | Conține setările generale ale proiectului, aplicațiile instalate, middleware-ul și configurația bazei de date. |
| `config/urls.py` | Definește rutele principale ale aplicației. |
| `students/urls.py` | Asociază endpoint-urile cu funcțiile corespunzătoare. |
| `students/views.py` | Conține logica serviciului REST și generează răspunsurile JSON. |
| `students/tests.py` | Conține testele automate ale aplicației. |

### Procesarea unei cereri HTTP

Atunci când un client trimite o cerere HTTP, Django o primește și o procesează prin middleware.

Sistemul de rutare verifică URL-ul în fișierul `config/urls.py`, iar pentru cererile cu prefixul `api/` sunt utilizate rutele din `students/urls.py`.

După identificarea rutei, Django execută funcția corespunzătoare din `views.py`. Aceasta prelucrează cererea și generează răspunsul HTTP, care trece prin middleware și este transmis clientului.

## E2 – Completarea serviciului REST

### E2.a – Obținerea unui student după ID

Endpoint: `GET /api/students/<id>/`

Funcția `student_detail()` caută identificatorul primit în lista `STUDENTS`.

Dacă studentul există, informațiile acestuia sunt returnate în format JSON, cu statusul HTTP 200.

Dacă studentul nu există, serverul returnează codul HTTP 404.

### E2.b – Verificarea stării serviciului

Endpoint: `GET /api/health/`

Funcția `health()` returnează codul HTTP 200 și următorul răspuns JSON:

```json
{
    "status": "ok"
}
```

Acest endpoint permite verificarea disponibilității serviciului.

### E2.c – Restricționarea metodelor HTTP

Funcția `student_list()` utilizează decoratorul `@require_GET`, care permite doar cererile HTTP de tip GET.

Pentru o cerere POST care ajunge la această funcție, Django returnează codul HTTP 405 – Method Not Allowed.

### E2.d – Configurarea rutelor

Rutele serviciului sunt definite în fișierul `students/urls.py` și sunt incluse în configurația principală a proiectului prin `config/urls.py`.

| Metodă | Endpoint | Funcționalitate |
|---|---|---|
| GET | `/api/students/` | Returnează lista studenților. |
| GET | `/api/students/2/` | Returnează studentul cu ID 2. |
| GET | `/api/students/999/` | Returnează HTTP 404. |
| GET | `/api/health/` | Returnează starea serviciului. |
| POST | `/api/students/` | Returnează HTTP 405 la testarea restricției metodei. |

## E3 – Testarea serviciului REST

În fișierul `students/tests.py` sunt definite două teste automate.

Primul test verifică endpoint-ul care returnează lista studenților, iar al doilea test verifică statusul HTTP și conținutul JSON al endpoint-ului Health.

### Rularea testelor automate

Comanda utilizată:

```powershell
python manage.py test students
```

Rezultatul rulării verificate anterior:

```text
Ran 2 tests in 0.002s

OK
```

Ambele teste automate au trecut cu succes.

### Verificarea endpoint-urilor

Endpoint-urile GET pot fi verificate direct din browser după pornirea serverului Django.

Pentru verificarea metodei POST se utilizează Django Test Client:

```powershell
python manage.py shell -c "from django.conf import settings; from django.test import Client; settings.ALLOWED_HOSTS = ['testserver']; print(Client().post('/api/students/').status_code)"
```

Rezultatul verificării:

```text
405
```

### Rezultatele verificărilor proiectului

| Cerere HTTP | Cod HTTP | Rezultat |
|---|---|---|
| GET `/api/students/` | 200 | Lista studenților |
| GET `/api/students/2/` | 200 | Radu Ionescu |
| GET `/api/students/999/` | 404 | Student inexistent |
| GET `/api/health/` | 200 | `{"status": "ok"}` |
| POST `/api/students/` | 405 | Method Not Allowed |

Toate cele cinci verificări efectuate anterior au returnat rezultatele așteptate.

## E4 – Explicarea soluției

### 1. De ce este utilizată metoda GET pentru obținerea informațiilor despre studenți?

Metoda GET este utilizată pentru obținerea informațiilor de pe server fără modificarea datelor existente. În cadrul aplicației, aceasta permite consultarea listei studenților și a informațiilor despre un anumit student.

### 2. Care este diferența dintre HttpResponse și JsonResponse?

`HttpResponse` permite returnarea unui răspuns HTTP general, care poate conține text, HTML sau alte tipuri de conținut.

`JsonResponse` transformă automat datele Python în format JSON și setează tipul de conținut `application/json`.

### 3. Cum identifică Django funcția corespunzătoare unui URL?

Django compară URL-ul cererii cu rutele definite în lista `urlpatterns`.

Atunci când identifică prima rută corespunzătoare, execută funcția asociată și îi transmite parametrii extrași din URL.

### 4. De ce este returnat codul HTTP 404 pentru un student inexistent?

Codul HTTP 404 indică faptul că resursa solicitată nu a fost găsită pe server.

În acest proiect, codul este utilizat atunci când identificatorul primit nu corespunde niciunui student din lista `STUDENTS`.
