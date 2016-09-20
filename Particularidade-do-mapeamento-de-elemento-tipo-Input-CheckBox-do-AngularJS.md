Bom, não sei se alguém terá também este problema, mas eu apanhei muito para mapear um elemento tipo input/checkbox implementado na tecnologia AngularJS.

Parecia trivial, mas tentando mapear de diversas formas, com XPaths formatados de maneiras diferentes, ou, dentro do PageObject, fazendo referência à objetos mais genéricos como WebBase, ou a interface CheckBox, nada funcionava.

A solução é simples, mas eu não encontrava nada que me ajudasse a identificar porque não funcionava este mapeamento (nunca tinha tido problemas antes com inputs do tipo checkbox):

Descobri que na verdade, pelo menos neste meu caso, funcionou utilizando o XPath da tag label associada ao input de tipo checkbox, e,
Fazendo referência, no PageObject, à interface CheckBox mesmo.

exemplo:
>@ElementMap(name = "CheckBox da Linha", locatorType = ElementLocatorType.XPath, locator = "/xpath/do/label/associado/ao/input")

>private CheckBox checkboxDaLinha;

Navegador que está sendo utilizado neste meu projeto: Chromium (não o chrome)

Espero que possa ser útil pra alguém que porventura tenha este problema.