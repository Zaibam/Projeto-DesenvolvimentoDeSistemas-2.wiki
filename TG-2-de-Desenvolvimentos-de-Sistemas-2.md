## Modelo de Domínio
<img width="441" height="811" alt="image" src="https://github.com/user-attachments/assets/0edd01c5-7f8c-4006-a6f0-ec5f91193dfc" />

### Descrição de Modelagem 
Eu optei por não utilizar nenhum dos padrões de análise disponíveis no _Moodle_ (aula 4), pois considerei que nenhum deles se adequava ao meu projeto. Dessa forma, o modelo foi desenvolvido principalmente com base no caso de uso e em uma breve lista de categorias de classes conceituais, que me remeteu à classe Empréstimo e também permitiu desconsiderar outras classes que não seriam relevantes para o modelo de domínio.

Por fim, para apoiar a definição das relações entre as classes do diagrama e a elaboração da lista de categorias, utilizei como referência os elementos da TG1:

* **Caso de uso crítico (detalhado)**

* **Identificação de casos de uso de negócio por ator.**

## Prototipação 
### Tela de login:
<img width="1916" height="853" alt="image" src="https://github.com/user-attachments/assets/79b51028-2bf1-48d0-bd7c-591cb245021d" />
Nesta tela, o usuário — seja ele Bibliotecário ou Leitor — terá o primeiro contato com o sistema. A interface é simples e de fácil compreensão, contendo apenas dois campos de login: um destinado ao Leitor e outro ao Bibliotecário.

### Telas de Usuário:
<img width="1894" height="855" alt="image" src="https://github.com/user-attachments/assets/0eb230ed-8b40-4482-8056-2e0fcdde78f6" />

Esta é a tela do usuário, onde são exibidas principalmente as seguintes informações: **empréstimos ativos, empréstimos próximos do vencimento, multas por atraso na devolução e notificações do sistema.** Esses quatro elementos permanecem sempre visíveis, independentemente da funcionalidade selecionada pelo usuário, como _“Pesquisar Livros”_, _“Meus Empréstimos”_ ou _“Histórico”_, que possuem uma navegação intuitiva.

### Pesquisar Livros:
 
<img width="1898" height="856" alt="image" src="https://github.com/user-attachments/assets/4ea43d03-71cd-4a16-a584-a11bc39bcc37" />

### Empréstimos:

<img width="1559" height="630" alt="image" src="https://github.com/user-attachments/assets/b40fd5d1-cdc8-4e74-b9d1-cfd51809538b" />

### Histórico:

<img width="1536" height="606" alt="image" src="https://github.com/user-attachments/assets/736fd310-6805-4b84-a7ef-611f8819a2f4" />

### Telas de Bibliotecário:
### Visão Geral:

<img width="1916" height="856" alt="image" src="https://github.com/user-attachments/assets/995cf442-06c4-4d25-9c02-afa8d37c2867" />

Nesta tela, o bibliotecário tem uma visão geral das informações mais relevantes, como o **número total de livros**, os **empréstimos ativos** e os **empréstimos em atraso.** Além disso, estão disponíveis campos específicos para **autorizar empréstimos pendentes** e para **enviar lembretes adicionais** aos usuários com devoluções em atraso.

### Empréstimos:

<img width="1917" height="856" alt="image" src="https://github.com/user-attachments/assets/69e467b2-e24d-4ca8-baf4-3a549b6476df" />

Nesta página, o bibliotecário pode pesquisar um **livro** ou um **usuário** para verificar se há empréstimos ativos, de modo a facilitar o gerenciamento dessas informações.  

### Gerenciar Livros:

<img width="1917" height="853" alt="image" src="https://github.com/user-attachments/assets/f77e6b6c-cbe5-4c35-8d59-e6c2b6c11298" />

Nesta página, o bibliotecário realiza a **gerência dos livros**, podendo **cadastrar novos títulos**, **excluir livros que não estejam mais disponíveis** e **verificar o status** dos livros registrados no sistema.

### Usuários:

<img width="1917" height="774" alt="image" src="https://github.com/user-attachments/assets/47805b93-4377-4d30-88b4-7f8cd9f58e1c" />

Esta página é bastante simples: nela, o bibliotecário tem acesso às principais informações de cada usuário, podendo visualizar **empréstimos ativos**, **empréstimos em atraso**, **multas pendentes** e o **histórico de empréstimos**.

### Relatórios:

<img width="1916" height="854" alt="image" src="https://github.com/user-attachments/assets/dd27bcfe-ec91-4c82-ac09-dfb48cec9fc1" />

Esta pagina é tão simples quanto a anterior, aqui ele decide qual tipo de relatório ele ira gerar.

## Link interativo do protótipo:
https://www.figma.com/community/file/1548303741012797709/exenplo-de-wireframe-para-biblioteca 
