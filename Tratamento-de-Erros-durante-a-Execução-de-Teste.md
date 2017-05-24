Esta página tem como objetivo explicitar os pontos relacionados ao tratamento dos erros na execução dos testes com DBehave.

A issue que deu origem a esta página é a https://github.com/demoiselle/behave/issues/467.

## Premissas Iniciais
* o teste deverá falhas ao final quando executado através da integração continua (maven)
* a falha de um teste não deverá parar a execução do próximo método da classe JUnit
* cada método do JUnit deverá ser independente dos outros, tanto é que por padrão os métodos de uma classe JUnit não tem garantia de ordem de execução
