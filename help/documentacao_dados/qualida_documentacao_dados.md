# Dicionario de Estruturas de Dados do Projeto
[Voltar ao indice](../index.md)
> Varredura automatica realizada em: 09/09/2026

## Tabela DBF: `ac2`
> **Origem:** `ac2` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| DATA | D | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| AMOSTRA | C | 25 | 0 |
| INSTRU | C | 8 | 0 |
| DESCII | C | 40 | 0 |
| CARAC | C | 40 | 0 |
| SUMX | N | 12 | 4 |
| MEDX | N | 9 | 4 |
| SUMR | N | 9 | 4 |
| MEDR | N | 8 | 4 |
| MIN | N | 9 | 4 |
| MAX | N | 9 | 4 |
| X01 | N | 9 | 4 |
| X02 | N | 9 | 4 |
| X03 | N | 9 | 4 |
| X04 | N | 9 | 4 |
| X05 | N | 9 | 4 |
| X06 | N | 9 | 4 |
| X07 | N | 9 | 4 |
| X08 | N | 9 | 4 |
| X09 | N | 9 | 4 |
| X10 | N | 9 | 4 |
| X11 | N | 9 | 4 |
| X12 | N | 9 | 4 |
| X13 | N | 9 | 4 |
| X14 | N | 9 | 4 |
| X15 | N | 9 | 4 |
| X16 | N | 9 | 4 |
| X17 | N | 9 | 4 |
| X18 | N | 9 | 4 |
| X19 | N | 9 | 4 |
| X20 | N | 9 | 4 |
| X21 | N | 9 | 4 |
| X22 | N | 9 | 4 |
| X23 | N | 9 | 4 |
| X24 | N | 9 | 4 |
| X25 | N | 9 | 4 |
| X26 | N | 9 | 4 |
| X27 | N | 9 | 4 |
| X28 | N | 9 | 4 |
| X29 | N | 9 | 4 |
| X30 | N | 9 | 4 |
| R01 | N | 8 | 4 |
| R02 | N | 8 | 4 |
| R03 | N | 8 | 4 |
| R04 | N | 8 | 4 |
| R05 | N | 8 | 4 |
| R06 | N | 8 | 4 |
| R07 | N | 8 | 4 |
| R08 | N | 8 | 4 |
| R09 | N | 8 | 4 |
| R10 | N | 8 | 4 |
| R11 | N | 8 | 4 |
| R12 | N | 8 | 4 |
| R13 | N | 8 | 4 |
| R14 | N | 8 | 4 |
| R15 | N | 8 | 4 |
| R16 | N | 8 | 4 |
| R17 | N | 8 | 4 |
| R18 | N | 8 | 4 |
| R19 | N | 8 | 4 |
| R20 | N | 8 | 4 |
| R21 | N | 8 | 4 |
| R22 | N | 8 | 4 |
| R23 | N | 8 | 4 |
| R24 | N | 8 | 4 |
| R25 | N | 8 | 4 |
| R26 | N | 8 | 4 |
| R27 | N | 8 | 4 |
| R28 | N | 8 | 4 |
| R29 | N | 8 | 4 |
| R30 | N | 8 | 4 |
| SIGMA | N | 12 | 6 |
| PP | N | 10 | 4 |
| PPKA | N | 10 | 4 |
| PPKB | N | 10 | 4 |
| PPK | N | 10 | 4 |
| ACD | N | 8 | 0 |
| LIC | N | 9 | 4 |
| LSC | N | 9 | 4 |
| RMAX | N | 8 | 4 |
| RMIN | N | 8 | 4 |
| XMAX | N | 9 | 4 |
| XMIN | N | 9 | 4 |
| DESV | N | 8 | 4 |
| ELANUM | N | 8 | 0 |
| ELANOM | C | 40 | 0 |
| ELADAT | D | 8 | 0 |
| RESNUM | N | 8 | 0 |
| RESNOM | C | 40 | 0 |
| RESDAT | D | 8 | 0 |
| FORAE | N | 2 | 0 |
| FORAX | N | 2 | 0 |
| FORAR | N | 2 | 0 |
| RLSC | N | 8 | 4 |
| MODAX | N | 9 | 4 |
| MODAR | N | 8 | 4 |
| MEDIX | N | 9 | 4 |
| MEDIR | N | 8 | 4 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| OPERACAO | C | 70 | 0 |
| REVD | C | 5 | 0 |
| DATAR | D | 8 | 0 |
| DISTNOR | C | 1 | 0 |
| OBS | C | 40 | 0 |

**Indices vinculados:**
- Tag: `ACP` Expressao: `ACP`
- Tag: `ACD` Expressao: `ACD`

```mermaid
erDiagram
    ac2 {
        N ACP
        D DATA
        N CLIENTE
        C CLINOME
        C DESENHO
        C DESCRI
        C AMOSTRA
        C INSTRU
        C DESCII
        C CARAC
        N SUMX
        N MEDX
        N SUMR
        N MEDR
        N MIN
        N MAX
        N X01
        N X02
        N X03
        N X04
        N X05
        N X06
        N X07
        N X08
        N X09
        N X10
        N X11
        N X12
        N X13
        N X14
        N X15
        N X16
        N X17
        N X18
        N X19
        N X20
        N X21
        N X22
        N X23
        N X24
        N X25
        N X26
        N X27
        N X28
        N X29
        N X30
        N R01
        N R02
        N R03
        N R04
        N R05
        N R06
        N R07
        N R08
        N R09
        N R10
        N R11
        N R12
        N R13
        N R14
        N R15
        N R16
        N R17
        N R18
        N R19
        N R20
        N R21
        N R22
        N R23
        N R24
        N R25
        N R26
        N R27
        N R28
        N R29
        N R30
        N SIGMA
        N PP
        N PPKA
        N PPKB
        N PPK
        N ACD
        N LIC
        N LSC
        N RMAX
        N RMIN
        N XMAX
        N XMIN
        N DESV
        N ELANUM
        C ELANOM
        D ELADAT
        N RESNUM
        C RESNOM
        D RESDAT
        N FORAE
        N FORAX
        N FORAR
        N RLSC
        N MODAX
        N MODAR
        N MEDIX
        N MEDIR
        N SEQ
        N SSQ
        C OPERACAO
        C REVD
        D DATAR
        C DISTNOR
        C OBS
    }
```

---
## Tabela DBF: `acd`
> **Origem:** `acd` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACD | N | 8 | 0 |
| DATA | D | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| INSTRU | C | 5 | 0 |
| DESCII | C | 25 | 0 |
| CARAC | C | 40 | 0 |
| MIN | N | 9 | 4 |
| MAX | N | 9 | 4 |
| CONV | L | 1 | 0 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| OPERACAO | C | 70 | 0 |
| DATAR | D | 8 | 0 |
| REVD | C | 5 | 0 |

**Indices vinculados:**
- Tag: `ACD` Expressao: `ACD`

```mermaid
erDiagram
    acd {
        N ACD
        D DATA
        N CLIENTE
        C CLINOME
        C DESENHO
        C DESCRI
        C INSTRU
        C DESCII
        C CARAC
        N MIN
        N MAX
        L CONV
        N SEQ
        N SSQ
        C OPERACAO
        D DATAR
        C REVD
    }
```

---
## Tabela DBF: `acdi`
> **Origem:** `acdi` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACD | N | 8 | 0 |
| VAL01 | N | 9 | 4 |
| VAL02 | N | 9 | 4 |
| VAL03 | N | 9 | 4 |
| VAL04 | N | 9 | 4 |
| VAL05 | N | 9 | 4 |
| MEDX | N | 9 | 4 |
| VALR | N | 9 | 4 |
| DATA | D | 8 | 0 |
| HORA | N | 5 | 2 |
| ACP | N | 8 | 0 |
| AEP | N | 8 | 0 |
| ORDEM | N | 3 | 0 |
| LIC | N | 9 | 4 |
| LSC | N | 9 | 4 |

**Indices vinculados:**
- Tag: `ACDI` Expressao: `ACD`
- Tag: `ACDI-2` Expressao: `STR(ACD,8)+DTOS(DATA)+STR(HORA,5,2)`
- Tag: `ACDI-3` Expressao: `ACP`
- Tag: `ACDI-4` Expressao: `AEP`

```mermaid
erDiagram
    acdi {
        N ACD
        N VAL01
        N VAL02
        N VAL03
        N VAL04
        N VAL05
        N MEDX
        N VALR
        D DATA
        N HORA
        N ACP
        N AEP
        N ORDEM
        N LIC
        N LSC
    }
```

---
## Tabela DBF: `acp`
> **Origem:** `acp` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| DATA | D | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| AMOSTRA | C | 25 | 0 |
| INSTRU | C | 8 | 0 |
| DESCII | C | 40 | 0 |
| CARAC | C | 40 | 0 |
| SUMX | N | 12 | 4 |
| MEDX | N | 9 | 4 |
| SUMR | N | 9 | 4 |
| MEDR | N | 8 | 4 |
| MIN | N | 9 | 4 |
| MAX | N | 9 | 4 |
| X01 | N | 9 | 4 |
| X02 | N | 9 | 4 |
| X03 | N | 9 | 4 |
| X04 | N | 9 | 4 |
| X05 | N | 9 | 4 |
| X06 | N | 9 | 4 |
| X07 | N | 9 | 4 |
| X08 | N | 9 | 4 |
| X09 | N | 9 | 4 |
| X10 | N | 9 | 4 |
| X11 | N | 9 | 4 |
| X12 | N | 9 | 4 |
| X13 | N | 9 | 4 |
| X14 | N | 9 | 4 |
| X15 | N | 9 | 4 |
| X16 | N | 9 | 4 |
| X17 | N | 9 | 4 |
| X18 | N | 9 | 4 |
| X19 | N | 9 | 4 |
| X20 | N | 9 | 4 |
| X21 | N | 9 | 4 |
| X22 | N | 9 | 4 |
| X23 | N | 9 | 4 |
| X24 | N | 9 | 4 |
| X25 | N | 9 | 4 |
| X26 | N | 9 | 4 |
| X27 | N | 9 | 4 |
| X28 | N | 9 | 4 |
| X29 | N | 9 | 4 |
| X30 | N | 9 | 4 |
| R01 | N | 8 | 4 |
| R02 | N | 8 | 4 |
| R03 | N | 8 | 4 |
| R04 | N | 8 | 4 |
| R05 | N | 8 | 4 |
| R06 | N | 8 | 4 |
| R07 | N | 8 | 4 |
| R08 | N | 8 | 4 |
| R09 | N | 8 | 4 |
| R10 | N | 8 | 4 |
| R11 | N | 8 | 4 |
| R12 | N | 8 | 4 |
| R13 | N | 8 | 4 |
| R14 | N | 8 | 4 |
| R15 | N | 8 | 4 |
| R16 | N | 8 | 4 |
| R17 | N | 8 | 4 |
| R18 | N | 8 | 4 |
| R19 | N | 8 | 4 |
| R20 | N | 8 | 4 |
| R21 | N | 8 | 4 |
| R22 | N | 8 | 4 |
| R23 | N | 8 | 4 |
| R24 | N | 8 | 4 |
| R25 | N | 8 | 4 |
| R26 | N | 8 | 4 |
| R27 | N | 8 | 4 |
| R28 | N | 8 | 4 |
| R29 | N | 8 | 4 |
| R30 | N | 8 | 4 |
| SIGMA | N | 12 | 6 |
| PP | N | 10 | 4 |
| PPKA | N | 10 | 4 |
| PPKB | N | 10 | 4 |
| PPK | N | 10 | 4 |
| ACD | N | 8 | 0 |
| LIC | N | 9 | 4 |
| LSC | N | 9 | 4 |
| RMAX | N | 8 | 4 |
| RMIN | N | 8 | 4 |
| XMAX | N | 9 | 4 |
| XMIN | N | 9 | 4 |
| DESV | N | 8 | 4 |
| ELANUM | N | 8 | 0 |
| ELANOM | C | 40 | 0 |
| ELADAT | D | 8 | 0 |
| RESNUM | N | 8 | 0 |
| RESNOM | C | 40 | 0 |
| RESDAT | D | 8 | 0 |
| FORAE | N | 2 | 0 |
| FORAX | N | 2 | 0 |
| FORAR | N | 2 | 0 |
| RLSC | N | 8 | 4 |
| MODAX | N | 9 | 4 |
| MODAR | N | 8 | 4 |
| MEDIX | N | 9 | 4 |
| MEDIR | N | 8 | 4 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| OPERACAO | C | 70 | 0 |
| REVD | C | 5 | 0 |
| DATAR | D | 8 | 0 |
| DISTNOR | C | 1 | 0 |
| OBS | C | 40 | 0 |

**Indices vinculados:**
- Tag: `ACP` Expressao: `ACP`
- Tag: `ACD` Expressao: `ACD`

```mermaid
erDiagram
    acp {
        N ACP
        D DATA
        N CLIENTE
        C CLINOME
        C DESENHO
        C DESCRI
        C AMOSTRA
        C INSTRU
        C DESCII
        C CARAC
        N SUMX
        N MEDX
        N SUMR
        N MEDR
        N MIN
        N MAX
        N X01
        N X02
        N X03
        N X04
        N X05
        N X06
        N X07
        N X08
        N X09
        N X10
        N X11
        N X12
        N X13
        N X14
        N X15
        N X16
        N X17
        N X18
        N X19
        N X20
        N X21
        N X22
        N X23
        N X24
        N X25
        N X26
        N X27
        N X28
        N X29
        N X30
        N R01
        N R02
        N R03
        N R04
        N R05
        N R06
        N R07
        N R08
        N R09
        N R10
        N R11
        N R12
        N R13
        N R14
        N R15
        N R16
        N R17
        N R18
        N R19
        N R20
        N R21
        N R22
        N R23
        N R24
        N R25
        N R26
        N R27
        N R28
        N R29
        N R30
        N SIGMA
        N PP
        N PPKA
        N PPKB
        N PPK
        N ACD
        N LIC
        N LSC
        N RMAX
        N RMIN
        N XMAX
        N XMIN
        N DESV
        N ELANUM
        C ELANOM
        D ELADAT
        N RESNUM
        C RESNOM
        D RESDAT
        N FORAE
        N FORAX
        N FORAR
        N RLSC
        N MODAX
        N MODAR
        N MEDIX
        N MEDIR
        N SEQ
        N SSQ
        C OPERACAO
        C REVD
        D DATAR
        C DISTNOR
        C OBS
    }
```

---
## Tabela DBF: `acpr`
> **Origem:** `acpr` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| VALOR | N | 12 | 4 |
| QTDE | N | 2 | 0 |
| TOTAL | N | 15 | 4 |

**Indices vinculados:**
- Tag: `ACPVALOR` Expressao: `STR(ACP,8)+STR(VALOR,10,4)`
- Tag: `ACP` Expressao: `ACP`

```mermaid
erDiagram
    acpr {
        N ACP
        N VALOR
        N QTDE
        N TOTAL
    }
```

---
## Tabela DBF: `acpx`
> **Origem:** `acpx` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| VALOR | N | 12 | 4 |
| QTDE | N | 2 | 0 |
| TOTAL | N | 15 | 4 |

**Indices vinculados:**
- Tag: `ACPVALOR` Expressao: `STR(ACP,8)+STR(VALOR,10,4)`
- Tag: `ACP` Expressao: `ACP`

```mermaid
erDiagram
    acpx {
        N ACP
        N VALOR
        N QTDE
        N TOTAL
    }
```

---
## Tabela DBF: `aepr`
> **Origem:** `aepr` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| VALOR | N | 12 | 4 |
| QTDE | N | 2 | 0 |
| TOTAL | N | 15 | 4 |

**Indices vinculados:**
- Tag: `ACPVALOR` Expressao: `STR(ACP,8)+STR(VALOR,10,4)`
- Tag: `ACP` Expressao: `ACP`

```mermaid
erDiagram
    aepr {
        N ACP
        N VALOR
        N QTDE
        N TOTAL
    }
```

---
## Tabela DBF: `aepx`
> **Origem:** `aepx` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ACP | N | 8 | 0 |
| VALOR | N | 12 | 4 |
| QTDE | N | 2 | 0 |
| TOTAL | N | 15 | 4 |

**Indices vinculados:**
- Tag: `ACPVALOR` Expressao: `STR(ACP,8)+STR(VALOR,10,4)`
- Tag: `ACP` Expressao: `ACP`

```mermaid
erDiagram
    aepx {
        N ACP
        N VALOR
        N QTDE
        N TOTAL
    }
```

---
## Tabela DBF: `ci`
> **Origem:** `ci` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CI | N | 8 | 0 |
| TIPOI | C | 1 | 0 |
| DESCRI | C | 40 | 0 |
| DESENHO | C | 24 | 0 |
| REVD | C | 5 | 0 |
| DATAD | D | 8 | 0 |
| DATAR | D | 8 | 0 |
| PEDIDO | C | 20 | 0 |
| ORDEM | C | 20 | 0 |
| QTL | C | 20 | 0 |
| QTI | C | 20 | 0 |
| RASTRO | C | 12 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| OBS01 | C | 80 | 0 |
| OBS02 | C | 80 | 0 |
| LAUDOF | C | 1 | 0 |
| DATA | D | 8 | 0 |
| INSNUM | N | 8 | 0 |
| INSNOM | C | 40 | 0 |

**Indices vinculados:**
- Tag: `CI` Expressao: `CI`

```mermaid
erDiagram
    ci {
        N CI
        C TIPOI
        C DESCRI
        C DESENHO
        C REVD
        D DATAD
        D DATAR
        C PEDIDO
        C ORDEM
        C QTL
        C QTI
        C RASTRO
        N CLIENTE
        C CLINOME
        C OBS01
        C OBS02
        C LAUDOF
        D DATA
        N INSNUM
        C INSNOM
    }
```

---
## Tabela DBF: `cic`
> **Origem:** `cic` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| DATAR | D | 8 | 0 |
| DATAD | D | 8 | 0 |
| REVD | C | 5 | 0 |
| CLIENTE | N | 8 | 0 |

**Indices vinculados:**
- Tag: `DESENHO` Expressao: `DESENHO`

```mermaid
erDiagram
    cic {
        C DESENHO
        C DESCRI
        D DATAR
        D DATAD
        C REVD
        N CLIENTE
    }
```

---
## Tabela DBF: `cici`
> **Origem:** `cici` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| DESENHO | C | 24 | 0 |
| ENC | N | 9 | 4 |
| CESPE | C | 40 | 0 |
| ESPE | N | 9 | 2 |
| MAX | N | 9 | 4 |
| MIN | N | 9 | 4 |
| UND | C | 20 | 0 |
| LOCALI | C | 30 | 0 |

**Indices vinculados:**
- Tag: `DESENHO` Expressao: `DESENHO`

```mermaid
erDiagram
    cici {
        C DESENHO
        N ENC
        C CESPE
        N ESPE
        N MAX
        N MIN
        C UND
        C LOCALI
    }
```

---
## Tabela DBF: `cii`
> **Origem:** `cii` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| CI | N | 8 | 0 |
| ITEM | N | 3 | 0 |
| DESVIO | N | 9 | 4 |
| ENC | N | 9 | 4 |
| CENC | C | 30 | 0 |
| CESPE | C | 40 | 0 |
| ESPE | N | 9 | 4 |
| MAX | N | 9 | 4 |
| MIN | N | 9 | 4 |
| UND | C | 20 | 0 |
| LOCALI | C | 30 | 0 |
| LAUDO | C | 1 | 0 |

**Indices vinculados:**
- Tag: `CI` Expressao: `CI`

```mermaid
erDiagram
    cii {
        N CI
        N ITEM
        N DESVIO
        N ENC
        C CENC
        C CESPE
        N ESPE
        N MAX
        N MIN
        C UND
        C LOCALI
        C LAUDO
    }
```

---
## Tabela DBF: `crtaum`
> **Origem:** `crtaum` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| TIPO | C | 1 | 0 |
| DATA | D | 8 | 0 |
| HORA | N | 5 | 2 |
| VALOR | N | 8 | 0 |
| REFCTR | C | 1 | 0 |
| SALA | C | 5 | 0 |

**Indices vinculados:**
- Tag: `DATA` Expressao: `DATA`
- Tag: `REFCTR` Expressao: `REFCTR`

```mermaid
erDiagram
    crtaum {
        C TIPO
        D DATA
        N HORA
        N VALOR
        C REFCTR
        C SALA
    }
```

---
## Tabela DBF: `etippp`
> **Origem:** `etippp` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| NUMERO | N | 4 | 0 |
| CODIGO | C | 24 | 0 |
| NOME | C | 50 | 0 |
| SUFIX | C | 5 | 0 |
| ENGENHA | C | 50 | 0 |

```mermaid
erDiagram
    etippp {
        N NUMERO
        C CODIGO
        C NOME
        C SUFIX
        C ENGENHA
    }
```

---
## Tabela DBF: `gc`
> **Origem:** `gc` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| GC | N | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 40 | 0 |
| CODIGO | C | 24 | 0 |
| NOME | C | 40 | 0 |
| CODME01 | C | 12 | 0 |
| NOMME01 | C | 40 | 0 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| CARAC | C | 50 | 0 |
| ESPEC | C | 30 | 0 |
| FREQ | C | 10 | 0 |
| TAM | C | 10 | 0 |
| CODME04 | C | 8 | 0 |
| NOMME04 | C | 40 | 0 |
| CO2ME04 | C | 8 | 0 |
| NO2ME04 | C | 40 | 0 |
| UNIDME | C | 10 | 0 |
| REFCTR | C | 1 | 0 |
| VALX | N | 9 | 4 |
| LIC | N | 9 | 4 |
| LSC | N | 9 | 4 |
| LIE | N | 9 | 4 |
| LSE | N | 9 | 4 |
| VINI | N | 9 | 4 |
| VDIV | N | 7 | 4 |
| VALR | N | 7 | 4 |
| LSCR | N | 7 | 4 |
| VDIR | N | 7 | 4 |
| VMAX | N | 9 | 4 |
| RMAX | N | 7 | 4 |
| ACP | N | 8 | 0 |
| AEP | N | 8 | 0 |
| OBS | C | 80 | 0 |

**Indices vinculados:**
- Tag: `GC` Expressao: `GC`
- Tag: `REFCTR` Expressao: `REFCTR`

```mermaid
erDiagram
    gc {
        N GC
        N CLIENTE
        C CLINOME
        C CODIGO
        C NOME
        C CODME01
        C NOMME01
        N SEQ
        N SSQ
        C CARAC
        C ESPEC
        C FREQ
        C TAM
        C CODME04
        C NOMME04
        C CO2ME04
        C NO2ME04
        C UNIDME
        C REFCTR
        N VALX
        N LIC
        N LSC
        N LIE
        N LSE
        N VINI
        N VDIV
        N VALR
        N LSCR
        N VDIR
        N VMAX
        N RMAX
        N ACP
        N AEP
        C OBS
    }
```

---
## Tabela DBF: `gctem`
> **Origem:** `gctem` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ITEM | N | 2 | 0 |
| REFCTR | C | 1 | 0 |

**Indices vinculados:**
- Tag: `REFCTR` Expressao: `REFCTR`

```mermaid
erDiagram
    gctem {
        N ITEM
        C REFCTR
    }
```

---
## Tabela DBF: `gctemp`
> **Origem:** `gctemp` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ITEM | N | 2 | 0 |
| REFCTR | C | 1 | 0 |

**Indices vinculados:**
- Tag: `ITEM` Expressao: `ITEM`
- Tag: `REFCTR` Expressao: `REFCTR`

```mermaid
erDiagram
    gctemp {
        N ITEM
        C REFCTR
    }
```

---
## Tabela DBF: `opae`
> **Origem:** `opae` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| OPAE | N | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| DATA | D | 8 | 0 |
| CODIGO | C | 24 | 0 |
| RASTRO | C | 15 | 0 |
| QTDE | N | 10 | 0 |
| CODMP04 | N | 8 | 0 |

**Indices vinculados:**
- Tag: `OPAE` Expressao: `OPAE`

```mermaid
erDiagram
    opae {
        N OPAE
        N CLIENTE
        D DATA
        C CODIGO
        C RASTRO
        N QTDE
        N CODMP04
    }
```

---
## Tabela DBF: `opai`
> **Origem:** `opai` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| OPAE | N | 8 | 0 |
| ESPEC | C | 100 | 0 |
| LAUDO | C | 1 | 0 |

```mermaid
erDiagram
    opai {
        N OPAE
        C ESPEC
        C LAUDO
    }
```

---
## Tabela DBF: `pac`
> **Origem:** `pac` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| PAC | N | 8 | 0 |
| ACP | N | 8 | 0 |
| AEP | N | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 60 | 0 |
| CODIGO | C | 24 | 0 |
| DATA | D | 8 | 0 |
| NOME | C | 40 | 0 |
| ESPECI | C | 40 | 0 |
| CARAC | C | 40 | 0 |
| INSTRU | C | 8 | 0 |
| DESCII | C | 40 | 0 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| EQU | C | 4 | 0 |
| NEQU | C | 40 | 0 |
| UNID | C | 2 | 0 |
| RMIN | N | 9 | 3 |
| RMAX | N | 9 | 3 |
| VMAX | N | 9 | 3 |
| VMIN | N | 9 | 3 |
| MEDX | N | 9 | 3 |
| PP | N | 12 | 4 |
| XMAX | N | 9 | 3 |
| XMIN | N | 9 | 3 |
| MEDR | N | 9 | 3 |
| PPK | N | 12 | 4 |
| IDE01 | C | 70 | 0 |
| IDE02 | C | 70 | 0 |
| IDE04 | C | 70 | 0 |
| IDE03 | C | 70 | 0 |
| CAV01 | C | 70 | 0 |
| CAV02 | C | 70 | 0 |
| CAV03 | C | 70 | 0 |
| CAV04 | C | 70 | 0 |
| ACA01 | C | 70 | 0 |
| ACA02 | C | 70 | 0 |
| ACA03 | C | 70 | 0 |
| ACA04 | C | 70 | 0 |
| SETOR | C | 20 | 0 |
| SETCOD | C | 1 | 0 |
| DESSEQ | C | 70 | 0 |
| VALP | N | 12 | 2 |
| NXMIN | N | 9 | 3 |
| NXMAX | N | 9 | 3 |
| NXMED | N | 9 | 3 |
| NRMIN | N | 9 | 3 |
| NRMAX | N | 9 | 3 |
| NRMED | N | 9 | 3 |
| NPP | N | 12 | 4 |
| NPPK | N | 12 | 4 |
| NVALP | N | 12 | 2 |
| NAEP | N | 8 | 0 |
| NACP | N | 8 | 0 |
| NVMIN | N | 12 | 3 |
| NVMAX | N | 12 | 3 |

**Indices vinculados:**
- Tag: `PAC` Expressao: `PAC`

```mermaid
erDiagram
    pac {
        N PAC
        N ACP
        N AEP
        N CLIENTE
        C CLINOME
        C CODIGO
        D DATA
        C NOME
        C ESPECI
        C CARAC
        C INSTRU
        C DESCII
        N SEQ
        N SSQ
        C EQU
        C NEQU
        C UNID
        N RMIN
        N RMAX
        N VMAX
        N VMIN
        N MEDX
        N PP
        N XMAX
        N XMIN
        N MEDR
        N PPK
        C IDE01
        C IDE02
        C IDE04
        C IDE03
        C CAV01
        C CAV02
        C CAV03
        C CAV04
        C ACA01
        C ACA02
        C ACA03
        C ACA04
        C SETOR
        C SETCOD
        C DESSEQ
        N VALP
        N NXMIN
        N NXMAX
        N NXMED
        N NRMIN
        N NRMAX
        N NRMED
        N NPP
        N NPPK
        N NVALP
        N NAEP
        N NACP
        N NVMIN
        N NVMAX
    }
```

---
## Tabela DBF: `paee`
> **Origem:** `paee` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| PAEE | N | 8 | 0 |
| DATA | D | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CODIGO | C | 24 | 0 |
| OBS01 | C | 200 | 0 |
| OBS02 | C | 200 | 0 |
| OBS03 | C | 200 | 0 |

**Indices vinculados:**
- Tag: `PAEE` Expressao: `PAEE`

```mermaid
erDiagram
    paee {
        N PAEE
        D DATA
        N CLIENTE
        C CODIGO
        C OBS01
        C OBS02
        C OBS03
    }
```

---
## Tabela DBF: `paei`
> **Origem:** `paei` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| DESENHO | C | 24 | 0 |
| ESPEC | C | 100 | 0 |

**Indices vinculados:**
- Tag: `PAEI` Expressao: `DESENHO`

```mermaid
erDiagram
    paei {
        C DESENHO
        C ESPEC
    }
```

---
## Tabela DBF: `ri`
> **Origem:** `ri` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| RI | N | 8 | 0 |
| TIPOI | C | 1 | 0 |
| TIPO2 | C | 1 | 0 |
| DESCRI | C | 40 | 0 |
| DESENHO | C | 24 | 0 |
| REVD | C | 5 | 0 |
| DATAD | D | 8 | 0 |
| DATAR | D | 8 | 0 |
| PEDIDO | C | 20 | 0 |
| ORDEM | C | 20 | 0 |
| QTL | C | 20 | 0 |
| QTI | C | 20 | 0 |
| RASTRO | C | 10 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| OBS01 | C | 80 | 0 |
| OBS02 | C | 80 | 0 |
| LAUDOF | C | 1 | 0 |
| DATA | D | 8 | 0 |
| INSNUM | N | 8 | 0 |
| INSNOM | C | 40 | 0 |
| SEQ | N | 3 | 0 |
| SSQ | N | 3 | 0 |
| ORIGEM | C | 5 | 0 |
| CODIGOINT | C | 24 | 0 |

**Indices vinculados:**
- Tag: `RI` Expressao: `RI`

```mermaid
erDiagram
    ri {
        N RI
        C TIPOI
        C TIPO2
        C DESCRI
        C DESENHO
        C REVD
        D DATAD
        D DATAR
        C PEDIDO
        C ORDEM
        C QTL
        C QTI
        C RASTRO
        N CLIENTE
        C CLINOME
        C OBS01
        C OBS02
        C LAUDOF
        D DATA
        N INSNUM
        C INSNOM
        N SEQ
        N SSQ
        C ORIGEM
        C CODIGOINT
    }
```

---
## Tabela DBF: `rii`
> **Origem:** `rii` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| RI | N | 8 | 0 |
| ITEM | N | 3 | 0 |
| DESVIO | C | 20 | 0 |
| ENC | C | 40 | 0 |
| ESPE | C | 100 | 0 |
| LOCALI | C | 30 | 0 |
| LAUDO | C | 1 | 0 |
| TIPINSP | C | 1 | 0 |

**Indices vinculados:**
- Tag: `RII` Expressao: `RI`
- Tag: `RI` Expressao: `RI`

```mermaid
erDiagram
    rii {
        N RI
        N ITEM
        C DESVIO
        C ENC
        C ESPE
        C LOCALI
        C LAUDO
        C TIPINSP
    }
```

---
## Tabela DBF: `rrl`
> **Origem:** `rrl` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| RRS | N | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 40 | 0 |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| INSTRU | C | 8 | 0 |
| DESCII | C | 20 | 0 |
| CARAC | C | 25 | 0 |
| ESPEC | C | 25 | 0 |
| AVA | C | 40 | 0 |
| AVB | C | 40 | 0 |
| AVC | C | 40 | 0 |
| AVAN | N | 8 | 0 |
| AVBN | N | 8 | 0 |
| AVCN | N | 8 | 0 |
| AMA01 | N | 9 | 4 |
| AMA02 | N | 9 | 4 |
| AMA03 | N | 9 | 4 |
| AMA04 | N | 9 | 4 |
| AMA05 | N | 9 | 4 |
| AMA06 | N | 9 | 4 |
| AMA07 | N | 9 | 4 |
| AMA08 | N | 9 | 4 |
| AMA09 | N | 9 | 4 |
| AMA10 | N | 9 | 4 |
| AMAA01 | N | 9 | 4 |
| AMAA02 | N | 9 | 4 |
| AMAA03 | N | 9 | 4 |
| AMAA04 | N | 9 | 4 |
| AMAA05 | N | 9 | 4 |
| AMAA06 | N | 9 | 4 |
| AMAA07 | N | 9 | 4 |
| AMAA08 | N | 9 | 4 |
| AMAA09 | N | 9 | 4 |
| AMAA10 | N | 9 | 4 |
| AMAAA01 | N | 9 | 4 |
| AMAAA02 | N | 9 | 4 |
| AMAAA03 | N | 9 | 4 |
| AMAAA04 | N | 9 | 4 |
| AMAAA05 | N | 9 | 4 |
| AMAAA06 | N | 9 | 4 |
| AMAAA07 | N | 9 | 4 |
| AMAAA08 | N | 9 | 4 |
| AMAAA09 | N | 9 | 4 |
| AMAAA10 | N | 9 | 4 |
| AMB01 | N | 9 | 4 |
| AMB02 | N | 9 | 4 |
| AMB03 | N | 9 | 4 |
| AMB04 | N | 9 | 4 |
| AMB05 | N | 9 | 4 |
| AMB06 | N | 9 | 4 |
| AMB07 | N | 9 | 4 |
| AMB08 | N | 9 | 4 |
| AMB09 | N | 9 | 4 |
| AMB10 | N | 9 | 4 |
| AMBB01 | N | 9 | 4 |
| AMBB02 | N | 9 | 4 |
| AMBB03 | N | 9 | 4 |
| AMBB04 | N | 9 | 4 |
| AMBB05 | N | 9 | 4 |
| AMBB06 | N | 9 | 4 |
| AMBB07 | N | 9 | 4 |
| AMBB08 | N | 9 | 4 |
| AMBB09 | N | 9 | 4 |
| AMBB10 | N | 9 | 4 |
| AMBBB01 | N | 9 | 4 |
| AMBBB02 | N | 9 | 4 |
| AMBBB03 | N | 9 | 4 |
| AMBBB04 | N | 9 | 4 |
| AMBBB05 | N | 9 | 4 |
| AMBBB06 | N | 9 | 4 |
| AMBBB07 | N | 9 | 4 |
| AMBBB08 | N | 9 | 4 |
| AMBBB09 | N | 9 | 4 |
| AMBBB10 | N | 9 | 4 |
| AMC01 | N | 9 | 4 |
| AMC02 | N | 9 | 4 |
| AMC03 | N | 9 | 4 |
| AMC04 | N | 9 | 4 |
| AMC05 | N | 9 | 4 |
| AMC06 | N | 9 | 4 |
| AMC07 | N | 9 | 4 |
| AMC08 | N | 9 | 4 |
| AMC09 | N | 9 | 4 |
| AMC10 | N | 9 | 4 |
| AMCC01 | N | 9 | 4 |
| AMCC02 | N | 9 | 4 |
| AMCC03 | N | 9 | 4 |
| AMCC04 | N | 9 | 4 |
| AMCC05 | N | 9 | 4 |
| AMCC06 | N | 9 | 4 |
| AMCC07 | N | 9 | 4 |
| AMCC08 | N | 9 | 4 |
| AMCC09 | N | 9 | 4 |
| AMCC10 | N | 9 | 4 |
| AMCCC01 | N | 9 | 4 |
| AMCCC02 | N | 9 | 4 |
| AMCCC03 | N | 9 | 4 |
| AMCCC04 | N | 9 | 4 |
| AMCCC05 | N | 9 | 4 |
| AMCCC06 | N | 9 | 4 |
| AMCCC07 | N | 9 | 4 |
| AMCCC08 | N | 9 | 4 |
| AMCCC09 | N | 9 | 4 |
| AMCCC10 | N | 9 | 4 |
| DIFA01 | N | 7 | 4 |
| DIFA02 | N | 7 | 4 |
| DIFA03 | N | 7 | 4 |
| DIFA04 | N | 7 | 4 |
| DIFA05 | N | 7 | 4 |
| DIFA06 | N | 7 | 4 |
| DIFA07 | N | 7 | 4 |
| DIFA08 | N | 7 | 4 |
| DIFA09 | N | 7 | 4 |
| DIFA10 | N | 7 | 4 |
| DIFB01 | N | 7 | 4 |
| DIFB02 | N | 7 | 4 |
| DIFB03 | N | 7 | 4 |
| DIFB04 | N | 7 | 4 |
| DIFB05 | N | 7 | 4 |
| DIFB06 | N | 7 | 4 |
| DIFB07 | N | 7 | 4 |
| DIFB08 | N | 7 | 4 |
| DIFB09 | N | 7 | 4 |
| DIFB10 | N | 7 | 4 |
| DIFC01 | N | 7 | 4 |
| DIFC02 | N | 7 | 4 |
| DIFC03 | N | 7 | 4 |
| DIFC04 | N | 7 | 4 |
| DIFC05 | N | 7 | 4 |
| DIFC06 | N | 7 | 4 |
| DIFC07 | N | 7 | 4 |
| DIFC08 | N | 7 | 4 |
| DIFC09 | N | 7 | 4 |
| DIFC10 | N | 7 | 4 |
| TOTAA | N | 11 | 4 |
| TOTAB | N | 11 | 4 |
| TOTAC | N | 11 | 4 |
| MEDAA | N | 7 | 4 |
| TOTALA | N | 11 | 4 |
| TOTBA | N | 11 | 4 |
| TOTBB | N | 11 | 4 |
| TOTBC | N | 11 | 4 |
| MEDBB | N | 7 | 4 |
| TOTALB | N | 11 | 4 |
| TOTCA | N | 11 | 4 |
| TOTCB | N | 11 | 4 |
| TOTCC | N | 11 | 4 |
| MEDCC | N | 7 | 4 |
| TOTALC | N | 11 | 4 |
| MEDIA | N | 9 | 4 |
| MEDIB | N | 9 | 4 |
| MEDIC | N | 9 | 4 |
| MEDSOM | N | 7 | 4 |
| MEDMED | N | 7 | 4 |
| DIFMED | N | 7 | 4 |
| VE | N | 8 | 5 |
| VA | N | 8 | 5 |
| RR | N | 8 | 5 |
| VP | N | 8 | 5 |
| VT | N | 8 | 5 |
| PVE | N | 8 | 5 |
| PVA | N | 8 | 5 |
| PRR | N | 8 | 5 |
| DATA | D | 8 | 0 |
| OBS01 | C | 50 | 0 |
| XMAX | N | 10 | 5 |
| XMIN | N | 10 | 5 |
| RP | N | 8 | 5 |
| RPMAX | N | 10 | 5 |
| RPMIN | N | 10 | 5 |
| M01 | N | 10 | 5 |
| M02 | N | 10 | 5 |
| M03 | N | 10 | 5 |
| M04 | N | 10 | 5 |
| M05 | N | 10 | 5 |
| M06 | N | 10 | 5 |
| M07 | N | 10 | 5 |
| M08 | N | 10 | 5 |
| M09 | N | 10 | 5 |
| M10 | N | 10 | 5 |
| NCP | N | 10 | 5 |
| K01 | N | 6 | 4 |
| K02 | N | 6 | 4 |
| K03 | N | 6 | 4 |
| K04 | N | 6 | 4 |
| PVP | N | 10 | 5 |
| TOLMIN | N | 9 | 5 |
| TOLMAX | N | 9 | 5 |
| NUMASS | N | 8 | 0 |
| DATASS | D | 8 | 0 |
| NOMASS | C | 40 | 0 |

**Indices vinculados:**
- Tag: `RRS` Expressao: `RRS`

```mermaid
erDiagram
    rrl {
        N RRS
        N CLIENTE
        C CLINOME
        C DESENHO
        C DESCRI
        C INSTRU
        C DESCII
        C CARAC
        C ESPEC
        C AVA
        C AVB
        C AVC
        N AVAN
        N AVBN
        N AVCN
        N AMA01
        N AMA02
        N AMA03
        N AMA04
        N AMA05
        N AMA06
        N AMA07
        N AMA08
        N AMA09
        N AMA10
        N AMAA01
        N AMAA02
        N AMAA03
        N AMAA04
        N AMAA05
        N AMAA06
        N AMAA07
        N AMAA08
        N AMAA09
        N AMAA10
        N AMAAA01
        N AMAAA02
        N AMAAA03
        N AMAAA04
        N AMAAA05
        N AMAAA06
        N AMAAA07
        N AMAAA08
        N AMAAA09
        N AMAAA10
        N AMB01
        N AMB02
        N AMB03
        N AMB04
        N AMB05
        N AMB06
        N AMB07
        N AMB08
        N AMB09
        N AMB10
        N AMBB01
        N AMBB02
        N AMBB03
        N AMBB04
        N AMBB05
        N AMBB06
        N AMBB07
        N AMBB08
        N AMBB09
        N AMBB10
        N AMBBB01
        N AMBBB02
        N AMBBB03
        N AMBBB04
        N AMBBB05
        N AMBBB06
        N AMBBB07
        N AMBBB08
        N AMBBB09
        N AMBBB10
        N AMC01
        N AMC02
        N AMC03
        N AMC04
        N AMC05
        N AMC06
        N AMC07
        N AMC08
        N AMC09
        N AMC10
        N AMCC01
        N AMCC02
        N AMCC03
        N AMCC04
        N AMCC05
        N AMCC06
        N AMCC07
        N AMCC08
        N AMCC09
        N AMCC10
        N AMCCC01
        N AMCCC02
        N AMCCC03
        N AMCCC04
        N AMCCC05
        N AMCCC06
        N AMCCC07
        N AMCCC08
        N AMCCC09
        N AMCCC10
        N DIFA01
        N DIFA02
        N DIFA03
        N DIFA04
        N DIFA05
        N DIFA06
        N DIFA07
        N DIFA08
        N DIFA09
        N DIFA10
        N DIFB01
        N DIFB02
        N DIFB03
        N DIFB04
        N DIFB05
        N DIFB06
        N DIFB07
        N DIFB08
        N DIFB09
        N DIFB10
        N DIFC01
        N DIFC02
        N DIFC03
        N DIFC04
        N DIFC05
        N DIFC06
        N DIFC07
        N DIFC08
        N DIFC09
        N DIFC10
        N TOTAA
        N TOTAB
        N TOTAC
        N MEDAA
        N TOTALA
        N TOTBA
        N TOTBB
        N TOTBC
        N MEDBB
        N TOTALB
        N TOTCA
        N TOTCB
        N TOTCC
        N MEDCC
        N TOTALC
        N MEDIA
        N MEDIB
        N MEDIC
        N MEDSOM
        N MEDMED
        N DIFMED
        N VE
        N VA
        N RR
        N VP
        N VT
        N PVE
        N PVA
        N PRR
        D DATA
        C OBS01
        N XMAX
        N XMIN
        N RP
        N RPMAX
        N RPMIN
        N M01
        N M02
        N M03
        N M04
        N M05
        N M06
        N M07
        N M08
        N M09
        N M10
        N NCP
        N K01
        N K02
        N K03
        N K04
        N PVP
        N TOLMIN
        N TOLMAX
        N NUMASS
        D DATASS
        C NOMASS
    }
```

---
## Tabela DBF: `rrs`
> **Origem:** `rrs` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| RRS | N | 8 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 40 | 0 |
| DESENHO | C | 24 | 0 |
| DESCRI | C | 40 | 0 |
| INSTRU | C | 8 | 0 |
| DESCII | C | 25 | 0 |
| CARAC | C | 40 | 0 |
| ESPEC | C | 40 | 0 |
| AVA | C | 40 | 0 |
| AVB | C | 40 | 0 |
| AVAN | N | 8 | 0 |
| AVBN | N | 8 | 0 |
| AMA01 | N | 10 | 4 |
| AMA02 | N | 10 | 4 |
| AMA03 | N | 10 | 4 |
| AMA04 | N | 10 | 4 |
| AMA05 | N | 10 | 4 |
| AMAA01 | N | 10 | 4 |
| AMAA02 | N | 10 | 4 |
| AMAA03 | N | 10 | 4 |
| AMAA04 | N | 10 | 4 |
| AMAA05 | N | 10 | 4 |
| AMB01 | N | 10 | 4 |
| AMB02 | N | 10 | 4 |
| AMB03 | N | 10 | 4 |
| AMB04 | N | 10 | 4 |
| AMB05 | N | 10 | 4 |
| AMBB01 | N | 10 | 4 |
| AMBB02 | N | 10 | 4 |
| AMBB03 | N | 10 | 4 |
| AMBB04 | N | 10 | 4 |
| AMBB05 | N | 10 | 4 |
| DIFA01 | N | 7 | 4 |
| DIFA02 | N | 7 | 4 |
| DIFA03 | N | 7 | 4 |
| DIFA04 | N | 7 | 4 |
| DIFA05 | N | 7 | 4 |
| DIFB01 | N | 7 | 4 |
| DIFB02 | N | 7 | 4 |
| DIFB03 | N | 7 | 4 |
| DIFB04 | N | 7 | 4 |
| DIFB05 | N | 7 | 4 |
| TOTAA | N | 11 | 4 |
| TOTAB | N | 11 | 4 |
| MEDAA | N | 7 | 4 |
| TOTALA | N | 11 | 4 |
| TOTBA | N | 11 | 4 |
| TOTBB | N | 11 | 4 |
| MEDBB | N | 7 | 4 |
| TOTALB | N | 11 | 4 |
| MEDIA | N | 11 | 4 |
| MEDIB | N | 11 | 4 |
| MEDSOM | N | 11 | 4 |
| MEDMED | N | 7 | 4 |
| DIFMED | N | 7 | 4 |
| VE | N | 7 | 5 |
| VA | N | 7 | 5 |
| RR | N | 7 | 5 |
| VP | N | 10 | 5 |
| VT | N | 10 | 5 |
| PRR | N | 10 | 5 |
| DATA | D | 8 | 0 |
| OBS01 | C | 50 | 0 |
| OBS02 | C | 50 | 0 |
| RP | N | 11 | 5 |
| M01 | N | 11 | 5 |
| M02 | N | 11 | 5 |
| M03 | N | 11 | 5 |
| M04 | N | 11 | 5 |
| M05 | N | 11 | 5 |
| RPMAX | N | 11 | 4 |
| RPMIN | N | 11 | 4 |
| XMAX | N | 11 | 4 |
| XMIN | N | 11 | 4 |
| K01 | N | 6 | 4 |
| K02 | N | 6 | 4 |
| K03 | N | 6 | 4 |
| TOLMIN | N | 9 | 5 |
| TOLMAX | N | 9 | 5 |
| NUMASS | N | 8 | 0 |
| DATASS | D | 8 | 0 |
| NOMASS | C | 40 | 0 |

**Indices vinculados:**
- Tag: `RRS` Expressao: `RRS`

```mermaid
erDiagram
    rrs {
        N RRS
        N CLIENTE
        C CLINOME
        C DESENHO
        C DESCRI
        C INSTRU
        C DESCII
        C CARAC
        C ESPEC
        C AVA
        C AVB
        N AVAN
        N AVBN
        N AMA01
        N AMA02
        N AMA03
        N AMA04
        N AMA05
        N AMAA01
        N AMAA02
        N AMAA03
        N AMAA04
        N AMAA05
        N AMB01
        N AMB02
        N AMB03
        N AMB04
        N AMB05
        N AMBB01
        N AMBB02
        N AMBB03
        N AMBB04
        N AMBB05
        N DIFA01
        N DIFA02
        N DIFA03
        N DIFA04
        N DIFA05
        N DIFB01
        N DIFB02
        N DIFB03
        N DIFB04
        N DIFB05
        N TOTAA
        N TOTAB
        N MEDAA
        N TOTALA
        N TOTBA
        N TOTBB
        N MEDBB
        N TOTALB
        N MEDIA
        N MEDIB
        N MEDSOM
        N MEDMED
        N DIFMED
        N VE
        N VA
        N RR
        N VP
        N VT
        N PRR
        D DATA
        C OBS01
        C OBS02
        N RP
        N M01
        N M02
        N M03
        N M04
        N M05
        N RPMAX
        N RPMIN
        N XMAX
        N XMIN
        N K01
        N K02
        N K03
        N TOLMIN
        N TOLMAX
        N NUMASS
        D DATASS
        C NOMASS
    }
```

---
## Tabela DBF: `teep`
> **Origem:** `teep` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| TEEP | N | 8 | 0 |
| DATA | D | 8 | 0 |
| DESENHO | C | 24 | 0 |
| CARAC | C | 40 | 0 |
| CLIENTE | N | 8 | 0 |
| CLINOME | C | 50 | 0 |
| RR | C | 1 | 0 |
| P1 | N | 12 | 4 |
| PP | N | 12 | 4 |
| PPK | N | 12 | 4 |
| PLAN01 | N | 8 | 0 |
| ESTAVEL | C | 1 | 0 |
| PLAN02 | N | 8 | 0 |
| P2 | N | 12 | 4 |
| CP | N | 12 | 4 |
| CPK | N | 12 | 4 |
| PLAN03 | N | 8 | 0 |
| ACP | N | 8 | 0 |
| AEP | N | 8 | 0 |
| ACPATR | C | 1 | 0 |
| AEPATR | C | 1 | 0 |

**Indices vinculados:**
- Tag: `TEEP` Expressao: `TEEP`

```mermaid
erDiagram
    teep {
        N TEEP
        D DATA
        C DESENHO
        C CARAC
        N CLIENTE
        C CLINOME
        C RR
        N P1
        N PP
        N PPK
        N PLAN01
        C ESTAVEL
        N PLAN02
        N P2
        N CP
        N CPK
        N PLAN03
        N ACP
        N AEP
        C ACPATR
        C AEPATR
    }
```

---
