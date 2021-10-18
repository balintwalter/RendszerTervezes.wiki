A Driver osztály azt a célt szolgálja, hogy megvalósítsa az autóvezető funkcióit és tárolja a hozzájuk tartozó [Autókat](Car)

| Láthatóság | Típus | Tulajdonság | Get | Set|  Leírás|
|-----|-----|-----|-----|-----|-----|
| private | Integer| DriverID | X| - |  cell|
| private | String| FullName | X| X|  cell |
| private | Date| CreatedOn | X| - |  Leírás|
| private | Integer| CountryCode | X | X |  Leírás|
| private | String| LicenseNumber | X | X |  Leírás|
| private | List<[Car](Car)>| LicenseNumber | X | Set| A Driverhez tartozó autók listája|

Funkciók:

[Létrehozás](Create new Driver page)

Módosítás

Logikai törlés

Listázás

Olvasás
