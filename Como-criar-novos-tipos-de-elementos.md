##Elementos customizados para mapeamento de tela

Na maior parte das situações envolvendo mapeamentos de tela, os elementos existentes no Dbehave atendem as necessidades de muitas aplicações. No entanto, você pode se deparar com funcionalidades especificas no sistema que está desenvolvendo, formadas por componentes visuais mais específicos que necessitem de passos adicionais para que o selenium possa encontrá-los na página e executar ações. Isso geralmente ocorre com componentes criados por frameworks que fazem uso de **javascript** para exibir e definir ações dificilmente encontradas nos componentes HTML nativos. Nessas situações, é possível criar novos **tipos de elementos** que representam estes componentes. Utilizaremos como exemplo o elemento [WebAutoComplete](https://github.com/demoiselle/behave/blob/master/impl/runner/webdriver/src/main/java/br/gov/frameworkdemoiselle/behave/runner/webdriver/ui/WebAutoComplete.java). Veja os passos abaixo:


#### 1. Criar um projeto de exemplo

* Realize um **fork** deste repositório conforme o tutorial: https://help.github.com/articles/fork-a-repo/
* Faça um clone do repositório **behave** que agora está na sua conta do github para o seu ambiente local de desenvolvimento:
```git
git clone git@github.com:demoiselle/behave.git 

``` 
**_Obs:_** Caso esteja utilizando o [Eclipse](https://eclipse.org/), o clone pode ser feito para o seu workspace.

* Abra a sua IDE de preferência (sugerimos o **Eclipse**) e importe o repositório anteriormente clonado como um projeto maven, conforme a imagem abaixo:

![Import Behave to Maven project](https://github.com/mfdeveloper/behave/blob/master/sample/images/eclipse-behave-maven-import.png)

* Agora temos um projeto **behave** no Eclipse. Dentro dele, existe uma pasta chamada **_samples_** contendo exemplos de vários tipos de elementos. Agora, importe o projeto **behave/sample/mix** da mesma forma que está descrita no passo anterior.

#### 2. Criar o novo tipo de elemento

* Crie uma nova interface no pacote **br.gov.frameworkdemoiselle.behave.runner.ui** - herdando da interface _BaseUI_ - que irá conter métodos que correspondem a ações específicas do seu novo tipo de elemento:

```java
package br.gov.frameworkdemoiselle.behave.runner.ui;

public interface AutoComplete extends BaseUI {
	
	/**
	 * javadoc do seu método aqui
	 */
	public void selectByValue(String value);
	
	/**
	 * javadoc do seu método aqui
	 */
	public void searchAndSelectValue(String searchValue , String selectValue);
}
```

* Crie uma nova classe no pacote **br.gov.frameworkdemoiselle.behave.runner.webdriver.ui** com o nome do novo elemento, implementando a interface _AutoComplete_ criada no passo anterior. Para fins de exemplo, daremos o nome de _WebAutoComplete_.

```java
public class WebAutoComplete extends WebBase implements AutoComplete {
     
    /**
     * {@inheritDoc}
     */
     @Override
     public void selectByValue(String value) {
        //Implemente esta ação aqui
     }

     /**
     * {@inheritDoc}
     */
     @Override
     public void searchAndSelectValue(String searchValue , String selectValue){
        //Implemente esta ação aqui
     }
}
```

* Crie um arquivo de texto com o nome **br.gov.frameworkdemoiselle.behave.runner.webdriver.ui.AutoComplete** no diretório _impl/runner/webdriver/src/main/resources/META-INF/services_. Dentro dele, adicione uma única linha contendo o pacote e o nome da classe que implementa a interface _AutoComplete_ dessa forma:
```
br.gov.frameworkdemoiselle.behave.runner.webdriver.ui.WebAutoComplete
```
A criação deste arquivo utiliza o conceito de SPI no framework. Para cada interface existe um arquivo que indica que implementação sera escolhida para cada interface. A imagem abaixo ilustra o arquivo criado:

![SPI files](https://github.com/mfdeveloper/behave/blob/master/sample/images/eclipse-spi-autocomplete.png)
 