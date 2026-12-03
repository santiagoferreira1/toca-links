# Toca do Roshan · Landing page

Página de links da **Toca do Roshan · Luderia**, loja de aluguel de jogos de tabuleiro em Russas/CE. É o link da bio do Instagram [@tocadoroshan_](https://instagram.com/tocadoroshan_) e reúne tudo num lugar só: aluguel, vitrine do acervo, eventos, grupo do WhatsApp, contato, endereço e tabela de preços.

**No ar:** https://santiagoferreira1.github.io/toca-links/

![Prévia da Toca do Roshan](og-image.png)

## O que tem na página

- **Logo animada:** a montanha facetada com o Roshan na caverna, que olha para baixo, passa os olhos pelo acervo e pisca. A joia na testa brilha de vez em quando.
- **Ver acervo e alugar:** link de aluguel na plataforma BGE, com os 3 passos (escolher, retirar, devolver).
- **Vitrine do acervo:** catálogo público do BGE, só para olhar os jogos.
- **Eventos:** cartão automático do próximo evento (data, horário, local e link) e o botão do **Bingo da Toca**.
- **Comunidade:** grupo da Toca no WhatsApp.
- **Fale com a gente:** WhatsApp com mensagem pronta e localização da loja no Google Maps.
- **Quanto custa:** tabela de preços por categoria.
- **Prévia do link:** imagem, título e descrição que aparecem quando o link é compartilhado no WhatsApp, Instagram ou Facebook, e o ícone da aba do navegador.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira: estrutura, estilos, animação e o script do cartão de eventos |
| `og-image.png` | Imagem da prévia do link (1200 × 630) |
| `favicon.ico`, `favicon-32.png` | Ícone da aba do navegador |
| `apple-touch-icon.png` | Ícone quando o site é salvo na tela inicial do celular |
| `README.md` | Este arquivo |

Todos ficam na raiz do repositório, fora de pastas.

## Como cadastrar o próximo evento

No fim do `index.html` há um bloco marcado **PRÓXIMO EVENTO**. Só ele precisa ser editado:

```js
var PROXIMO_EVENTO = {
  titulo: "Bingo da Toca",
  data: "2026-12-05",          // AAAA-MM-DD. Deixe "" para mostrar "Nova data em breve"
  horario: "18h às 00h",
  local: "Maria Flor Eventos",
  endereco: "R. Dr. João Maciel Pereira, 2397 · N. Sra. de Fátima",
  link: "https://bgevents.com.br/s/...",   // link do evento. "" leva ao grupo do WhatsApp
  botao: "Ver evento no BGE →"
};
```

Como o cartão se comporta:
- **Sem data:** mostra "Nova data em breve" e leva ao grupo do WhatsApp.
- **Com data:** mostra o dia da semana, a data, o horário e o local. Na véspera aparece "Amanhã" e no dia aparece "Hoje à noite".
- **Depois do evento:** à meia-noite do dia, volta sozinho para "Nova data em breve".

## Como editar outras coisas

Use **Ctrl+F** no `index.html` para achar o trecho:

| Quero mudar... | Procure por |
|---|---|
| Preços | `R$` |
| Número do WhatsApp | `wa.me` (o número aparece no link e no texto) |
| Link de aluguel | `accept-invite` |
| Vitrine | `bgevents.com.br/c/` |
| Grupo do WhatsApp | `chat.whatsapp.com` |
| Endereço da loja | `Como chegar` |
| Site do bingo | `bingo-toca` |

Mexa só no texto entre as tags. Por exemplo, em `<b>WhatsApp</b>`, troque só a palavra e deixe o `<b>` e o `</b>`. Se algo quebrar, o histórico de commits guarda todas as versões anteriores.

## Como publicar (GitHub Pages)

1. Suba os arquivos na raiz do repositório (**Add file → Upload files → Commit changes**).
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em 1 ou 2 minutos o site atualiza em `https://santiagoferreira1.github.io/toca-links/`.

O WhatsApp guarda a prévia de links que já foram enviados. Para ver uma imagem nova, mande o link numa conversa onde ele ainda não foi enviado.

## Tecnologias

- HTML, CSS e JavaScript puros, num único arquivo, sem framework e sem etapa de build
- Logo e ícones em SVG feitos à mão, com animação em CSS (respeita `prefers-reduced-motion`)
- Layout responsivo pensado primeiro para o celular
- Fontes Anton, Oswald e Figtree (Google Fonts)
- Metatags Open Graph para a prévia nas redes sociais
- Hospedagem gratuita no GitHub Pages

## Identidade visual

| Cor | Hex |
|---|---|
| Laranja | `#F28C1B` |
| Brasa | `#D2610F` |
| Rocha | `#9A3208` |
| Toca (grafite) | `#1E1C1A` |
| Joia | `#FFF4E6` |
| Areia | `#EFE7DA` |

---

Toca do Roshan · Luderia · Russas, Ceará
