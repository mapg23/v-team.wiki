Databasen är en MariaDB databas som körs via en docker container som endast pratar med res-apin via procedures enligt lager arkitekturen

## ER Modell av databasen
![alt](<img width="821" height="422" alt="db_er" src="https://github.com/user-attachments/assets/ea7be81c-e26c-4c5b-a6c4-f26e22419f20" />)


## Relationer

* Varje användare kan ha ett eller flera kort, 1 ⇔ N
* Varje användare kan ha en eller flera transaktioner, 1 ⇔ N
* En scooter kan ha en eller flera transaktioner, 1 ⇔ N
* Varje användare kan använda en eller flera scootrar, 1 ⇔ N
* En stad kan ha en eller flera parkeringar, 1 ⇔ N
* En stad kan ha en eller flera laddstationer, 1 ⇔ N

