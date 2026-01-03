# Sistema de Execução Adaptativa (SaaS MVP)

> **Não é um planner.** É um sistema prescritivo de execução de estudos focado em quem tem dificuldade de constância (TDAH, autodidatas).

## 🎯 O Problema
Planners tradicionais exigem que o usuário tome decisões constantes ("O que estudo hoje?"). Nosso público-alvo sofre de paralisia de decisão e culpa ao falhar.

## 💡 Princípios do Produto (Inagociáveis)
1.  **Zero Telas em Branco:** O sistema sempre decide a próxima ação.
2.  **Execução > Planejamento:** O foco é iniciar o cronômetro, não organizar calendários.
3.  **Tolerância à Falha:** Se o usuário não consegue começar, o sistema reduz a carga (Botão "Modo Pânico") em vez de punir.
4.  **Interface Prescritiva:** Uma tela, uma ação, um botão gigante.

## 🏗 Arquitetura (Monorepo)

O projeto está organizado como um Monorepo simples para facilitar o desenvolvimento do MVP.

- **/frontend**: Aplicação React (Vite) + Tailwind. "Burra", apenas exibe o que a API manda.
- **/backend**: API (Node.js/Express ou Python). Onde vive o "Cérebro" (Algoritmo de Priorização).
- **/database**: Scripts SQL para o Supabase (PostgreSQL).
- **/docs**: Documentação de produto e regras de negócio.
- **/legado_prototipo**: O código original (HTML único) usado para validação inicial.

## 🚀 Como Rodar (Em Desenvolvimento)

### Pré-requisitos
- Node.js (v18+)
- Docker (Opcional, para banco local)

### Instalação
*(Instruções pendentes - preencher após setup do package.json)*

## 🛠 Stack Tecnológica
- **Front:** React, TailwindCSS, Lucide Icons
- **Back:** (A definir: Node.js ou Python)
- **Banco:** PostgreSQL (Supabase)
- **Infra:** Vercel (Front) + Render (Back)