# Alugar

**Sistema de aluguel de quadras esportivas para condomínios.**

Projeto Interdisciplinar 1 — Curso de Gestão da Tecnologia da Informação — IFPR Câmpus Pinhais — 2026.02

> **Status:** em planejamento e prototipação. Ainda não há versão funcional do sistema.

## Links

- 🌐 **Página do projeto:** `https://felipefarias1231-hue.github.io/Projeto-Alugar/`
- 📱 **Protótipo mobile:** https://sporty-reserve-app-mobile.lovable.app/
- 📄 **Documentação:** pasta [`docs/`](docs/)

## Sobre o projeto

Em muitos condomínios, a administração das quadras depende de mensagens, planilhas e grupos de conversa. Esses meios são pouco centralizados, dificultam a visualização dos horários disponíveis e geram conflitos de reserva.

O **Alugar** propõe uma solução digital para organizar informações de quadras e horários e permitir que os usuários consultem a disponibilidade e façam reservas de forma estruturada.

**Público-alvo inicial:** condomínios com quadras esportivas, seus administradores, moradores e usuários autorizados. No futuro, a proposta poderá ser adaptada para espaços esportivos públicos ou estabelecimentos que aluguem quadras.

## Funcionalidades

| Funcionalidade | Situação |
|---|---|
| Cadastro de quadras e horários | Planejada |
| Consulta de disponibilidade | Planejada |
| Criação e cancelamento de reservas | Planejada |
| Autorização de moradores, bloqueio de quadras e regras de uso | Proposta |
| Protótipo mobile das telas | Em desenvolvimento |

## Documentação

| Documento | Conteúdo |
|---|---|
| [Requisitos](docs/requisitos.md) | Escopo, requisitos funcionais e não funcionais, histórias de usuário |
| [Arquitetura e dados](docs/arquitetura.md) | Arquitetura, modelo de dados preliminar (DER com 20 tabelas), diagrama de classes e regras de negócio |
| [Protótipo mobile](docs/prototipo.md) | Acesso, fluxo e telas do protótipo |

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| HTML e CSS | Estrutura e apresentação da página do projeto |
| Lovable | Criação do protótipo mobile |
| Git e GitHub | Versionamento do código |
| GitHub Pages | Publicação da página do projeto |

Back-end e banco de dados ainda serão definidos. O modelo de dados preliminar (20 tabelas, das quais 9 formam o núcleo da versão inicial) já está descrito em [`docs/arquitetura.md`](docs/arquitetura.md), junto com o diagrama de classes.

## Estrutura do repositório

```
├── index.html          # página do projeto (GitHub Pages)
├── assets/
│   ├── css/style.css
│   ├── js/
│   └── imagens/
├── docs/
│   ├── requisitos.md
│   ├── arquitetura.md
│   └── prototipo.md
├── README.md
└── LICENSE
```

## Como visualizar

Abra o arquivo `index.html` em um navegador ou acesse a página publicada. Não é necessário instalar dependências.

## Equipe

- **Felipe Gabriel Farias Batista** — projeto individual: levantamento de requisitos, pesquisa com usuários, prototipação, modelagem, desenvolvimento, testes e documentação.

## Referências

1. AHMAD, M. F. et al. *Sports Facility Reservation System (STFS): Development and Usability Study.* 2024. https://ieeexplore.ieee.org/document/10649875
2. SA'ADAH, M. N. et al. *Development of a Web-Based Sport Center Reservation System with Dashboard Analytical for Booking Optimization.* 2025. https://ejurnal.pnl.ac.id/JAISE/article/view/6895
3. FASIRA, I. Sistema de Informação Reservação de Edifício Esportivo baseado em UML. *Computing Insight: Journal of Computer Science*, v. 7, n. 1, 2025. DOI 10.30651/comp_insight.v7i1.26210. https://journal.um-surabaya.ac.id/CI/article/view/26210
