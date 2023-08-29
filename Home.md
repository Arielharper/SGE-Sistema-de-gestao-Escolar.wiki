# Projeto Sistema de Gerenciamento Escolar (SGE)

## Introdução

O Projeto Sistema de Gerenciamento Escolar (SGE) é uma aplicação desenvolvida em Java que permite gerenciar informações relacionadas a alunos, professores e disciplinas de uma instituição de ensino. A aplicação utiliza um banco de dados MySQL para armazenar e recuperar os dados.

## Funcionalidades

O SGE oferece as seguintes funcionalidades:

- Adicionar e consultar informações de alunos, professores e disciplinas.
- Realizar consultas por código e por nome.
- Visualizar listas de alunos, professores e disciplinas cadastrados.

## Arquitetura

A aplicação SGE segue uma arquitetura simples, dividida em três componentes principais:

1. **Dataprocess**: Classe responsável por gerenciar a conexão com o banco de dados, criar tabelas e realizar operações de inserção e consulta.
2. **App**: Classe de interface de usuário que permite interagir com o usuário através de uma interface gráfica Swing.
3. **PesquisaDialog**: Classe que exibe uma janela de diálogo para realizar pesquisas por código ou nome.

## Configuração

1. Certifique-se de ter o MySQL instalado.
3. Altere as configurações de conexão com o banco de dados na classe `Dataprocess`.

## Uso

1. Execute a classe `App` para iniciar a aplicação.
2. Use os botões para adicionar novos alunos, professores e disciplinas.
3. Realize consultas por código ou nome para recuperar informações.

## Contribuição

Se você deseja contribuir com o projeto:

1. Realize um fork deste repositório.
2. Faça as alterações desejadas.
3. Crie um pull request para que suas alterações sejam revisadas.

