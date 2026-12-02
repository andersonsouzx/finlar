# Finlar — Gestão Financeira Familiar

Aplicação web desenvolvida em **Python** e **Flask** com persistência em **SQLite**, projetada para auxiliar famílias a organizarem sua renda mensal, definirem tetos de gastos por categoria e acompanharem despesas de forma visual e intuitiva.

> 🌐 **Acesse a demonstração online:** [Acessar o Finlar no PythonAnywhere](SEU_LINK_PYTHONANYWHERE)  
> *Nota: O ambiente hospedado permanecerá ativo durante **30 dias** para avaliação e testes. Cada visitante recebe uma sessão isolada automaticamente, permitindo testar lançamentos e edições sem interferir nos dados de outros usuários.*
---

## Prévia do Sistema

### 1. Tela Inicial (Landing Page)
Interface em *dark mode* com fundo animado em `<canvas>` e apresentação direta da proposta do sistema.

![Tela Inicial do Finlar](prints/landing.png)

### 2. Guia Rápido de Boas-Vindas
Modal exibido automaticamente no primeiro acesso da sessão com instruções objetivas de uso (reacessível a qualquer momento pelo botão de informação na barra superior).

![Guia Rápido do Finlar](prints/boas-vindas.png)

### 3. Painel de Controle Financeiro
Visão consolidada da renda familiar, despesas comprometidas, saldo restante, limites por categoria e histórico completo de lançamentos.

![Painel Principal do Finlar](prints/dashboard.png)

---

## Principais Funcionalidades

* **Indicadores Financeiros em Tempo Real:** Cálculo automático do total de despesas, percentual da renda comprometida e saldo restante.
* **Limites por Categoria com Rateio Inteligente:** Acompanhamento por barras de progresso que mudam de cor conforme o consumo (verde, amarelo acima de 80% e vermelho ao atingir ou ultrapassar 100%). Inclui opção de divisão automática sugerida da renda (Moradia 35%, Alimentação 22%, Contas Fixas 13%, Transporte 10% e Lazer 10%, mantendo 10% livres).
* **Gestão Completa de Lançamentos:** Cadastro e exclusão de despesas com data, categoria e modais de confirmação para evitar ações acidentais.
* **Isolamento por Sessão de Visitante:** Controle via `session` do Flask vinculado ao SQLite, criando uma base de demonstração independente para cada navegador/dispositivo e limpando sessões expiradas após 24 horas.
* **Modo de Teste Integrado:** Opções para **Limpar tudo** (zerar dados e começar do zero) ou **Restaurar demo** (retornar aos valores iniciais de exemplo).

---

## Tecnologias Utilizadas

* **Backend:** Python 3.12, Flask
* **Banco de Dados:** SQLite3
* **Frontend:** HTML5, CSS3, JavaScript (Canvas API), Jinja2, Bootstrap 5.3, Bootstrap Icons
* **Hospedagem:** PythonAnywhere

---

## Estrutura do Projeto

```text
orcamento-familiar/
├── prints/                 # Capturas de tela utilizadas na documentação
├── templates/
│   ├── landing.html        # Página inicial animada
│   └── index.html          # Painel principal de controle financeiro
├── app.py                  # Rotas Flask, regras de negócio e gestão do SQLite
├── .gitignore
└── README.md
```

---

## Como Executar Localmente

```bash
# Clonar o repositório
git clone https://github.com/andersonsouzx/finlar.git
cd finlar

# Criar e ativar o ambiente virtual
python -m venv venv
source venv/Scripts/activate  # No Windows (Git Bash)

# Instalar o Flask e iniciar a aplicação
pip install flask
python app.py
```

Após iniciar o servidor, acesse `http://127.0.0.1:5000` no navegador.