# Dicionario de Estruturas de Dados do Projeto
[Voltar ao indice](../index.md)
> Varredura automatica realizada em: 09/09/2026

## Tabela DBF: `dic`
> **Origem:** `dic` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ARQUIVO | C | 30 | 0 |
| DESCRICAO | C | 60 | 0 |
| CAMINHO | C | 40 | 0 |
| DRIVER | C | 10 | 0 |

**Indices vinculados:**
- Tag: `MANARQ` Expressao: `ARQUIVO`

```mermaid
erDiagram
    dic {
        C ARQUIVO
        C DESCRICAO
        C CAMINHO
        C DRIVER
    }
```

---
## Tabela DBF: `dici`
> **Origem:** `dici` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| TABELA | C | 30 | 0 |
| CAMPO | C | 10 | 0 |
| TIPO | C | 1 | 0 |
| TAM | N | 3 | 0 |
| DEC | N | 2 | 0 |
| EXCLUIDO | C | 10 | 0 |
| DATAUP | D | 8 | 0 |

**Indices vinculados:**
- Tag: `DICI` Expressao: `TABELA+CAMPO`

```mermaid
erDiagram
    dici {
        C TABELA
        C CAMPO
        C TIPO
        N TAM
        N DEC
        C EXCLUIDO
        D DATAUP
    }
```

---
## Tabela DBF: `dicidx`
> **Origem:** `dicidx` (Driver: DBFCDX)

| Campo | Tipo | Tam | Dec |
| :--- | :--- | :--- | :--- |
| ARQUIVO | C | 30 | 0 |
| SEQ | N | 3 | 0 |
| TAG | C | 20 | 0 |
| CHAVE | C | 70 | 0 |

**Indices vinculados:**
- Tag: `ARQSEG` Expressao: `ARQUIVO+STR(SEQ,3)`

```mermaid
erDiagram
    dicidx {
        C ARQUIVO
        N SEQ
        C TAG
        C CHAVE
    }
```

---
