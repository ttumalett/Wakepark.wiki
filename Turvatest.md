**Turvariski analüüs**

* Sisse logitud kasutaja ei pääse ligi lehekülgedele, kuhu on ligipääs sisse logitud töötajal. Nt. sisselogitud töötaja näeb uue kasutaja registreerimise lehte lingil http://localhost:9000/#/register, aga sisselogitud kasutaja ei pääse sellele lehele vastava lingiga ligi.
* Samuti sisse logitud töötaja ei saa ligipääsu sisse logitud kasutajaga samadele lehekülgedele.
* Registreerimisvormi ei saa sisestada scripti. Nt. katsetus: <b> tagide vahel uusKasutaja ei kuva leheküljel uue kasutaja kasutajanime bold tekstistiilis.
* On oht, et üks kasutaja näeb teise kasutaja andmeid. Selle kontrolli saame teha hiljem, kui meie projektis on kasutaja sisselogimisel sessioon realiseeritud.
