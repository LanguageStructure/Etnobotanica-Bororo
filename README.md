# Etnobotânica Bororo


Coleção de dados sobre as plantas conhecidas pelo povo bororo, seu manejo, e uso em seu território.

Para acessar o banco de dados, acesse: [Etnobotânica Bororo](https://boeenomoto.terradoc.org/pt/ethnobotany.html).

Os dados são mantidos na plataforma [Boe Eno Moto](https://boeenomoto.terradoc.org/). A fonte canônica é o arquivo [`data/ethnobotany.yaml`](https://github.com/plataformasindigenas/boeenomoto/blob/master/data/ethnobotany.yaml) do repositório [plataformasindigenas/boeenomoto](https://github.com/plataformasindigenas/boeenomoto); este repositório guarda uma cópia desses dados.

## Dados

A versão atual tem **302 registros** de plantas, com **57 famílias botânicas**.

+ [`data/ethnobotany.yaml`](data/ethnobotany.yaml): cópia do arquivo-fonte do Boe Eno Moto.
+ [`data/etnobotanica.html`](data/etnobotanica.html): tabela gerada a partir do YAML, para consulta no navegador.

Cada registro inclui (quando disponível):

+ Identificador (`id`)
+ Nome(s) no Brasil (ie remawy) (`name_portuguese`)
+ Nome(s) Bororo (Boe enogiegidae) (`name_indigenous`)
+ Nome científico (ie jokodo) (`scientific_name`)
+ Família (jebatodae) (`family`)
+ Uso bororo (inuba Boe erore ji) (`usage`)
+ Tipos de uso (`types_of_use`), por exemplo alimento, construção, artesanato, medicinal, ritual
+ Descrição do uso (`descriptions_of_use`)
+ Período de frutificação (kurodyreboe kurodyre kejewy jory) (`fruiting_period`)
+ Ambiente (kaiba rakody nowy kurudureboe jeture) (`environment`), por exemplo itura, boku, boe gigadu, pobo okwa
+ Abundância por aldeia (`abundance`), nos níveis *boe bokware*, *biagare*, *makare* e *maka jokodu kare*:
  + Piebaga
  + Korogedu Paru (Córrego Grande)
  + Tadarimana
  + Meruri
+ Imagem (`pic_link`), com crédito (`pic_credit`) e fonte (`pic_source`) quando a imagem vem de terceiros, como o iNaturalist

As imagens estão em [`static/images`](https://github.com/plataformasindigenas/boeenomoto/tree/master/static/images) no repositório do Boe Eno Moto.

## Livro

Um livro sobre a etnobotânica bororo está em preparação. O link será adicionado aqui quando estiver disponível.

## Editor

Fabrício Ferraz Gerardi

## Autores

+ Aldeias: Korogedu Paru, Piebaga, Tadarimana 
+ Fabrício Ferraz Gerardi

## Colaboradores

+ Mariel Kujibo Ekureu
+ Pablo Rudnei Alves Joware Ereia

## Citar

Ferraz Gerardi, Fabrício. (2024). LanguageStructure/Etnobotanica-Bororo: Versão inicial (v0.2). Zenodo. [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.13953064.svg)](https://doi.org/10.5281/zenodo.13953064)

