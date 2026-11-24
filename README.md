# Pizzeria-Verwaltung – abgesichertes REST-Backend mit FastAPI

Teamprojekt im Modul **Software Engineering** an der Hochschule Karlsruhe (HKA), Wintersemester 2026/27.

Ziel war ein **produktionsnahes, abgesichertes REST-Backend** für die Verwaltung von Pizzerien – mit sauberer Schichtenarchitektur, rollenbasierter Zugriffskontrolle über Keycloak, verschlüsselter Datenbankanbindung und automatisierten Tests.

---

## Features

- **REST-API** zum Abrufen, Anlegen und Ändern von Pizzerien (getrennte Read- und Write-Router)
- **Login & Rollen** über Keycloak (OAuth2 / OpenID Connect) – geschützte Endpunkte nur mit gültigem JWT Bearer Token
- **Verschlüsselte Kommunikation** – HTTPS/TLS für die API und SSL für die PostgreSQL-Verbindung
- **Containerisierte Infrastruktur** – PostgreSQL und Keycloak per Docker Compose, inkl. persistenter Volumes, Init-Skripten und Healthchecks
- **Automatisierte Integrationstests** mit pytest, inkl. Token-Login und Prüfung der HTTP-Statuscodes

## Tech-Stack

| Bereich | Technologien |
|---|---|
| Sprache | Python (mit strikten Type Hints) |
| Web-Framework | FastAPI, Uvicorn |
| Datenbank | PostgreSQL (SSL/TLS) |
| Security | Keycloak, OAuth2 / OpenID Connect, JWT, OpenSSL |
| Infrastruktur | Docker, Docker Compose (Networks, Volumes, Secrets, Healthchecks) |
| Qualität & Tests | pytest, requests, Ruff (Linter & Formatter), Bruno (API-Client) |

## Architektur

Die Anwendung ist in drei Schichten aufgeteilt:

```
Router (REST-Endpunkte)   →  nimmt HTTP-Anfragen entgegen, prüft Token & Rollen
        ↓
Service (Geschäftslogik)  →  fachliche Regeln, Validierung
        ↓
Repository (Datenzugriff) →  Zugriff auf PostgreSQL
```

Keycloak übernimmt die Authentifizierung: Der Client holt sich über `/auth/token` ein JWT, das bei jedem geschützten Aufruf im `Authorization`-Header mitgeschickt wird.

## Schnellstart

**Voraussetzungen:** Python 3.x, [uv](https://docs.astral.sh/uv/) als Projektmanager, Docker und Docker Compose

```bash
# 1. Repository klonen
git clone https://github.com/Awweee/swe-gruppenarbeit.git
cd swe-gruppenarbeit

# 2. Abhängigkeiten aus pyproject.toml installieren (legt automatisch .venv an)
uv sync --all-groups

# 3. Backend-Server starten: PostgreSQL, Keycloak und Mailpit
cd extras/compose/backend
docker compose up

# 4. In einem zweiten Terminal (im Projektverzeichnis) den Applikationsserver starten
uv run pizzeria
```

Alle Abhängigkeiten sind in `pyproject.toml` definiert; der Startbefehl in Schritt 4 entspricht dem Eintrag unter `[project.scripts]`. Die Konfiguration der Anwendung liegt in `app.toml`, die TLS-Zertifikate (`server.crt` / `server.key`) werden für HTTPS und die verschlüsselte Datenbankverbindung benötigt. Hinweise zur Einrichtung der einzelnen Backend-Server stehen in den `ReadMe.md`-Dateien unter `extras/compose/`.

## API-Beispiele

**Token holen**
```http
POST /auth/token
Content-Type: application/json

{ "username": "admin", "password": "..." }
```

**Pizzeria abrufen** (geschützt)
```http
GET /rest/{pizzeria_id}
Authorization: Bearer <token>
```

**Pizzeria anlegen** (geschützt)
```http
POST /rest
Authorization: Bearer <token>
Content-Type: application/json
```

Eine vollständige Sammlung aller Requests liegt als **Bruno-Collection** unter `extras/bruno/`.

## Tests & Codequalität

```bash
# Unit- und Integrationstests (Backend-Server und Appserver müssen laufen)
uv run pytest

# Linting und Formatierung
ruff check src tests
ruff format src tests
```

Die Integrationstests melden sich automatisch über Keycloak an und prüfen die geschützten Endpunkte inklusive der HTTP-Statuscodes.
