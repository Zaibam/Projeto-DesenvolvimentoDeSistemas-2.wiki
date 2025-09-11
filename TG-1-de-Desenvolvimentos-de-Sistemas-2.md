# Projeto-DesenvolvimentoDeSistemas-2 TG1
## Cenário de negócio / Concepção:
### 1. Problema ou oportunidade percebida:

A biblioteca faz todo o controle de empréstimos manualmente, em fichas de papel.

Isso gera atrasos, perda de informações e dificuldade para acompanhar disponibilidade dos livros.

Oportunidade: informatizar o processo para aumentar a eficiência e confiabilidade.

### 2. Razão ou justificativa para esta demanda:

Reduzir erros de controle (como livros que “somem” do acervo).

Agilizar o processo de empréstimo e devolução.

Permitir relatórios que ajudem na gestão do acervo.

Melhorar a experiência do usuário (consultar disponibilidade de livros facilmente).

### 3. Descrição sucinta do produto de software:

Um sistema web simples que permite:

Cadastro de usuários (leitores).

Cadastro de livros.

Registro de empréstimos e devoluções.

Emissão de relatórios (livros mais emprestados, usuários com livros em atraso).

(Opcional) Notificação de atraso por e-mail/SMS.

### 4. Clientes, usuários e demais envolvidos/impactados:

Clientes: a gestão da biblioteca comunitária.

Usuários finais:

Bibliotecário (administra cadastros, empréstimos e relatórios).

Leitores/usuários (consultam livros e realizam empréstimos/devoluções).

Envolvidos indiretos:

Comunidade do bairro (beneficiada por uma biblioteca mais organizada).

Fornecedor de tecnologia (quem dará suporte/manutenção ao sistema).

### 5. Principais critérios de qualidade do produto:

Usabilidade: fácil de usar, interface intuitiva.

Confiabilidade: não perder registros de empréstimos.

Disponibilidade: sistema deve estar acessível sempre que a biblioteca funcionar.

Desempenho: consultas rápidas sobre disponibilidade de livros.

Segurança: evitar acesso não autorizado a cadastros e dados pessoais.

## Modelo de caso de uso:
### 1. Identificação de casos de uso de negócio por ator:

Bibliotecário:

Cadastrar usuário.

Cadastrar livro.

Registrar empréstimo.

Registrar devolução.

Gerar relatórios.

Leitor:

Consultar disponibilidade de livro.

Realizar empréstimo/devolução.

Sistema de Notificação (opcional):

Enviar aviso de atraso.

### 2. Casos de uso descritos de forma resumida:

* **Cadastrar Usuário:** O bibliotecário fornece os dados do leitor. O sistema registra o novo usuário no banco de dados e confirma a operação.

* **Cadastrar Livro:** O bibliotecário informa os dados do livro. O sistema grava o livro no acervo e confirma a operação.

* **Consultar Disponibilidade:** O leitor informa o título ou código do livro. O sistema pesquisa no acervo e apresenta o status (disponível ou emprestado).

* **Registrar Empréstimo:** O bibliotecário seleciona o usuário e o livro desejado. O sistema valida se o usuário e o livro estão cadastrados, registra o empréstimo e define a data de devolução.

* **Registrar Devolução:** O bibliotecário identifica o usuário e o livro devolvido. O sistema registra a devolução, altera o status do livro para disponível e atualiza o histórico.

* **Gerar Relatórios:** O bibliotecário seleciona o tipo de relatório desejado. O sistema processa os dados e apresenta os resultados.

* **Notificar Atraso:** O sistema identifica empréstimos vencidos. O sistema envia uma notificação ao leitor informando sobre o atraso.

### 3. Caso de uso crítico (detalhado): 

**Caso de Uso:** Registrar Empréstimo

**Código:** UC-04

**Ator Primário:** Bibliotecário

**Atores Secundários:** Leitor

**Objetivo:** Registrar o empréstimo de um livro do acervo para um usuário.

**Pré-condições:**

* Usuário deve estar previamente cadastrado.

* Livro deve estar cadastrado e disponível.

**Fluxo Principal (de sucesso):**

1. O bibliotecário solicita ao sistema a função "Registrar Empréstimo".

1. O sistema solicita a identificação do usuário.

1. O bibliotecário informa a identificação do usuário.

1. O sistema confirma a existência do usuário.

1. O sistema solicita a identificação do livro.

1. O bibliotecário informa a identificação do livro.

1. O sistema confirma a disponibilidade do livro.

1. O sistema registra o empréstimo e define a data de devolução.

1. O sistema emite um comprovante do empréstimo.

**Fluxos de Exceção:**

* **E1: Usuário não encontrado**

1. No passo 4, se o usuário não existir, o sistema informa que não está cadastrado.

1. O caso de uso é encerrado.

* **E2: Livro indisponível**

1. No passo 7, se o livro já estiver emprestado, o sistema informa indisponibilidade.

1. O caso de uso é encerrado.

**Pós-condições:**

* O livro passa a ter status "emprestado".

* O empréstimo é vinculado ao usuário até a devolução.

**Inclusões:**

* “Cadastrar Usuário” (se o usuário não estiver cadastrado).

* “Cadastrar Livro” (se o livro não estiver cadastrado).

**Extensões:**

* “Notificar Atraso” (executado posteriormente caso a devolução não ocorra no prazo).

## Diagrama de Caso de Uso
<img width="1151" height="771" alt="image" src="https://github.com/user-attachments/assets/dc750550-46e0-43dc-bb9e-8cca8dbb6637" />
