# Dicionario de Estruturas de Dados do Projeto
[Voltar ao indice](../index.md)
> Varredura automatica realizada em: 09/09/2026

## Tabela DBF: `apu5cd2`
> **Origem:** `apu5cd2` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLIENTE | N | 8 | 0 |
| COGCLI | C | 12 | 0 |
| CODIGO | C | 24 | 0 |
| ANO | N | 4 | 0 |
| MES | N | 2 | 0 |
| INTCOM | N | 7 | 0 |
| CLIENTE2 | N | 8 | 0 |
| COGCLI2 | C | 12 | 0 |
| CODIGO2 | C | 24 | 0 |
| INTCOM2 | N | 7 | 0 |
| CLIENT3 | N | 8 | 0 |
| COGCLI3 | C | 12 | 0 |
| CODIGO3 | C | 24 | 0 |
| INTCOM3 | N | 7 | 0 |
| JUNTO | C | 105 | 0 |
| JUNTOA | C | 30 | 0 |
| JUNTOB | C | 30 | 0 |
| JUNTOC | C | 30 | 0 |
| PERCOM | N | 7 | 2 |
| PERCOM2 | N | 7 | 2 |
| PERCOM3 | N | 7 | 2 |

**Indices vinculados:**
- Tag: `APU5CD2` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5cd2 {
        N CLIENTE
        C COGCLI
        C CODIGO
        N ANO
        N MES
        N INTCOM
        N CLIENTE2
        C COGCLI2
        C CODIGO2
        N INTCOM2
        N CLIENT3
        C COGCLI3
        C CODIGO3
        N INTCOM3
        C JUNTO
        C JUNTOA
        C JUNTOB
        C JUNTOC
        N PERCOM
        N PERCOM2
        N PERCOM3
    }
```

---
## Tabela DBF: `apu5em2`
> **Origem:** `apu5em2` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLI1 | N | 8 | 0 |
| CLI2 | N | 8 | 0 |
| COGCLI1 | C | 12 | 0 |
| COGCLI2 | C | 12 | 0 |
| JUNTO | C | 40 | 0 |
| PERCLI1 | N | 7 | 2 |
| PERCLI2 | N | 7 | 2 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |
| ANOMES | N | 6 | 0 |

**Indices vinculados:**
- Tag: `APU5EM21` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5em2 {
        N CLI1
        N CLI2
        C COGCLI1
        C COGCLI2
        C JUNTO
        N PERCLI1
        N PERCLI2
        N MES
        N ANO
        N ANOMES
    }
```

---
## Tabela DBF: `apu5emp`
> **Origem:** `apu5emp` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLIENTE | N | 8 | 0 |
| COGCLI | C | 12 | 0 |
| VALORTOT | N | 12 | 2 |
| PERCLI | N | 6 | 2 |
| PERPRO | N | 6 | 2 |
| INTPERC | N | 8 | 0 |
| ANO | N | 4 | 0 |
| MES | N | 2 | 0 |
| TGRUPO | C | 1 | 0 |
| LEXPORTA | L | 1 | 0 |
| VALOREXP | N | 12 | 2 |
| SUBGER | C | 3 | 0 |

**Indices vinculados:**
- Tag: `APU5EMP1` Expressao: `STR(CLIENTE,8)+STR(ANO,4)+STR(MES,2)`
- Tag: `APU5EMP2` Expressao: `STR(ANO,4)+STR(MES,2)+STR(PERCLI,7,2)`

```mermaid
erDiagram
    apu5emp {
        N CLIENTE
        C COGCLI
        N VALORTOT
        N PERCLI
        N PERPRO
        N INTPERC
        N ANO
        N MES
        C TGRUPO
        L LEXPORTA
        N VALOREXP
        C SUBGER
    }
```

---
## Tabela DBF: `apu5g`
> **Origem:** `apu5g` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLIENTE | N | 8 | 0 |
| COGCLI | C | 12 | 0 |
| GRUPO | C | 12 | 0 |
| CODIGO | C | 24 | 0 |
| NOME | C | 40 | 0 |
| ICM | N | 5 | 2 |
| PARTI | N | 8 | 2 |
| PPLAN | N | 8 | 4 |
| PPLANL | C | 1 | 0 |
| PPCAL | N | 8 | 4 |
| QTDDE | N | 8 | 0 |
| VALORMER | N | 10 | 2 |
| VALORTOT | N | 10 | 2 |
| PRECOM | N | 7 | 2 |
| PERCLI | N | 7 | 2 |
| PERLUC | N | 7 | 2 |
| VALLUC | N | 10 | 2 |
| DIFLUC | N | 7 | 2 |
| SUBGER | C | 2 | 0 |
| CLITOTPER | N | 7 | 2 |
| CLITOTVAL | N | 10 | 2 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |

**Indices vinculados:**
- Tag: `APU5G` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5g {
        N CLIENTE
        C COGCLI
        C GRUPO
        C CODIGO
        C NOME
        N ICM
        N PARTI
        N PPLAN
        C PPLANL
        N PPCAL
        N QTDDE
        N VALORMER
        N VALORTOT
        N PRECOM
        N PERCLI
        N PERLUC
        N VALLUC
        N DIFLUC
        C SUBGER
        N CLITOTPER
        N CLITOTVAL
        N MES
        N ANO
    }
```

---
## Tabela DBF: `apu5g2`
> **Origem:** `apu5g2` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLIENTE | N | 8 | 0 |
| COGCLI | C | 12 | 0 |
| CODIGO | C | 24 | 0 |
| NOME | C | 40 | 0 |
| PARTI | N | 6 | 2 |
| PPLAN | N | 9 | 4 |
| QTDDE | N | 12 | 0 |
| VALORMER | N | 12 | 2 |
| VALORTOT | N | 12 | 2 |
| PRECOM | N | 8 | 2 |
| PERCLI | N | 6 | 2 |
| INTCOM | N | 8 | 0 |
| INTCLI | N | 8 | 0 |
| JUNTO | C | 40 | 0 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |

**Indices vinculados:**
- Tag: `APU5G2` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5g2 {
        N CLIENTE
        C COGCLI
        C CODIGO
        C NOME
        N PARTI
        N PPLAN
        N QTDDE
        N VALORMER
        N VALORTOT
        N PRECOM
        N PERCLI
        N INTCOM
        N INTCLI
        C JUNTO
        N MES
        N ANO
    }
```

---
## Tabela DBF: `apu5g3`
> **Origem:** `apu5g3` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CLIENTE | N | 8 | 0 |
| COGCLI | C | 12 | 0 |
| CODIGO | C | 24 | 0 |
| NOME | C | 40 | 0 |
| PARTI | N | 6 | 2 |
| PPLAN | N | 9 | 4 |
| QTDDE | N | 12 | 0 |
| VALORMER | N | 12 | 2 |
| VALORTOT | N | 12 | 2 |
| PRECOM | N | 8 | 2 |
| PERCLI | N | 6 | 2 |
| INTCOM | N | 8 | 0 |
| INTCLI | N | 8 | 0 |
| JUNTO | C | 40 | 0 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |
| ORDEM | N | 2 | 0 |
| PERCLITOR | N | 6 | 2 |

**Indices vinculados:**
- Tag: `APU5G3` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5g3 {
        N CLIENTE
        C COGCLI
        C CODIGO
        C NOME
        N PARTI
        N PPLAN
        N QTDDE
        N VALORMER
        N VALORTOT
        N PRECOM
        N PERCLI
        N INTCOM
        N INTCLI
        C JUNTO
        N MES
        N ANO
        N ORDEM
        N PERCLITOR
    }
```

---
## Tabela DBF: `apu5g4`
> **Origem:** `apu5g4` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| JUNTO | C | 40 | 0 |
| PERLUC | N | 6 | 2 |
| INTPER | N | 6 | 0 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |

**Indices vinculados:**
- Tag: `APU5G4` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5g4 {
        C JUNTO
        N PERLUC
        N INTPER
        N MES
        N ANO
    }
```

---
## Tabela DBF: `apu5g5`
> **Origem:** `apu5g5` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| JUNTO | C | 40 | 0 |
| CODIGO | C | 24 | 0 |
| PERDIF | N | 7 | 2 |
| INTDIF | N | 7 | 0 |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |
| COGCLI | C | 15 | 0 |

**Indices vinculados:**
- Tag: `APU5G5` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5g5 {
        C JUNTO
        C CODIGO
        N PERDIF
        N INTDIF
        N MES
        N ANO
        C COGCLI
    }
```

---
## Tabela DBF: `apu5lin`
> **Origem:** `apu5lin` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ANO | N | 4 | 0 |
| SUBGER | C | 2 | 0 |
| PERFAT | N | 5 | 2 |
| VALORTOT | N | 12 | 2 |

**Indices vinculados:**
- Tag: `APU5LIN` Expressao: `STR(ANO,4)+SUBGER`

```mermaid
erDiagram
    apu5lin {
        N ANO
        C SUBGER
        N PERFAT
        N VALORTOT
    }
```

---
## Tabela DBF: `apu5tot`
> **Origem:** `apu5tot` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| MES | N | 2 | 0 |
| ANO | N | 4 | 0 |
| VALORTOT | N | 18 | 2 |
| VALOREXP | N | 18 | 2 |
| JUNTO | C | 7 | 0 |

**Indices vinculados:**
- Tag: `APU5TOT` Expressao: `STR(ANO,4)+STR(MES,2)`

```mermaid
erDiagram
    apu5tot {
        N MES
        N ANO
        N VALORTOT
        N VALOREXP
        C JUNTO
    }
```

---
