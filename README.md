# Traço Vivo — Arquitetura & Construção

Site institucional em HTML/CSS/JS puro (sem frameworks, sem build tools) para a Traço Vivo, escritório de arquitetura e construtora em Belo Horizonte/MG.

## Estrutura

```
traco-vivo-arquitetura/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Como visualizar

Basta abrir `index.html` no navegador, ou servir a pasta com um servidor HTTP simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Seções

- Header fixo com menu mobile (hamburger)
- Hero com imagem de fundo e CTAs
- Barra de contadores animados (projetos, anos, equipe, avaliação)
- Sobre a empresa com diferenciais
- Serviços (Projeto Arquitetônico, Construção Residencial, Reforma e Retrofit, Gestão de Obras)
- Como Trabalhamos (processo em 3 etapas)
- Planos de Consultoria (3 níveis)
- Depoimentos
- Contato (formulário demo + WhatsApp flutuante)
- Footer

## Tecnologias

- HTML5 semântico
- CSS3 (custom properties, grid, flexbox, animações)
- JavaScript vanilla (IntersectionObserver, requestAnimationFrame)
- Google Fonts: Big Shoulders Display + Inter
- Imagens: Pexels

## Paleta

- `--bg: #f7f6f4`
- `--bg-alt: #eeece8`
- `--card: #ffffff`
- `--border: #e0ddd6`
- `--text: #1c1c1a`
- `--text-muted: #6b675f`
- `--accent: #c1440e` (laranja queimado)
- `--accent-2: #2b2b28` (carvão)
