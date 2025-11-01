## Diagrama de Sequencia 
<img width="1593" height="572" alt="image" src="https://github.com/user-attachments/assets/46650151-5e67-4ad3-b94f-b660976b58b8" />

## Aplicação dos Padrões GRASP

| **Padrão GRASP** | **Aplicação** | **Motivo da Utilização** |
|------------------|---------------|----------------------------|
| **Controlador** | A classe `ControladorEmprestimo` atua como controlador do caso de uso, recebendo as solicitações da interface `BibliotecarioUI` e coordenando as ações entre as demais classes. | Separa a lógica de orquestração da interface e das entidades, evitando que a lógica de negócio vaze para outras camadas. |
| **Criador** | O `ControladorEmprestimo` é responsável por criar instâncias de `Emprestimo` após obter os objetos `Usuario` e `Livro` dos repositórios. | O controlador tem os dados necessários (usuário, livro, data), sendo o ponto natural de criação. Reduz acoplamento e mantém responsabilidade coerente. |
| **Especialista na Informação** | `Livro` atualiza seu próprio status; `Emprestimo` mantém as informações do empréstimo; repositórios (`RepositorioUsuarios` e `RepositorioLivros`) gerenciam dados armazenados. | Cada classe age sobre as informações que possui, promovendo coesão e evitando dependências desnecessárias. |
| **Acoplamento Baixo** | A interface `BibliotecarioUI` comunica-se apenas com o `ControladorEmprestimo`, sem conhecer detalhes internos dos repositórios ou entidades. | Reduz dependências entre camadas, facilita manutenção, testes e futuras evoluções do sistema. |
| **Coesão Alta** | Cada classe tem uma única responsabilidade clara: `ControladorEmprestimo` coordena, `Repositorios` persistem dados e `Livro`/`Emprestimo` cuidam de suas próprias regras. | Mantém o sistema organizado, de fácil leitura, testável e com responsabilidades bem definidas. |

---