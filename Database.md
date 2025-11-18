Databasen är en MariaDB databas som körs via en docker container som endast pratar med res-apin via procedures enligt lager arkitekturen

## ER Modell av databasen

![alt](./assets/db_er.png)

## Relationer

- Varje användare kan ha ett eller flera kort, 1 ⇔ N
- Varje användare kan ha en eller flera transaktioner, 1 ⇔ N
- En scooter kan ha en eller flera transaktioner, 1 ⇔ N
- Varje användare kan använda en eller flera scootrar, 1 ⇔ N
- En stad kan ha en eller flera parkeringar, 1 ⇔ N
- En stad kan ha en eller flera laddstationer, 1 ⇔ N
