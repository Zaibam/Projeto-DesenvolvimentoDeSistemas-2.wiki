# Especificação Suplementar – Sistema de Gerenciamento de Biblioteca Comunitária

## Histórico de Revisões  
| Versão | Data       | Descrição                               | Autor      |  
|--------|------------|-----------------------------------------|------------|  
| 0.1    | 28/09/2025 | Primeira minuta com requisitos iniciais | [Seu Nome] |  

---

## Introdução  
Este documento descreve os principais requisitos funcionais e não funcionais do **Sistema de Gerenciamento de Biblioteca Comunitária**, incluindo regras de negócio que regem o funcionamento da aplicação.  

---

## Levantamento de Requisitos  

**1. Requisitos identificados a partir dos artefatos já elaborados:**  
- Cadastro de usuários (leitores).  
- Cadastro de livros.  
- Consulta de disponibilidade de livros.  
- Registro de empréstimos e devoluções.  
- Emissão de relatórios (livros mais emprestados, usuários ativos, atrasos).  
- Notificação de atrasos aos usuários.  

**2. Sugestão de coleta colaborativa:**  
- Como eu sou o único integrante do grupo, pensei nos requisitos que considerei necessários e perguntei ao ChatGPT sobre o que não era essencial e o que era mais importante, para fazer uma pequena filtragem. Depois, pesquisei melhor sobre o assunto e analisei alguns aplicativos e sites de bibliotecas para usar como comparação.  

---

## Especificação de Requisitos  

### 1. Requisitos Funcionais (via Casos de Uso)  
- **RF01 – Cadastrar Usuário:** O bibliotecário deve poder registrar novos usuários/leitores no sistema.  
- **RF02 – Cadastrar Livro:** O bibliotecário deve poder cadastrar novos livros no acervo.  
- **RF03 – Consultar Disponibilidade:** O leitor deve poder verificar se um livro está disponível.  
- **RF04 – Registrar Empréstimo:** O bibliotecário deve poder registrar o empréstimo de um livro a um usuário.  
- **RF05 – Registrar Devolução:** O bibliotecário deve poder registrar a devolução de um livro.  
- **RF06 – Gerar Relatórios:** O bibliotecário deve poder gerar relatórios sobre o acervo e uso.  
- **RF07 – Notificar Atraso:** O sistema deve notificar os usuários com devoluções em atraso.  

---

### 2. Requisitos Não Funcionais  

#### Segurança  
- O acesso do bibliotecário deve requerer autenticação com login e senha.  
- O sistema deve proteger dados pessoais dos usuários (nome, e-mail, telefone).  

#### Usabilidade  
- A interface deve ser simples e intuitiva para permitir uso por pessoas com baixa familiaridade digital.  
- O sistema deve permitir busca rápida de livros por título, autor ou código.  

#### Confiabilidade  
- O sistema deve registrar todas as operações em histórico (empréstimos e devoluções).  
- Em caso de falha de conexão, deve preservar os registros já realizados.  

#### Desempenho  
- As consultas de disponibilidade devem ser respondidas em menos de 3 segundos.  
- O cadastro de usuários e livros deve ser processado em tempo real.  

---

### 3. Regras de Negócio  
- **RN01:** Um usuário não pode pegar mais de **3 livros** simultaneamente.  
- **RN02:** O prazo máximo para devolução de um livro é de **15 dias corridos**.  
- **RN03:** Um livro emprestado não pode ser emprestado novamente até sua devolução.  
- **RN04:** Em caso de atraso, o sistema deve gerar automaticamente uma **notificação de aviso**.  
- **RN05:** Apenas o bibliotecário pode cadastrar ou remover livros/usuários do sistema.  