# Urban Grocers — API Test Automation (pytest + requests)

Automated API tests for the **Urban Grocers** grocery-delivery app, written in Python with **pytest** and **requests**.
Project from the TripleTen QA Engineer bootcamp.

## What is tested

Endpoint: `POST /api/v1/kits` — validation of the kit `name` field.
Each test first creates a new user with `POST /api/v1/users` to get an auth token, then creates a kit with that token.

| # | Check | Input | Expected result |
|---|-------|-------|-----------------|
| 1 | Minimum length | 1 character | 201 Created, same `name` in the response |
| 2 | Maximum length | 511 characters | 201 Created, same `name` in the response |
| 3 | Below minimum | empty string | 400 Bad Request |
| 4 | Above maximum | 512 characters | 400 Bad Request |
| 5 | Special characters | symbols in the name | 201 Created |
| 6 | Spaces | name with spaces | 201 Created |
| 7 | Numbers | digits in the name | 201 Created |
| 8 | Missing field | no `name` in the body | 400 Bad Request |
| 9 | Wrong data type | `name` sent as a number | 400 Bad Request |

## Approach

- Test design with **boundary value analysis** (0, 1, 511, 512 characters) and **equivalence partitioning** (allowed and forbidden character types).
- Positive tests check the status code **and** that the response body returns the same `name` that was sent.
- Negative tests check that the API rejects the request with 400.
- Some tests are expected to fail: they mark cases where the API behaves differently from the requirements checklist.

## Project structure

| File | Purpose |
|------|---------|
| `configuration.py` | Server URL and endpoint paths |
| `data.py` | Request headers and test bodies |
| `sender_stand_request.py` | Functions that send the HTTP requests |
| `create_kit_name_kit_test.py` | The 9 tests and their positive/negative assert helpers |

## How to run

```bash
pip install pytest requests
# start the practice server and set its URL in configuration.py (URL_SERVICE)
pytest -v
```

**Stack:** Python 3 · pytest · requests · REST API · JSON

---

## Versión en español

# Pruebas para el campo name al crear un kit en Urban Grocers
- Necesitas tener instalados los paquetes pytest y requests para ejecutar las pruebas.
- Antes de ejecutarlas, inicia el servidor de práctica y pon su URL en `configuration.py`.
- Ejecuta todas las pruebas con el comando `pytest`.
- Algunas pruebas pueden fallar: es un comportamiento esperado de la API.
