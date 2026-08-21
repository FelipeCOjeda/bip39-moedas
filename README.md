# BIP39 com Moedas

Gere seeds BIP39 seguras usando uma moeda comum. Cara ou coroa — o método mais puro de aleatoriedade. Suporte a 10 idiomas.
Tutorial https://youtu.be/3Qm-JMeDtus

## Por que usar moedas?

Uma moeda produz exatamente 1 bit de entropia por lançamento. 11 lançamentos = 11 bits = 2.048 combinações = exatamente a wordlist BIP39. **Sem descarte, sem viés, mapeamento perfeito.**

## Como funciona

### Passo a passo

1. Escolha um dos métodos de lançamento (veja abaixo).
2. Anote: **Cara = 0**, **Coroa = 1** (ou o inverso, desde que seja consistente).
3. O código binário de 11 dígitos (ex: `01011001010`) corresponde a um índice BIP39 (0–2047).
4. Procure o índice na planilha, PDF ou HTML offline para encontrar a palavra.
5. Repita para **11 palavras** (as 11 primeiras são sorteadas).
6. A **12ª palavra** contém checksum — use a calculadora do HTML para determiná-la.

### Métodos de lançamento

| Método | Moedas por vez | Lançamentos | Regra |
|---|---|---|---|
| **11 moedas** | 11 | 1 por palavra | Use todas — mapeamento perfeito |
| **6 moedas** | 6 | 2 por palavra | Descarte a última moeda do 2º lançamento |
| **4 moedas** | 4 | 3 por palavra | Descarte a última moeda do 3º lançamento |

**Regra de descarte:** quando o total de moedas ultrapassa 11 bits, **sempre descarte a última moeda (a da direita) do último lançamento**. Os 11 bits restantes (da esquerda para a direita) formam o índice.

### Por que 11 bits?

BIP39 tem 2.048 palavras = 2¹¹. Cada moeda gera 1 bit. 11 bits = 2.048 possibilidades — cada combinação aponta para exatamente uma palavra. Mapeamento perfeito, sem descarte de resultados.

### Exemplo

| Lançamentos (C=0, K=1) | Binário | Índice | Palavra |
|---|---|---|---|
| C K C K K C C K C K C | 01011001010 | 714 | front |
| K K C C K C K C C K K | 11001010011 | 1619 | spirit |
| C C K C C K K C K C C | 00100110100 | 308 | cloth |

### Entropia

| Palavras | Entropia | Uso |
|---|---|---|
| 12 | 128 bits | Seed BIP39 padrão |
| 24 | 256 bits | Seed BIP39 alta segurança |

Cada palavra = 11 bits (log₂ 2048). Lançamentos totais: 12 palavras × 11 = 132 lançamentos (sendo 11 palavras sorteadas + 1 checksum).

### Idiomas disponíveis

English, Español, Français, Italiano, Português, Čeština, 日本語, 한국어, 简体中文, 繁體中文

## O que tem neste repositório

- `tabela_bip39_moedas.xlsx` — Planilha multilíngue com consulta interativa (11 moedas → palavra) e mapa completo dos 2.048 códigos.
- `bip39_moedas_offline.html` — Calculadora offline com 10 idiomas, interface de moedas, entropia 0-10 e cálculo de checksum SHA-256.
- `tabela_bip39_moedas_1pagina.pdf` — Tabela de página única com os 2.048 códigos binários mapeados para palavras BIP39 (English).

## Dicas de segurança

- **A ordem importa** — não reordene as palavras.
- **Use uma moeda justa** — se duvida do balanceamento, use uma moeda nova.
- **Tudo offline** — lance, anote no papel, busque na lista impressa ou no HTML sem internet.
- **12 palavras → nenhuma repetição.** 24 palavras → máximo 1 repetição.
- **A 12ª (ou 24ª) palavra é checksum** — não sorteie, calcule.
- **Guarde offline** — jamais digite a seed completa em um dispositivo conectado.

## Fonte da wordlist

Lista oficial BIP39 English: [github.com/bitcoin/bips](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)

## Licença

MIT
