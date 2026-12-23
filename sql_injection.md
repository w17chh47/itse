Name:
- Cedric Schmid

Klasse:

- 5AHITS

Datum:

- 23.12.2026

[Aufgabenstellung](https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lecture/05_sqli_task_tracker.html)

# Übung  2.1 (Resource ID)

GUID bei `holidayhackchallenge.com` nicht benötigt

# Übung  2.3 (Login-Bypass)
## Gegebene Hints

- The username field checks itself carefully. The password field is far more trusting. See what happens when you make the database say yes no matter what you typed.
- Sometimes you can't easily use -- in SQL injection without balancing other parts of the query. Balancing the quotes without using -- may be your easiest option.
- The sign-up form tells you if a username is already taken. Maybe there's a way to use that with the list of elf names?
- A search filter built from raw input can be bent to look past its intended boundary. Think about what else lives in that same table.

Aus der Liste der Elfennamen war `angel` der einzige existierende Nutzer, wie bei der Registrierung ersichtlich war.

Höchstwahrscheinlich ist der Query für den Login auf diese oder eine ähnliche Art aufgebaut:

`SELECT * FROM users WHERE username = '$user' AND password = '$password'`

also sollte `$password` zu `' OR '1'='1` werden, damit die Anführungszeichen richtig geschlossen werden.

-> `SELECT * FROM users WHERE username = 'angel' AND password = '' OR '1'='1'`

<img width="884" height="386" alt="1" src="https://github.com/user-attachments/assets/6f05f0b0-ac81-4fbc-9bbf-5b5285ad4f8c" />

<img width="837" height="525" alt="2" src="https://github.com/user-attachments/assets/ea28aa7d-a24b-4d48-8f23-e92c7496f868" />

# Übung  2.4 (Fremde Aufgabenliste)

Während dem Ausprobieren verschiedener SQL-Queries kamen unbeabsichtigt beim Löschen von Zeichen auf einmal andere, neue Ergebnisse hinzu, ein Blick in die Devtools zeigte die Flag und verschiedene User.

<img width="730" height="594" alt="3" src="https://github.com/user-attachments/assets/ff39977b-8978-4df3-8ae1-2f0452bd657c" />

<img width="467" height="441" alt="4" src="https://github.com/user-attachments/assets/c914fcf7-606d-46aa-89e6-e65402f6e9ab" />

Flag: `HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}`

Input: `' OR '1`

Der Query muss auf diese Weise aufgebaut sein, die Datenbank evaluiert `1%` als True, weshalb der Input funktionierte.

`SELECT * FROM tasks WHERE user_id = 1 AND item LIKE '%' OR '1%'`

# Übung  2.5 (Gegenmaßnahmen)

## SQL-Querys

`SELECT * FROM users WHERE username = 'angel' AND password = '' OR '1'='1'`

`AND` hat Vorrang vor `OR`, `'1'='1'` ist immer wahr

`SELECT * FROM tasks WHERE user_id = 1 AND item LIKE '%' OR '1%'`

`AND` hat Vorrang vor `OR`, `'1%'` entspricht True

## Sicherheitsmaßnahme

Javascript ist keine Sicherheitsmaßnahme, da der Code am Gerät des Benutzers ausgeführt wird und durch den Benutzer modifiziert und umgangen werden kann. Mangelhafte serverseitige Prüfung ermöglichte die Injection beim Passwort und bei der Suche. 

## Prepared Statements

Bei Prepared Statements werden SQL-Befehle und Input logisch getrennt 

```python
query = "SELECT * FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

## Zugriffskontrolle

Authentifizierung überprüft wer man ist, und Autorisierung überprüft was man tun darf. Der Login überprüfte nicht das Passwort und die Suche war ebenfalls anfällig auf SQL-Injections, durch die Nicht-Verwendung von Prepared Statements.
