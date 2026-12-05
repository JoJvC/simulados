# Simulados

Simulados de questões de provas anteriores, como páginas estáticas. HTML + JS puro:
sem build, sem dependências, sem servidor. Hospedado no GitHub Pages.

**Acesse:** https://SEU-USUARIO.github.io/simulados/

## Simulados

### `veterinaria/`

Conhecimentos Específicos de três provas Cesgranrio para Analista Ambiental — 128 questões.

| Prova | Cargo | Questões |
|---|---|---|
| Transpetro 2023 | Analista Ambiental Júnior | 49 |
| Petrobras 2011 | Analista Ambiental Júnior – Biologia | 49 |
| Petrobras Biocombustível 2010 | Analista Ambiental Júnior | 30 |

Apenas Conhecimentos Específicos — Língua Portuguesa e Inglesa ficaram de fora.

Blocos temáticos: Ecologia e Biodiversidade (17) · Biologia, Química e Métodos
Quantitativos (15) · Monitoramento Ambiental e Ecotoxicologia (8) · Poluição Atmosférica
e Mudanças Climáticas (9) · Recursos Hídricos e Efluentes (11) · Resíduos Sólidos (5) ·
Solos e Áreas Contaminadas (9) · Legislação Ambiental e Unidades de Conservação (15) ·
Licenciamento e Avaliação de Impacto Ambiental (6) · Gestão Ambiental e Normas
Técnicas (9) · Gestão de Riscos e Emergências (7) · Petróleo, Gás e Biocombustíveis (7) ·
Educação Ambiental e Sustentabilidade (10).

Dificuldade: 29 Fácil · 67 Média · 32 Difícil.

### `ti/`

Conhecimentos Específicos de três provas Cesgranrio de Análise de Sistemas / Processos de
Negócio, organizados pelos 9 blocos da Ênfase 5 do edital Transpetro 2026 — 123 questões.

| Prova | Cargo | Questões |
|---|---|---|
| Petrobras 2018 | Analista de Sistemas Júnior – Processos de Negócio | 35 |
| Transpetro 2018 | Analista de Sistemas Júnior – Processos de Negócio | 39 |
| Transpetro 2023 | Análise de Sistemas – Processos de Negócios | 49 |

Blocos: Arquitetura de Dados (29) · Gerenciamento de Projetos e Produtos (19) · Processos de
Negócio (10) · Gestão e Governança de TI (7) · Engenharia de Software (17) · UX (5) ·
Análise de Dados e BI (7) · Lógica Matemática (10) · Segurança da Informação (19).

Dificuldade: 53 Fácil · 52 Média · 18 Difícil. Aderência ao edital: 111 Direta · 12 Parcial
(filtro próprio na tela inicial). 27 questões fora do edital ficaram de fora.

Cada questão tem o recorte da prova original em `ti/imagens/` (WebP). As 9 que dependem de
figura (diagramas E-R, Venn, tabelas) já abrem com a imagem; nas demais, o botão
**Ver questão original** mostra o recorte.

## Funcionalidades de cada simulado

- Filtros por bloco temático, prova e dificuldade.
- Quantidade configurável (10/20/30/50/todas) e ordem aleatória (Fisher–Yates).
- Resposta em dois cliques: escolher a alternativa, depois **Responder**.
- Progresso salvo em `localStorage` — dá para fechar e retomar de onde parou.
- Relatório com % geral, desempenho por bloco, por dificuldade e por prova,
  lista das questões erradas e opção de refazer só os erros.
- Modo escuro automático; coluna única que funciona no celular.

## Estrutura

```
.
├── index.html          hub com os cartões dos simulados
├── veterinaria/
│   ├── index.html      interface, lógica e relatório
│   └── questoes.js     window.QUESTOES = [ ... ]
└── ti/
    ├── index.html      idem, + filtro de aderência e imagem da questão
    ├── questoes.js
    └── imagens/        recorte de cada questão (WebP)
```

## Formato dos dados

Os dados ficam em `.js` (e não `.json`) de propósito: assim a página funciona também
aberta direto do disco, sem servidor — `file://` bloqueia `fetch` de JSON.

```js
window.QUESTOES = [
  {
    "id": "Q001",
    "prova": "Transpetro 2023",
    "empresa": "Transpetro",
    "ano": 2023,
    "cargo": "Analista Ambiental Júnior",
    "num": 21,
    "categoria": "1. Ecologia e Biodiversidade",   // prefixo numérico ordena os filtros
    "tema": "Serviços ambientais",
    "dificuldade": "Fácil",                        // "Fácil" | "Média" | "Difícil"
    "dependeFigura": false,
    "enunciado": "Texto completo...\ncom quebras de linha",
    "alternativas": ["A...", "B...", "C...", "D...", "E..."],
    "gabarito": "D"
  }
]
```

O simulado de TI acrescenta três campos opcionais: `"banca"`, `"aderencia"`
(`"Direta"` | `"Parcial"`) e `"imagem"` (caminho relativo do recorte, ex.
`"imagens/transpetro_2023_q27.webp"`).

A página monta os filtros a partir dos valores encontrados no array, então acrescentar
provas ou corrigir uma classificação é só editar `questoes.js`. Se uma prova tiver 4
alternativas em vez de 5, a interface já funciona (itera sobre o array); só o relatório
de letras usa a constante `LETRAS`.

As questões vêm da camada de texto dos cadernos oficiais. 18 delas se apoiam em figuras
ou quadros do caderno impresso que não estão reproduzidos aqui: essas exibem um aviso e
podem ser escondidas pelo filtro "ocultar questões que dependem de figura".

## Acrescentar um novo simulado

1. Crie a subpasta da área (ex.: `ambiental/`).
2. Copie `index.html` de um simulado existente e ajuste o `<h1>` e o subtítulo.
3. Gere o `questoes.js` no formato acima.
4. Adicione um cartão em `index.html` da raiz.

## Rodar localmente

Abra `index.html` com duplo clique — não precisa de servidor.
