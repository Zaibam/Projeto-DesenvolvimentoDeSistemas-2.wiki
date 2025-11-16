# Diagrama de Componentes
<img width="631" height="414" alt="image" src="https://github.com/user-attachments/assets/bac9e4f4-1090-4f47-928c-35c3223efb5b" />
 

# Resumo dos Motivos das Conexões entre os Componentes

## Portal do Usuário → Módulos
- **Autenticação:** necessário para realizar login e acesso ao sistema.
- **Catálogo de Livros:** permite pesquisar obras e consultar disponibilidade.
- **Empréstimos:** possibilita visualizar, solicitar e renovar empréstimos.

## Portal do Administrador → Módulos
- **Gestão de Usuários:** usado para cadastrar e administrar leitores.
- **Catálogo de Livros:** permite gerenciar o acervo da biblioteca.
- **Relatórios:** fornece acesso a dados e estatísticas do sistema.

## Módulos → Banco de Dados
Todos os módulos acessam o Banco de Dados para:
- consultar registros,
- salvar alterações,
- armazenar informações como livros, usuários e empréstimos.

## Módulos → Serviço de Notificações
- **Empréstimos:** envia avisos de prazos, atrasos e confirmações.
- **Gestão de Usuários:** envia mensagens de cadastro ou recuperação de senha.
