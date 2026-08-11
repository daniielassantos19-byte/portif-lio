# Documento de Requisitos — Portfólio IA Generativa

## 1. Visão geral

O arquivo analisado implementa uma página web de portfólio pessoal em HTML, com foco em Inteligência Artificial, programação e formação em IA Generativa. O conteúdo apresenta a formação, conhecimentos, tecnologias, projetos, jornada de aprendizagem, certificado e canais de contato da profissional Daniela Santos.

A implementação é predominantemente estática, utilizando HTML, Tailwind CSS via CDN, CSS customizado e JavaScript vanilla para interações de navegação, menu mobile, animações de revelação e alteração visual da barra de navegação.

> **Critério da análise:** os requisitos abaixo foram extraídos do HTML fornecido. Quando uma função é apenas representada visualmente, sem implementação funcional no código, ela é indicada como pendente/incompleta.

---

## 2. Objetivo do sistema

Disponibilizar um portfólio profissional responsivo que permita:

- Apresentar o perfil e a formação da profissional.
- Exibir conhecimentos técnicos e tecnologias exploradas.
- Apresentar projetos desenvolvidos.
- Demonstrar a jornada de aprendizagem.
- Exibir a certificação.
- Disponibilizar canais de contato.
- Oferecer navegação por âncoras entre as seções da página.
- Adaptar a navegação para dispositivos móveis.

---

## 3. Escopo funcional

### 3.1 Navegação

A página possui uma barra de navegação fixa com acesso às seguintes seções:

- Início
- Sobre
- Conhecimentos
- Tecnologias
- Projetos
- Contato
- Currículo

A navegação utiliza links internos por âncora (`#inicio`, `#sobre`, `#conhecimentos`, `#tecnologias`, `#projetos` e `#contato`).

### 3.2 Menu mobile

Em telas menores, a navegação desktop é substituída por um botão de menu.

Requisitos:

- Exibir botão de abertura do menu.
- Abrir o menu em tela cheia.
- Alterar o ícone de `menu` para `close`.
- Bloquear o scroll do documento enquanto o menu estiver aberto.
- Fechar o menu ao selecionar um link.
- Restaurar o scroll ao fechar o menu.
- Aplicar transição de opacidade durante abertura e fechamento.

### 3.3 Apresentação inicial

A seção inicial deve apresentar:

- Nome da profissional.
- Título relacionado à IA Generativa aplicada à programação.
- Tecnologias/áreas principais.
- Descrição profissional.
- Botão para conhecimentos.
- Botão para projetos.
- Foto de perfil.
- Elementos decorativos e animações.

### 3.4 Formação

A seção de formação apresenta:

- Curso: IA Generativa Aplicada à Programação.
- Instituição: SENAI Ary Torres.
- Carga horária: 48 horas.
- Professor: Leandro Toniati.
- Foco: Inteligência Artificial.
- Prática: Programação e APIs.

### 3.5 Conhecimentos

O sistema deve apresentar cartões para:

1. Conceitos de IA.
2. Machine Learning.
3. IA Generativa.
4. Python.
5. Desenvolvimento Web.
6. GitHub.
7. Java + IA.
8. APIs & Chatbots.

Cada cartão possui título, descrição e ícone.

### 3.6 Tecnologias

A interface apresenta chips para:

- ChatGPT
- Python
- Java
- HTML5 / CSS3
- JavaScript
- APIs REST
- GitHub

### 3.7 Projetos

Devem ser apresentados três projetos:

#### Projeto 1 — Jogo Web Interativo

Tecnologias indicadas:

- HTML
- CSS
- JavaScript

Descrição: jogo executado no navegador com lógica de programação.

#### Projeto 2 — App Desktop Java + IA

Tecnologias indicadas:

- Java
- IA

Descrição: aplicação Java com consumo de modelos de IA para processamento e análise de dados locais.

#### Projeto 3 — Chatbot Inteligente

Tecnologias indicadas:

- Python
- API

Descrição: assistente virtual integrado à API do ChatGPT, com conversas contextuais e auxílio em tarefas específicas.

Os cartões possuem botão **Ver projeto**, porém os links estão definidos como `#`; portanto, não existe no HTML uma URL funcional para os projetos.

### 3.8 Jornada de aprendizagem

A página apresenta nove etapas:

1. Fundamentos de Programação.
2. Introdução à IA.
3. Desenvolvimento Web Base.
4. JavaScript & Dinamismo.
5. Versionamento.
6. Python para Dados.
7. Java Orientado a Objetos.
8. Integração de APIs.
9. IA Generativa na Prática.

A jornada é apresentada visualmente em formato de timeline.

### 3.9 Certificado

A seção apresenta:

- Indicação de conclusão.
- Formação em destaque.
- Texto sobre certificação do curso.
- Imagem do certificado.
- Botão **Visualizar Certificado**.

O botão é visual, mas não possui evento JavaScript nem destino configurado no HTML.

### 3.10 Contato

A seção apresenta três canais:

- Email
- LinkedIn
- GitHub

Os três links estão definidos como `#`, portanto os destinos reais não estão configurados no arquivo analisado.

### 3.11 Rodapé

O rodapé apresenta:

- Nome/marca `IA Portfolio`.
- Mensagem institucional.
- Links para GitHub, LinkedIn e Email.
- Ano exibido como 2026.
- Placeholder `[SEU NOME]`.

Os links do rodapé também utilizam `#`.

---

## 4. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF-01 | O sistema deve apresentar uma página inicial de portfólio. |
| RF-02 | O sistema deve disponibilizar navegação entre as principais seções por âncoras. |
| RF-03 | O sistema deve disponibilizar navegação alternativa para dispositivos móveis. |
| RF-04 | O sistema deve permitir abrir e fechar o menu mobile. |
| RF-05 | O sistema deve impedir o scroll da página enquanto o menu mobile estiver aberto. |
| RF-06 | O sistema deve fechar o menu mobile após a seleção de um link. |
| RF-07 | O sistema deve apresentar informações da formação profissional. |
| RF-08 | O sistema deve apresentar conhecimentos técnicos em cartões. |
| RF-09 | O sistema deve apresentar as tecnologias exploradas. |
| RF-10 | O sistema deve apresentar os projetos desenvolvidos. |
| RF-11 | O sistema deve apresentar a jornada de aprendizagem em formato de timeline. |
| RF-12 | O sistema deve apresentar a certificação e sua imagem. |
| RF-13 | O sistema deve disponibilizar canais de contato. |
| RF-14 | O sistema deve apresentar rodapé com links institucionais. |
| RF-15 | O sistema deve aplicar animações de revelação durante a rolagem. |
| RF-16 | O sistema deve alterar visualmente a barra de navegação durante a rolagem. |
| RF-17 | O sistema deve permitir navegação por links de projeto quando os destinos forem configurados. |
| RF-18 | O sistema deve permitir visualizar o certificado por ação do botão correspondente quando um destino funcional for configurado. |

---

## 5. Requisitos não funcionais

### RNF-01 — Responsividade

A interface deve adaptar seu layout para desktop e dispositivos móveis. O HTML utiliza breakpoints do Tailwind, incluindo `md` e `lg`.

### RNF-02 — Desempenho visual

As animações devem utilizar transições e transformações CSS, evitando operações complexas no JavaScript.

### RNF-03 — Acessibilidade

Elementos interativos importantes devem possuir identificação acessível. O botão mobile possui `aria-label="Menu"` e a imagem de perfil possui texto alternativo.

### RNF-04 — Compatibilidade

A implementação deve funcionar em navegadores modernos com suporte a HTML5, CSS moderno, JavaScript e recursos utilizados pelo Tailwind CSS.

### RNF-05 — Responsividade da navegação

A navegação deve alternar entre menu desktop e menu mobile conforme o tamanho da viewport.

### RNF-06 — Identidade visual

A interface deve preservar o uso de tipografia Inter, JetBrains Mono para labels de código, gradientes, cards translúcidos e elementos visuais arredondados definidos no arquivo.

### RNF-07 — Dependências externas

A página depende de recursos externos:

- Tailwind CSS via CDN.
- Google Fonts.
- Material Symbols.
- Imagens hospedadas externamente.

A indisponibilidade desses recursos pode alterar a apresentação visual da página.

---

## 6. Principais classes CSS

As principais classes customizadas identificadas são:

### `.glass-card`

Responsável pelo efeito visual de cartão translúcido.

Características:

- Fundo semitransparente.
- `backdrop-filter: blur(12px)`.
- Borda translúcida.
- Sombra.
- Pseudo-elemento para acabamento em gradiente.

### `.hover-lift`

Responsável pela interação visual de elevação.

Comportamento:

- Transição de transformação.
- Transição de sombra.
- Ao passar o mouse, desloca o elemento aproximadamente 4px para cima.

### `.animate-float`

Aplica animação contínua de flutuação.

A animação `float` alterna a posição vertical do elemento entre sua posição original e aproximadamente `-10px`.

### `.gradient-text`

Aplica texto com gradiente utilizando `background-clip`.

### `.timeline-line`

Cria a linha vertical da timeline através de `::before`.

Em telas maiores, a linha é posicionada no centro da área.

### `.reveal`

Inicialmente deixa seções transparentes e deslocadas verticalmente.

### `.reveal.active`

Estado ativado pelo JavaScript para exibir a seção e remover o deslocamento.

---

## 7. Principais componentes/classes lógicas

O HTML não possui classes JavaScript em formato de `class`, nem framework de componentes. A lógica está implementada por elementos DOM, variáveis e funções.

### 7.1 `menuBtn`

Referência ao botão do menu mobile:

```text
document.getElementById('mobile-menu-btn')
```

Responsabilidade:

- Detectar o clique para abrir/fechar o menu.
- Alterar o ícone entre `menu` e `close`.

### 7.2 `mobileMenu`

Referência ao container do menu mobile:

```text
document.getElementById('mobile-menu')
```

Responsabilidade:

- Controlar visibilidade.
- Controlar opacidade.
- Representar o estado visual do menu.

### 7.3 `mobileLinks`

Coleção dos links internos do menu mobile.

Responsabilidade:

- Fechar o menu quando o usuário seleciona uma opção.

### 7.4 `isMenuOpen`

Variável booleana responsável por manter o estado lógico do menu.

Estados:

- `false`: menu fechado.
- `true`: menu aberto.

### 7.5 `reveal()`

Função responsável pela animação de entrada das seções.

Comportamento:

1. Obtém todos os elementos `.reveal`.
2. Verifica a posição vertical de cada elemento.
3. Compara a posição com a altura da janela.
4. Adiciona `.active` quando o elemento entra na área visível.

### 7.6 `navbar`

Referência à barra de navegação fixa.

Responsabilidade:

- Detectar rolagem.
- Adicionar sombra após `scrollY > 20`.
- Alterar o fundo de `bg-white/60` para `bg-white/80`.

---

## 8. Modelo de componentes da interface

A estrutura funcional pode ser organizada nos seguintes componentes:

```text
Portfolio
├── Navbar
│   ├── Brand
│   ├── DesktopNavigation
│   ├── CurriculumLink
│   └── MobileMenu
├── Hero
│   ├── Profile
│   ├── Introduction
│   └── CTAButtons
├── Formation
│   └── FormationCard
├── Knowledge
│   └── KnowledgeCard[]
├── Technologies
│   └── TechnologyChip[]
├── Projects
│   └── ProjectCard[]
├── LearningJourney
│   └── TimelineStep[]
├── Certificate
│   ├── CertificateDescription
│   ├── CertificateImage
│   └── CertificateButton
├── Contact
│   └── ContactLink[]
└── Footer
    ├── Brand
    ├── SocialLinks
    └── Copyright
```

---

## 9. Fluxos principais

### Fluxo 1 — Navegação desktop

1. Usuário acessa o portfólio.
2. Visualiza a barra de navegação.
3. Seleciona uma seção.
4. O navegador navega para a âncora correspondente.

### Fluxo 2 — Navegação mobile

1. Usuário acessa em viewport mobile.
2. O botão de menu é exibido.
3. Usuário toca no botão.
4. Menu fullscreen é exibido.
5. Scroll da página é bloqueado.
6. Usuário seleciona uma seção.
7. Menu é fechado.
8. Scroll é restaurado.

### Fluxo 3 — Revelação durante scroll

1. Usuário inicia a rolagem.
2. O evento `scroll` chama `reveal()`.
3. A função verifica a posição dos elementos.
4. Elementos visíveis recebem `.active`.
5. A animação CSS apresenta o conteúdo.

### Fluxo 4 — Alteração da navbar

1. Usuário rola a página.
2. O evento de scroll verifica `window.scrollY`.
3. Quando ultrapassa 20px, a navbar recebe sombra e fundo mais opaco.
4. Ao retornar para o topo, os estilos são revertidos.

---

## 10. Estrutura de dados identificada

Não existe banco de dados, API própria, JSON ou estrutura persistente no HTML.

Os dados do portfólio são estáticos e estão diretamente incorporados no markup.

Principais entidades conceituais:

### Perfil

- Nome
- Formação
- Descrição
- Foto

### Formação

- Curso
- Instituição
- Carga horária
- Professor
- Foco
- Prática

### Conhecimento

- Nome
- Descrição
- Ícone

### Tecnologia

- Nome
- Ícone
- Estilo visual

### Projeto

- Nome
- Tecnologias
- Descrição
- Imagem
- Link

### Jornada

- Número da etapa
- Título
- Descrição

### Contato

- Tipo
- Link

---

## 11. Integrações e dependências

### Externas

- Tailwind CSS CDN.
- Google Fonts.
- Material Symbols.
- Imagens externas do Googleusercontent.

### Internas

Não foram identificadas chamadas `fetch`, AJAX, WebSocket ou APIs próprias no JavaScript.

Apesar de o conteúdo mencionar APIs REST e API do ChatGPT, o HTML do portfólio não implementa essas integrações. Elas são apresentadas como conhecimento/projeto descrito no conteúdo.

---

## 12. Pendências identificadas

### Alta prioridade

1. Configurar URL real dos projetos.
2. Configurar link real do certificado.
3. Configurar endereço de email.
4. Configurar URL do LinkedIn.
5. Configurar URL do GitHub.
6. Substituir `[SEU NOME]` no rodapé.
7. Configurar o link do currículo.

### Média prioridade

1. Revisar o título da seção inicial, que contém repetição relacionada a “Programação”.
2. Garantir que o botão “Visualizar Certificado” tenha comportamento definido.
3. Validar textos e informações profissionais antes da publicação.
4. Avaliar dependências externas para publicação em produção.

---

## 13. Critérios de aceite

- [ ] A página abre corretamente em navegador moderno.
- [ ] A navegação desktop direciona para todas as seções existentes.
- [ ] O menu mobile abre e fecha corretamente.
- [ ] O scroll é bloqueado com o menu mobile aberto.
- [ ] Os links mobile fecham o menu após seleção.
- [ ] As seções com `.reveal` aparecem durante a rolagem.
- [ ] A navbar altera seu estado visual durante a rolagem.
- [ ] Os cartões de conhecimentos são exibidos corretamente.
- [ ] As tecnologias são apresentadas.
- [ ] Os três projetos são apresentados.
- [ ] A timeline possui nove etapas.
- [ ] O certificado é exibido.
- [ ] Os canais de contato são apresentados.
- [ ] Os links externos possuem destinos reais antes da publicação.
- [ ] O placeholder `[SEU NOME]` é removido antes da publicação.
- [ ] A interface permanece utilizável em desktop e mobile.
---
## 14. Resumo técnico
O projeto analisado é um **portfólio web estático e responsivo**, estruturado em uma única página HTML. Sua principal finalidade é apresentar formação, conhecimentos, tecnologias, projetos e contatos relacionados à área de Inteligência Artificial e programação.
A camada visual utiliza **Tailwind CSS**, CSS customizado, Google Fonts e Material Symbols. A camada de comportamento utiliza **JavaScript vanilla**, concentrada em três mecanismos principais: menu mobile, animação de revelação durante scroll e alteração visual da navbar.
Não foram identificadas funcionalidades de backend, persistência de dados ou integrações de API implementadas no próprio HTML. As referências a ChatGPT, APIs REST e outras tecnologias fazem parte principalmente do conteúdo demonstrativo do portfólio.
### Principais funções
- `reveal()`
- Handler de abertura/fechamento do menu mobile.
- Handler de fechamento dos links mobile.
- Handler de scroll da navbar.
### Principais classes CSS
- `.glass-card`
- `.hover-lift`
- `.animate-float`
- `.gradient-text`
- `.timeline-line`
- `.reveal`
- `.reveal.active`
### Principais componentes conceituais
- Navbar
- MobileMenu
- Hero
- Formation
- KnowledgeCard
- TechnologyChip
- ProjectCard
- LearningJourney
- Certificate
- Contact
- Footer
