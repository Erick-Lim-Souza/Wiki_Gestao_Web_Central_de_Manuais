# Wiki Gestão Web – Central de Manuais

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.4.0-00A86B)
![Manuais](https://img.shields.io/badge/manuais-21-007A85)
![HTML](https://img.shields.io/badge/HTML5-arquivo%20%C3%BAnico-E34F26)
![Tailwind](https://img.shields.io/badge/Tailwind%20CSS-CDN-38BDF8)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E)

Portal web da equipe de suporte da Wiki Sistemas para **consultar, estudar e baixar em PDF** os manuais passo a passo do **Wiki Gestão Web**.

Cada manual mostra as telas do sistema com o passo a passo, o que cada botão faz, as mensagens que aparecem, as dúvidas comuns dos clientes e um roteiro prático para treinar.

O portal é um **arquivo único** (`index.html`): não tem banco de dados nem servidor de aplicação, então basta abrir no navegador ou publicar em qualquer hospedagem estática.

> [!IMPORTANT]
> **Uso interno da equipe de suporte.** Este portal é material de trabalho e treinamento do suporte. Ele **não é material para clientes**: não envie o link, os PDFs ou prints do portal para clientes. Use o conteúdo para entender a tela e orientar o cliente com as suas palavras.

---

## Sumário

- [Funcionalidades](#funcionalidades)
- [Módulos e manuais](#módulos-e-manuais)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Como usar](#como-usar)
- [Como atualizar ou adicionar manuais](#como-atualizar-ou-adicionar-manuais)
- [O que mudou desde a versão 1.0](#o-que-mudou-desde-a-versão-10)
- [Tecnologias](#tecnologias)
- [Links](#links)

---

## Funcionalidades

**Navegação**
- **Tela inicial:** explica para que serve a central, o intuito e como usar, com o aviso de uso interno.
- **Menu lateral por módulo do ERP:** cada módulo tem a cor e o ícone do sistema e uma **seta** que mostra os manuais dele direto no menu.
- **Subgrupos no menu:** por exemplo, Integração › **Marketplaces** › Shopee / Mercado Livre / TikTok Shop.
- **Menu recolhível (computador):** o botão no topo do menu deixa só os ícones dos módulos, para estudar com a tela maior. O portal lembra a escolha.
- **Celular:** o botão ☰ abre o menu por cima da tela.
- **Busca global:** procura em todos os manuais, inclusive nos passos, nas tabelas, nos botões, nos filtros, nos cards e gráficos do B.I. e nas dúvidas comuns. Quando a busca bate em uma dúvida do FAQ, o card mostra o selo **"respostas no FAQ"**, que leva direto à aba de dúvidas já filtrada.

**Leitor de manual (4 abas)**
- **Passo a Passo:** sumário lateral fixo, caminho de acesso e, em cada tela, introdução, passos numerados, tabelas (campos, colunas, mensagens) e observações. Nos manuais de B.I. aparecem também os filtros, as fórmulas dos cards e a explicação dos gráficos.
- **Dúvidas Comuns:** FAQ pesquisável, em acordeão, com respostas padronizadas para as perguntas mais frequentes dos clientes.
- **Roteiro Prático:** checklist para treinar em base de teste. O progresso fica salvo no navegador.
- **Visualizar PDF:** leitor embutido com o PDF oficial do manual (pasta `pdfs/`).

**Download do PDF**
1. Se o portal estiver hospedado (`http://` ou `https://`) e o arquivo existir em `pdfs/`, baixa o **PDF oficial**.
2. Se não, **gera na hora** um PDF formatado com todo o conteúdo do manual (jsPDF), sem erro 404.

> O portal é **somente leitura**: o antigo gerenciador "Gerenciar / Subir PDFs" foi retirado. Os PDFs oficiais são publicados na pasta `pdfs/`.

**Geral**
- **Tema claro e escuro.**
- **Página Versões & Desenvolvimento:** changelog e roadmap.
- **Rodapé:** acesso ao Wiki Gestão Web (tela de login) e ao canal da Wiki no YouTube.

---

## Módulos e manuais

O menu segue os módulos do ERP: Config. Gerais, Estoque, Comercial, Integração, Financeiro, Produção, Representação, Compras, Fiscal, CRM e Dashboard (Power BI), mais a área **Extra**.

Os módulos ainda sem manual aparecem como **"Documentação em preparação"**.

### Manuais publicados (v1.4.0)

| Nº | Módulo | Manual | Arquivo PDF esperado em `pdfs/` |
|---|---|---|---|
| 01 | Dashboard › Comercial | B.I – Análise de Vendas | `01 - BI Analise de Vendas - Passo a passo.pdf` |
| 02 | Dashboard › Comercial | B.I – Geolocalização | `02 - BI Geolocalizacao - Passo a passo.pdf` |
| 03 | Dashboard › Comercial | B.I – Análise Clientes e Vendedores | `03 - BI Clientes e Vendedores - Passo a passo.pdf` |
| 04 | Dashboard › Comercial | B.I – Análise de Produtos | `04 - BI Produtos - Passo a passo.pdf` |
| 05 | Dashboard › Financeiro | B.I – Fluxo de Caixa - Anual | `05 - BI Fluxo de Caixa Anual - Passo a passo.pdf` |
| 06 | Dashboard › Financeiro | B.I – Análise de DRE | `06 - BI Analise de DRE - Passo a passo.pdf` |
| 07 | Dashboard › Produção | B.I – Posição da Produção | `07 - BI Posicao da Producao - Passo a passo.pdf` |
| 08 | Dashboard › Produção | B.I – Ordem de Produção | `08 - BI Ordem de Producao - Passo a passo.pdf` |
| 09 | Integração | Fluxo Geral do Pedido e dos Produtos | `09 - Integracao Fluxo Geral - Passo a passo.pdf` |
| 10 | Integração | Tray | `10 - Integracao Tray - Passo a passo.pdf` |
| 11 | Integração | Bling | `11 - Integracao Bling - Passo a passo.pdf` |
| 12 | Integração | NuvemShop | `12 - Integracao NuvemShop - Passo a passo.pdf` |
| 13 | Integração | WooCommerce | `13 - Integracao WooCommerce - Passo a passo.pdf` |
| 14 | Integração | Correios (Pré-Postagem) | `14 - Integracao Correios Pre-Postagem - Passo a passo.pdf` |
| 15 | Integração | Vesti | `15 - Integracao Vesti - Passo a passo.pdf` |
| 16 | Integração | ViaShop | `16 - Integracao ViaShop - Passo a passo.pdf` |
| 17 | Integração | Shopify | `17 - Integracao Shopify - Passo a passo.pdf` |
| 18 | Integração | Magazord | `18 - Integracao Magazord - Passo a passo.pdf` |
| 19 | Integração › Marketplaces | Shopee | `19 - Integracao Marketplaces Shopee - Passo a passo.pdf` |
| 20 | Integração › Marketplaces | Mercado Livre | `20 - Integracao Marketplaces Mercado Livre - Passo a passo.pdf` |
| 21 | Integração › Marketplaces | TikTok Shop | `21 - Integracao Marketplaces TikTok Shop - Passo a passo.pdf` |

Os manuais **10 a 21** são da versão detalhada: cada tela tem introdução e tabelas. Também existem em Word (`Manual_<Nome>_Detalhado.docx`), fora deste repositório.

---

## Estrutura de pastas

```text
/
├── index.html      # o portal inteiro (HTML + CSS + JavaScript + conteúdo dos manuais)
├── README.md
└── pdfs/           # opcional: PDFs oficiais dos manuais
    ├── 01 - BI Analise de Vendas - Passo a passo.pdf
    ├── ...
    └── 21 - Integracao Marketplaces TikTok Shop - Passo a passo.pdf
```

> [!NOTE]
> Converta os manuais (`.docx`) para `.pdf` e mantenha os nomes **exatamente** como na tabela acima, para o portal achar os PDFs oficiais. Se um PDF não existir, o portal gera um automaticamente com o conteúdo do manual.

---

## Como usar

### Abrir direto no navegador
Dê dois cliques no `index.html` (Chrome, Edge ou Firefox). Tudo funciona, mas com o arquivo aberto direto (`file://`) o navegador, por segurança, não deixa o portal ler a pasta `pdfs/`. Nesse caso o botão de PDF gera o arquivo na hora. Para ver os PDFs oficiais, use um servidor local ou a hospedagem.

### Servidor local
Na pasta do projeto, rode um dos comandos e abra `http://localhost:8080`:

```bash
python -m http.server 8080
```

```bash
npx serve . -l 8080
```

### Publicar
Qualquer hospedagem de arquivos estáticos serve: GitHub Pages, Netlify, Vercel, Cloudflare Pages ou um servidor da intranet (IIS, Nginx, Apache). Envie o `index.html` e, se quiser, a pasta `pdfs/`.

> [!WARNING]
> Como o conteúdo é de uso interno, prefira publicar em local com acesso restrito à equipe (intranet ou repositório/hospedagem privada).

---

## Como atualizar ou adicionar manuais

Todo o conteúdo fica no próprio `index.html`, dentro da tag `<script>`, na constante **`MANUALS`**. Cada manual é um objeto:

```js
{
    num: '19',                          // número exibido (ordem)
    id: 'int-mkp-shopee',               // identificador único
    areaId: 'integracao',               // módulo do menu (ver AREAS / ERP_AREAS / EXTRA_AREAS)
    submodule: 'Geral',                 // submódulo (usado no Dashboard e no Extra)
    group: 'Marketplaces',              // opcional: subgrupo no menu lateral
    groupLabel: 'Shopee',               // opcional: nome curto dentro do subgrupo
    title: 'Integração – Marketplaces – Shopee',
    pdfPath: 'pdfs/19 - Integracao Marketplaces Shopee - Passo a passo.pdf',
    pdfName: '19 - Integracao Marketplaces Shopee - Passo a passo.pdf',
    detailed: true,                     // manual detalhado
    summary: 'Resumo do manual.',
    access: 'Menu lateral > Integração > ...',
    simpleSteps: ['Passo rápido 1', 'Passo rápido 2'],
    screens: [{
        title: 'Nome da tela',
        access: 'Caminho no sistema',
        intro: 'Para que serve a tela.',
        steps: ['Passo 1', 'Passo 2'],
        tables: [{ title: 'Mensagens', cols: ['Mensagem', 'O que fazer'], rows: [['...', '...']] }],
        note: 'Observação.'
    }],
    buttons: [{ name: 'Novo', screen: 'Produtos', desc: 'O que o botão faz.' }],
    faq: [{ q: 'Pergunta do cliente', a: 'Resposta' }],
    practice: ['Item do roteiro prático']
}
```

Os manuais de **B.I. (01 a 08)** usam, no lugar de `screens`, os campos próprios do painel: `filters` (filtros), `cards` (indicadores e fórmulas), `charts` (gráficos), além de `faq` e `practice`. Para um novo painel, duplique um desses manuais.

**Boas práticas**
- **Versão:** ao publicar mudanças, atualize `APP_VERSION` e registre o que mudou na constante `CHANGELOG` (aparece na página Versões & Desenvolvimento).
- **Conteúdo antigo:** ao substituir um manual, mantenha a versão anterior comentada (`/* ... */`) logo acima da nova.
- **Configuração:** não coloque configuração nos manuais de integração (token, chaves de API, parâmetros de conexão). Ela é documentada separadamente na área **Extra**.

---

## O que mudou desde a versão 1.0

| Antes (1.0) | Agora (1.4.0) |
|---|---|
| 8 manuais de B.I. em 3 categorias | 21 manuais, organizados pelos módulos do ERP (B.I., Integrações e Marketplaces) |
| Gerenciador "Gerenciar / Subir PDFs" | Retirado: portal somente leitura, PDFs oficiais na pasta `pdfs/` |
| Tela inicial com todos os cards | Tela inicial explicativa, com aviso de uso interno |
| Menu fixo | Menu com setas, subgrupos e modo recolhido só com ícones |
| — | Manuais detalhados (introdução e tabelas por tela), página de versões e rodapé com links |

O histórico completo fica na página **Versões & Desenvolvimento** do portal.

---

## Tecnologias

- HTML5 + JavaScript (ES6+), sem framework e sem etapa de build
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [jsPDF](https://github.com/parallax/jsPDF) via CDN (geração de PDF no navegador)
- Google Fonts: Inter e JetBrains Mono
- Web Storage API (`localStorage`): tema, menu recolhido e progresso do roteiro prático

---

## Links

- **Wiki Gestão Web (acesso ao sistema):** https://app.wikisistemas.com.br/
- **Canal da Wiki Sistemas no YouTube:** https://www.youtube.com/@wikisistemas

---

**Versão da documentação:** 1.4.0 • Novembro/2026  
**Desenvolvido por** Erick Souza
