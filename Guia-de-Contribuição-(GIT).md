# Clonando o repositório principal

`git clone https://github.com/demoiselle/behave.git`

# Criando uma branch para efetuar sua mudança

Para facilitar a rastreabilidade, é recomendado que você crie uma branch identificada com o número da issue aberta. Por exemplo, a issue aberta é a #1984, então a branch deve ser nomeada como issue1984. Seguindo esse padrão, a criação da nova branch para atender a issue #1984 seria assim:

`git checkout -b issue1984`

# Enviando sua branch para o repositório principal

`git push origin issue1984`

# Enviando sua branch para um fork do repositório principal

Primeiro é preciso mapear o fork, assumindo que você fez o clone do repositório principal:

`git remote add fork https://github.com/[SEU USUAŔIO]/behave`

Então você pode enviar a branch para o fork assim:

`git push -u fork issue1984`

