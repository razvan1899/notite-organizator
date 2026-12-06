<div align="center">

# Roast

**Aplicație de notițe și organizator personal**

`Proiect de planificare` · `Android \& iOS`

[Prototip Figma](https://www.figma.com/design/7HslYSZAfrKOItk4ITzYHT/Untitled?node-id=0-1&t=NOXS0HCdRz2z2xpo-1) · [Document SRS](docs/SRS.md) · [Studiu individual](docs/Studiu_individual.docx)

</div>

\---

## Despre proiect

Roast este conceptul unei aplicații mobile pentru crearea, organizarea și partajarea notițelor. Aplicația este gândită pentru elevi, studenți, angajați și persoane care vor să își organizeze mai ușor activitățile zilnice.

Acest repository conține documentația și prototipul aplicației.

## Prototipul interfeței

Interfața folosește nuanțe calde de maro, bej și verde deschis, cu accent pe simplitate și lizibilitate.

<table>
  <tr>
    <th align="center">Acasă</th>
    <th align="center">Notițe</th>
  </tr>
  <tr>
    <td align="center"><img src="figma/acasa.png" alt="Ecranul principal Roast" width="300"></td>
    <td align="center"><img src="figma/meniu\_notite.png" alt="Meniul de notițe Roast" width="300"></td>
  </tr>
  <tr>
    <td>Planul zilei, sarcini și notița recentă.</td>
    <td>Căutare, categorii și colecția de notițe.</td>
  </tr>
</table>

[Deschide prototipul în Figma](https://www.figma.com/design/7HslYSZAfrKOItk4ITzYHT/Untitled?node-id=0-1&t=NOXS0HCdRz2z2xpo-1)

## Funcționalități planificate

* Crearea, editarea și organizarea notițelor pe categorii.
* Gestionarea sarcinilor și a notificărilor din planul zilei.
* Căutarea notițelor și fixarea celor importante.
* Partajarea notițelor cu drepturi de citire sau editare.
* Funcționarea offline și sincronizarea cu cloudul.
* Protejarea conținutului prin criptare AES-256 și transmitere prin HTTPS.

## Diagrame UML

|Diagramă|Descriere|Fișiere|
|-|-|-|
|Use Case|Crearea, editarea și partajarea notițelor|[Imagine](docs/uml/usecase.png) · [PlantUML](docs/uml/usecase.puml)|
|Activity|Salvarea locală și sincronizarea cu cloudul|[Imagine](docs/uml/activity.png) · [PlantUML](docs/uml/activity.puml)|

## Documentație

* [Studiul individual (.docx)](docs/Studiu_individual.docx)
* [SRS – 14 cerințe funcționale și 12 cerințe nefuncționale](docs/SRS.md)
* [Diagrame UML](docs/uml/)
* [Capturi și link Figma](figma/)

<details>
<summary>Structura repository-ului</summary>

```text
notite-organizator/
├── README.md
├── docs/
│   ├── Studiu\_individual.docx
│   ├── SRS.md
│   └── uml/
│       ├── usecase.puml
│       ├── usecase.png
│       ├── activity.puml
│       └── activity.png
└── figma/
    ├── acasa.png
    ├── meniu\_notite.png
    └── link\_figma.txt
```

</details>

\---

<div align="center">

**Roast · Studiu individual nr. 1**  
Planificarea creării aplicației · CEITI · 2026  
[razvan1899](https://github.com/razvan1899)

</div>

