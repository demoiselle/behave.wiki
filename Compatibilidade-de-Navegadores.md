Os testes foram feitos com base nos seguintes parâmetros:
* projeto **Treino** (https://github.com/demoiselle/behave/tree/master/sample/treino) 
* rodando apenas a história **acessar-sistema.story**
* versão **1.3.2-SNAPSHOT** do Demoiselle Behave

### Windows XP (32-bits)

|                               | Firefox 12  | Firefox 27.0.1  | Chrome 33       | Internet Explorer 8 |
| -------------                 |-------------|-------------    | -----           |             --------|
| Driver Default                |Testado (OK) |Testado (OK)     |-                | -                   |
| Chrome Driver 1.29            |-            |-                |Testado (Erro 1) | -                   |
| Internet Explorer Driver 2.33 |-            |-                |-                | Testado (OK)        |

***
**Erros**

1. Caused by: org.openqa.selenium.WebDriverException: unknown error: unknown WebDriver key(57345) at string index (13) / (Session info: chrome=33.0.1750.146) / (Driver info: chromedriver=2.9.248315,platform=Windows NT 5.1 SP3 x86) (WARNING: The server did not provide any stacktrace information). Issue criada no site do Chrome Driver: http://code.google.com/p/chromedriver/issues/detail?id=35

### Ubuntu Linux 10.04 (32-bits)

|                    | Firefox 10.0.5|Firefox 17    | Chrome 27       | 
| -------------      |-------------  |------------- | -----           | 
| Driver Default     | Testado (OK)  |Não Testado   | -               | 
| Chrome Driver 1.26 |         -     |-             |_Testado (Erro 1)_ |

***
**Erros**

1. ~~O erro que ocorre com o Chrome no driver com 1.26 esta possivelmente relacionado a não conseguirmos setar o timeout do loading das páginas, e consequentemente ele envia o comando SendKeys antes de carregar a página. Links relacionado: http://code.google.com/p/chromedriver/issues/detail?id=9 / http://code.google.com/p/chromedriver/issues/detail?id=435~~ - Corrigido https://github.com/demoiselle/behave/commit/5f7d8e1addea5478d5dea2b6549321810fa2fb0c

***
**Comentários Importantes**

1. Para rodar o chrome no Ubuntu 10.04 é preciso utiliza o chromedriver 1.26, pois se utilizar um driver mais novo irá dar problema pois precisa ter o Chrome acima da versão 30 para rodar e o Google não da mais suporte a versão 10.04 do Ubuntu. Link para download: http://chromedriver.storage.googleapis.com/index.html

2. O Erro 1 parece estar relacionado a enviar os Keys.XXX, pois se retirar isso do sendKeysWithTries ele funciona!

### Ubuntu Linux 12.04 (32-bits)

|                    | Firefox 10.0.5|Firefox 17    | Chrome 27  | 
| -------------      |-------------  |------------- | -----      | 
| Driver Default     | Não Testado)  |Não Testado   | -          | 
| Chrome Driver 1.26 |         -     |-             |Não Testado |