Criei uma frase que no meu caso utilizo para exibir um menu caso seu conteúdo não esteja sendo exibido.

Precisei disto por uma particularidade do projeto, onde o requisito era que um menu com botões das funcionalidades fosse exibido ao término do carregamento da página, mas caso o usuário clicasse em uma das funcionalidades, o menu fique escondido.

Como utilizo cenário de reúso que pode servir para os dois casos, e precisa clicar nos botões exibidos dentro deste menu, precisei criar esta frase para verificar se o menu está sendo exibido, e se não estiver, esta exibição é acionada pela frase.

No caso de já estiver sendo exibido, a frase nada faz, e o menu permanece em exibição.

Para tanto, utilizei na história a seguinte frase, no arquivo .story:

	"Quando clico em "Botão Visualizar Funcionalidades Disponíveis", caso o elemento "Botão de Funcionalidade Disponível" referente a "{Descrição da Funcionalidade}" não seja exibido"

onde:

"Botão Visualizar Funcionalidades Disponíveis" - é o 1o. elemento mapeado (o botão que aciona o menu)

"Botão de Funcionalidade Disponível" - é o 2o. elemento mapeado (o que representa quaisquer outros botões exibidos neste menu)

No PageObject:

	@ElementMap(name = "Botão Visualizar Funcionalidades Disponíveis", locatorType = ElementLocatorType.Id, locator = "button-template-url")
	private Button btVisualizarFuncionalidadesDisponiveis;

	// param 1 - Texto do hint do botão, ex: "Analisar Pedido"
	@ElementMap(name = "Botão de Funcionalidade Disponível", locatorType = ElementLocatorType.XPath, locator = "//button[contains(@uib-popover, '%param1%')]")
	private Button btFuncionalidadeDisponivel;

e, no meu MySteps.java:

	@When(value = "clico em \"$mappedElementNameA\", caso o elemento \"$mappedElementNameB\" referente a \"$locatorParameters\" não seja exibido", priority = 1)
	public void clickOnElementAIfElementBNotDisplayed(
			String mappedElementNameA, String mappedElementNameB,
			List<String> locatorParameters) {

		String locatorDoElementoB = null;
		try {
			Element elementoMapeadoB = getElement(mappedElementNameB,
					locatorParameters);

			locatorDoElementoB = getLocatorWithParameters(elementoMapeadoB
					.getElementMap().locator()[0], locatorParameters);

		} catch (BehaveException behaveException) {
			throw new BehaveException("Erro ao localizar o elemento "
					+ mappedElementNameB + " no PageObject.");
		}

		try {
			// Tenta encontrar o elemento B na página (se não for encontrado,
			// está oculto e precisa ser exibido acionando o elemento A)
			((WebDriver) runner.getDriver()).findElement(By
					.xpath(locatorDoElementoB));

		} catch (NoSuchElementException exception) {
			WebElement webElementA = getWebElement(mappedElementNameA,
					Arrays.asList(""), "");
			webElementA.click();
		}

	}


OBS: Utilizei alguns métodos como getElement e getWebElement que não são do framework, mas podem ser encontrados nesta wiki:
[Métodos auxiliares para conversão entre as classes Element WebElement](https://github.com/demoiselle/behave/wiki/M%C3%A9todos-auxiliares-para-convers%C3%A3o-entre-as-classes-Element-----WebElement)