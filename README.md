# Site Nutri Pelissari

Site institucional da clínica **Nutri Pelissari** — Isabel Pelissari, nutricionista (CRN3 63656).
Página estática, sem build: é só HTML + CSS.

Publicado no GitHub Pages: https://samuelvarjao.github.io/site_nutri_pelissari/

## Estrutura

| Arquivo | O que é |
|---|---|
| `index.html` | A landing page inteira (hero, sobre, método, depoimentos, FAQ, contato) |
| `styles.css` | Entrada do design system — só faz `@import` dos tokens |
| `tokens/` | Cores, tipografia, espaçamento, sombras, fontes |
| `assets/` | Logos e foto |
| `.nojekyll` | Desliga o processamento Jekyll do GitHub Pages |

Gerado a partir do template `templates/site-institucional/SiteInstitucional.dc.html`
do Nutri Pelissari Design System.

## Rodar localmente

```bash
npx serve .
```

Ou abrir o `index.html` direto no navegador.

## Pendências de conteúdo

Os textos entre colchetes ainda são placeholders e precisam ser preenchidos:

- Formação, pós-graduações e especializações da Isabel (seção "Quem vai cuidar de você")
- Anos de experiência e número de pacientes atendidos
- Os 3 depoimentos reais de pacientes
- Resposta do FAQ "O atendimento é presencial ou online?"
- Foto da Isabel no consultório (hoje é um placeholder cinza)

Número de WhatsApp usado nos botões: **(11) 2547-4023** → `https://wa.me/551125474023`.
Para trocar, é só procurar por `wa.me/551125474023` no `index.html`.
