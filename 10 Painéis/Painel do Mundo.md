---
tipo: indice
up: "[[00 Início]]"
tags:
  - indice
---

# Painel do Mundo
*Tabelas que se montam sozinhas a partir das propriedades das notas (plugin **Dataview**). Quando uma nota muda, a tabela muda junto.*

## Povos e a fé de cada um
```dataview
TABLE WITHOUT ID file.link AS "Povo", origem AS "Origem", chegada AS "Chegada", divindade AS "Divindade", perigo AS "Perigo ao viajante"
FROM "02 Povos"
SORT origem ASC, file.name ASC
```

## Os vinte arautos
```dataview
TABLE WITHOUT ID file.link AS "Arauto", conceito AS "Conceito", corrente AS "Corrente"
FROM "09 Divindades/Arautos"
SORT corrente ASC, file.name ASC
```

## Personagens
```dataview
TABLE WITHOUT ID file.link AS "Personagem", povo AS "Povo", titulo AS "Título", epoca AS "Época", estado AS "Estado"
FROM "03 Personagens"
SORT file.name ASC
```

## Bestiário por perigo
```dataview
TABLE WITHOUT ID file.link AS "Criatura", perigo AS "Perigo", habitat AS "Habitat"
FROM "06 Bestiário"
SORT perigo DESC
```

## Lugares por região
```dataview
TABLE WITHOUT ID file.link AS "Lugar", regiao AS "Região", estado AS "Estado"
FROM "01 Mundo"
WHERE tipo = "lugar"
SORT regiao ASC
```

## Facções e casas
```dataview
TABLE WITHOUT ID file.link AS "Facção", subtipo AS "Tipo", povo AS "Povo", sede AS "Sede", lider AS "Líder"
FROM "04 Facções"
SORT subtipo ASC, file.name ASC
```

## Fontes
```dataview
TABLE WITHOUT ID file.link AS "Documento", responsavel AS "No grupo", autor_no_mundo AS "Autor no mundo"
FROM "07 Fontes"
WHERE tipo = "fonte"
```

## Decisões do mestre registradas
```dataview
LIST FROM "" WHERE contains(fonte, "Decisão do Breno")
```
