# Diagrama de Pacotes

<img width="589" height="931" alt="image" src="https://github.com/user-attachments/assets/afb22da9-96ad-4248-ac32-e1499cdfd50b" />

# Descrição da Arquitetura do Sistema – Biblioteca Comunitária (Arquitetura em Camadas)

## 1. Camada de Apresentação (UI)
Responsável pela interação com o usuário. Inclui:
- Portal do Usuário
- Portal do Administrador

Função: receber ações dos usuários, exibir informações e encaminhar solicitações para a camada de aplicação.

---

## 2. Camada de Aplicação
Contém os controladores que coordenam o fluxo do sistema. Inclui:
- Controlador de Autenticação
- Controlador de Catálogo
- Controlador de Empréstimos
- Controlador de Usuários
- Controlador de Relatórios

Função: orquestrar as operações, aplicando regras e direcionando as solicitações para o domínio ou infraestrutura.

---

## 3. Camada de Domínio
Camada que representa a lógica central da biblioteca. Inclui:
- Usuário
- Livro
- Empréstimo
- Regras de Negócio

Função: conter os conceitos essenciais e as regras fundamentais do negócio.

---

## 4. Camada de Infraestrutura
Agrupa os elementos técnicos que dão suporte ao sistema. Inclui:
- Repositórios (Usuários, Livros, Empréstimos)
- Banco de Dados
- Serviço de Notificações

Função: lidar com armazenamento de dados, envio de mensagens e comunicação com serviços externos.

---

## Resumo
A arquitetura em camadas organiza o sistema separando responsabilidades.  
A camada de apresentação interage com o usuário, a camada de aplicação coordena a lógica, a camada de domínio define regras e modelos, e a camada de infraestrutura executa persistência e serviços externos.
