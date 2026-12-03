# 🎓 Colégio Horizonte — Portal Escolar Integrado
## 1. O que é

O **Portal Escolar Integrado — Colégio Horizonte** é uma plataforma web completa que une a presença institucional pública de uma escola a um ambiente digital restrito de gestão acadêmica. Desenvolvido como projeto para a disciplina de **Desenvolvimento de Interfaces** do CEUB, o sistema centraliza a comunicação escolar e a rotina pedagógica em uma única interface responsiva e acessível.

## 2. O que faz / Para que serve

A aplicação atende aos diferentes perfis da comunidade escolar (visitantes, responsáveis, alunos e professores) por meio de três módulos integrados:

* **Vitrine Institucional (`index.html`):** Apresenta os segmentos de ensino (Fundamental, Médio e Técnico), exibe avisos e eventos em um carrossel interativo, oferece uma central de consulta com abas e filtro em tempo real (disciplinas, avisos e editais) e disponibiliza um formulário de contato validado para dúvidas e agendamento de visitas.
* **Autenticação por Perfil (`login.html`):** Controla o acesso à área restrita da escola, permitindo que estudantes e docentes entrem no sistema com perfis distintos.
* **Painel Acadêmico (`portal.html`):** Permite que alunos acompanhem seu boletim digital (notas, média final, frequência e situação) e que professores lancem ou atualizem notas e presenças no diário de classe com cálculo automático de aprovação, recuperação ou reprovação.

## 3. Valor / Diferencial

* **Acessibilidade Nativa (Padrão WCAG AA/AAA):** Conta com barra de acessibilidade persistente em todas as páginas, permitindo ajustar o tamanho das fontes (`A-`, `A`, `A+`), alternar entre **Modo Claro**, **Modo Escuro** e **Alto Contraste** (`21:1`), navegar integralmente pelo teclado e pausar animações automáticas.
* **Experiência Unificada (Site + Sistema):** Elimina a fragmentação comum em portais educacionais ao conectar a comunicação externa da instituição diretamente ao sistema acadêmico interno, mantendo identidade visual, paleta cromática e usabilidade consistentes.
* **Leveza e Rastreabilidade:** Construído com HTML5 semântico, CSS3 modularizado por variáveis e JavaScript puro (sem dependências pesadas), garantindo carregamento rápido, código limpo e regras de negócio claras e testáveis.

## 4. Slogan

> **"Conectando ensino, gestão e acessibilidade em um só horizonte."**

## 📁 Estrutura e Execução Rápida

```text
portal-escolar-horizonte/
├── index.html      # Página institucional e central de consulta
├── login.html      # Tela de autenticação (Aluno / Professor)
├── portal.html     # Painel acadêmico (Boletim e Diário de Classe)
├── style.css       # Estilos responsivos e paletas WCAG
├── script.js       # Lógica de acessibilidade, carrossel, filtros e cálculo de notas
└── README.md       # Documentação do projeto
```

1. Clone o repositório: `git clone https://github.com/seu-usuario/portal-escolar-horizonte.git`
2. Abra o arquivo `index.html` no navegador ou utilize o **Live Server** no VS Code.
