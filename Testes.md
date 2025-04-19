# 📌 Documentação dos Testes Automatizados

### 📂 Localização dos Testes
- **Diretório** `test` **dentro do código:** `src/test/`
- **Arquivos que terminam com:** `.test.tsx`

### 🛠 Biblioteca Utilizada: **Jest**.

### ▶️ Como Rodar os Testes

Se estiver usando **npm**, execute o comando: `npm run test`

## Cobertura dos Testes

### 🔍 O Que É Avaliado na Cobertura?

- **Cobertura de Linhas**: Quantas linhas do código foram executadas durante os testes?
- **Cobertura de Funções**: Quantas funções foram chamadas e testadas?
- **Cobertura de Branches (Fluxos de Decisão)**: Se um código tem um `if/else`, todos os caminhos possíveis foram testados?
- **Cobertura de Instruções**: Todas as instruções do código foram executadas pelos testes?

### 📊 Como Visualizar o Relatório de Cobertura?

É gerado um relatório detalhando da cobertura de testes com o comando `npm run test`.

Esse comando exibirá um resumo da cobertura diretamente no terminal e criará um relatório em HTML dentro da pasta `coverage/`, que pode ser aberto no navegador para uma análise mais detalhada.