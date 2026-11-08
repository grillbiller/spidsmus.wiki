# QR-koder og scanning

## Print QR-koder

Generér QR-koder fra adminpanelet, mens den ønskede session er aktiv. Antallet, der printes, må ikke overstige sessionens QR-antal.

Hver kode indeholder et sessions-ID og et nummer i formatet:

```text
SPIDSMUS:<session-id>:<nummer>
```

Brug printfunktionen; opret eller redigér ikke QR-strengene manuelt.

## Validering

Serveren accepterer kun QR-koder med den aktive sessions ID og et nummer mellem 1 og sessionens QR-antal. Tilfældige koder, koder fra andre sessioner og allerede indscannede koder giver ikke en ny registrering.

Det betyder også, at gamle printark ikke virker efter start af en ny session. Genoptag den oprindelige session, hvis dens QR-koder fortsat skal bruges.

## Scanner

Deltagere åbner scannerlinket fra scoreboardets start-QR. Kameraet kræver browseradgang og HTTPS. Hvis kameraet ikke starter, skal kameratilladelsen kontrolleres i browseren.
