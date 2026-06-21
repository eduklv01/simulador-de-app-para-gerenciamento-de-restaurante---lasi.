# simulador-de-app-para-gerenciamento-de-restaurante---lasi.

 Simulador de Gerenciamento de Restaurante

Sobre o Projeto

Este projeto foi desenvolvido como parte da 2ª Atividade da Capacitação de Python da liga acadêmica de sistemas inteligentes, com o objetivo de aplicar os conceitos de Programação Orientada a Objetos (POO) na criação de um sistema simples para gerenciamento de um restaurante.

O sistema permite o cadastro e a visualização de funcionários e pratos do cardápio através de um menu interativo executado no terminal.
No projeto fiz uma seleção de variáveis que podem ser encontradas no restaurante como foi pedido, entre elas a função e o nome do funcionário, os pratos e seu preço em reais.


⸻

Objetivo

Simular um aplicativo básico de gerenciamento de restaurante utilizando classes, atributos, métodos e tratamento de erros, consolidando os conhecimentos adquiridos nos módulos de:

* Listas
* Tratamento de erros
* Programação Orientada a Objetos (POO)

⸻

Funcionalidades

Gerenciamento de Funcionários

* Cadastrar funcionários
* Informar nome e cargo
* Listar todos os funcionários cadastrados

-- Gerenciamento de Cardápio

* Cadastrar pratos
* Informar nome e preço
* Listar todos os pratos cadastrados

Tratamento de Erros

* Verificação de entradas inválidas
* Tratamento para valores incorretos no preço dos pratos

⸻

 Estrutura do Projeto

O sistema foi dividido em três classes principais:

Classe Funcionario

Responsável por armazenar os dados dos funcionários do restaurante.

Atributos:

* nome
* cargo

⸻

Classe Prato

Responsável por armazenar as informações dos pratos do cardápio.

Atributos:

* nome
* preco

⸻

Classe Restaurante

Classe principal do sistema.

Responsável por:

* Armazenar funcionários
* Armazenar pratos
* Adicionar novos registros
* Exibir informações cadastradas

Métodos:

* adicionar_funcionario()
* adicionar_prato()
* listar_funcionarios()
* listar_cardapio()

⸻

Lógica Utilizada

O sistema utiliza o conceito de Programação Orientada a Objetos para representar elementos reais de um restaurante.

Cada funcionário é criado como um objeto da classe Funcionario.

Cada prato é criado como um objeto da classe Prato.

O restaurante atua como um gerenciador central, armazenando todos os funcionários e pratos em listas.

O usuário interage com o sistema através de um menu no terminal, escolhendo as opções desejadas.
