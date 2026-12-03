# 🎓 Colégio Horizonte — Portal Escolar Integrado
## 1. O que é

O **Portal Escolar Integrado — Colégio Horizonte** é uma plataforma web completa que une a presença institucional pública de uma escola a um ambiente digital restrito de gestão acadêmica. Desenvolvido como projeto para a disciplina de **Desenvolvimento de Interfaces** do CEUB, o sistema centraliza a comunicação escolar e a rotina pedagógica em uma única interface responsiva e acessível.

---

## 2. Para que serve

A aplicação atende aos diferentes perfis da comunidade escolar (visitantes, responsáveis, alunos e professores) por meio de três módulos integrados:

* **Vitrine Institucional (`index.html`):** Apresenta os segmentos de ensino (Fundamental, Médio e Técnico), exibe avisos e eventos em um carrossel interativo, oferece uma central de consulta com abas e filtro em tempo real (disciplinas, avisos e editais) e disponibiliza um formulário de contato validado para dúvidas e agendamento de visitas.
* **Autenticação por Perfil (`login.html`):** Controla o acesso à área restrita da escola, permitindo que estudantes e docentes entrem no sistema com perfis distintos.
* **Painel Acadêmico (`portal.html`):** Permite que alunos acompanhem seu boletim digital (notas, média final, frequência e situação) e que professores lancem ou atualizem notas e presenças no diário de classe com cálculo automático de aprovação, recuperação ou reprovação.

---

## 3. Diferencial

* **Acessibilidade Nativa (Padrão WCAG AA/AAA):** Conta com barra de acessibilidade persistente em todas as páginas, permitindo ajustar o tamanho das fontes (`A-`, `A`, `A+`), alternar entre **Modo Claro**, **Modo Escuro** e **Alto Contraste** (`21:1`), navegar integralmente pelo teclado e pausar animações automáticas.
* **Experiência Unificada (Site + Sistema):** Elimina a fragmentação comum em portais educacionais ao conectar a comunicação externa da instituição diretamente ao sistema acadêmico interno, mantendo identidade visual, paleta cromática e usabilidade consistentes.
* **Leveza e Rastreabilidade:** Construído com HTML5 semântico, CSS3 modularizado por variáveis e JavaScript puro (sem dependências pesadas), garantindo carregamento rápido, código limpo e regras de negócio claras e testáveis.

---

## 4. Nosso Slogan

> **"Conectando ensino, gestão e acessibilidade em um só horizonte."**

---

## 📈 Evolução e Histórico de Versões

O projeto foi construído de forma iterativa e incremental, com rastreabilidade de entregas no GitHub:

### `v0.9-beta` — Versão para demonstração antes da Release Final (Atual)
* **Painel Acadêmico Funcional (`portal.html`):** Implementação do boletim digital do aluno e do diário de classe interativo para professores, com cálculo automático de médias e status (`Aprovado`, `Recuperação`, `Reprovado`).
* **Acessibilidade Avançada:** Adição do tema de **Alto Contraste (`21:1`)**, link de salto ao conteúdo principal (`skip-link`), foco visível via teclado (`:focus-visible`) e botão de pausa no carrossel automático (WCAG 2.2.2).
* **Refinamento de Usabilidade:** Validação completa de campos com mensagens individuais e máscara de telefone no formulário de contato, filtro unificado para todas as abas de pesquisa e menu responsivo.

### `v0.7-beta` — Consolidação de Conteúdo e Autenticação
* **Finalização Institucional:** Substituição dos blocos provisórios (*WIP*) pelos conteúdos definitivos do curso Técnico em Desenvolvimento, cartões de diferenciais e aba de Editais e Bolsas.
* **Fluxo de Login (`login.html`):** Implementação da seleção de perfil (`Aluno` / `Professor`), botão para mostrar/ocultar senha e atalhos de preenchimento rápido para testes.

### `v0.4-alpha` — Protótipo Inicial (Primeiro Commit)
* **Base Arquitetural e Paleta WCAG:** Criação da estrutura inicial (`index.html`, `login.html`, `style.css`, `script.js`) com variáveis CSS para Modo Claro e Modo Escuro.
* **Barra de Acessibilidade Persistente:** Controles iniciais de tema e escala tipográfica (`A-`, `A`, `A+`) salvos no `localStorage`.
* **Componentes Estruturais:** Esqueleto do cabeçalho, carrossel manual de dois slides, cartões básicos de ensino, filtro inicial de disciplinas e simulações locais de envio de formulário.

---

## 📁 Estrutura e Execução Rápida

```text
portal-escolar-horizonte/
├── index.html      # Página institucional e central de consulta
├── login.html      # Tela de autenticação (Aluno / Professor)
├── portal.html     # Painel acadêmico (Boletim e Diário de Classe)
├── style.css       # Estilos responsivos e paletas WCAG
├── script.js       # Lógica de acessibilidade, carrossel, filtros e cálculo de notas
└── README.md       # Documentação e histórico de versões do projeto
```

1. Clone o repositório: `git clone https://github.com/seu-usuario/portal-escolar-horizonte.git`
2. Abra o arquivo `index.html` no navegador ou utilize a extensão **Live Server** no VS Code.
