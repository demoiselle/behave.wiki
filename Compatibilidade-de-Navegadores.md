Os testes foram feitos com base nos seguintes parâmetros:
* projeto **Treino** (https://github.com/demoiselle/behave/tree/master/sample/treino) 
* rodando apenas a história **acessar-sistema.story**
* versão **1.3.2-SNAPSHOT** do Demoiselle Behave

### Windows XP (32-bits)

|                               | Firefox 12  | Firefox 27.0.1  | Chrome 33       | Internet Explorer 8 |
| -------------                 |-------------|-------------    | -----           |             --------|
| Driver Default                |Testado (OK) |Testado (OK)     |-                | -                   |
| Chrome Driver 2.29            |-            |-                |Testado (OK)     | -                   |
| Internet Explorer Driver 2.33 |-            |-                |-                | Testado (OK)        |

### Ubuntu Linux 10.04 (32-bits)

|                    | Firefox 10.0.5|Chrome 27        |Chromium 25      | 
| -------------      |-------------  |-----            |-----            | 
| Driver Default     | Testado (OK)  | -               | -               | 
| Chrome Driver 2.26 |         -     |Testado (OK)     |Testado (OK)     |

***
**Comentários Importantes**

1. Para rodar o chrome no Ubuntu 10.04 é preciso utiliza o chromedriver 2.26, pois se utilizar um driver mais novo irá dar problema pois precisa ter o Chrome acima da versão 30 para rodar e o Google não da mais suporte a versão 10.04 (versão atual do Serpro) do Ubuntu para atualizações. Link para download: http://chromedriver.storage.googleapis.com/index.html

### Ubuntu Linux 12.04 (32-bits)

|                    | Firefox 27.0.1 | Chrome 27   | 
| -------------      |-------------   | -----       | 
| Driver Default     |Testado (OK)    | -           | 
| Chrome Driver 2.29 |-               |Testado (OK) |

### Windows 7 (64-bits)

|                                         | Firefox 10.0.5 | Chrome 33   | Internet Explorer 8 | Internet Explorer 9 | Internet Explorer 10 | Internet Explorer 11 |   
| -------------                           |-------------   | -----       |             --------|             --------|             --------|             --------| 
| Driver Default                          |Testado (OK)    | -           | -                   | -                   | -                   | -                   |
| Chrome Driver 2.29 (32-bits)            |-               |Testado (OK) | -                   | -                   | -                   | -                   |
| Internet Explorer Driver 2.40 (32-bits) |-               |-            | Testado (Erro Loop) | Testado (Erro Loop) | Testado (Erro Loop) | Testado (Erro Loop) |
| Internet Explorer Driver 2.40 (64-bits) |-               |-            | Testado (Erro Loop) | Testado (Erro Loop) | Testado (Erro Loop) | Testado (Erro Loop) |

***
**Comentários Importantes**

O erro acima refere-se nas várias tentativas de preenchimento do campo "usuário" na aplicação treino (preenche o texto, verifica e apaga).

Foram testados também várias versões do Internet Explorer Driver (2.33 - 2.40).

Criando uma projeto exemplo usando o "archetype" selenium, a aplicação funciona normalmente nas diversas versões do Internet Explorer Driver.

Mas na versão Internet Explorer Driver 64-bits, o tempo levado para preenchimento de campos está muito alto (cerca de 1 segundo para cada letra na entrada de informação no campo)