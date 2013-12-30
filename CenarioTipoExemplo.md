### Métodos anotados com @BeforeScenario e @AfterScenario sendo chamados a cada linha dos exemplos

Para que, a cada linha do "Exemplos:" o framework execute o BeforeScenario (ou Scenario), se faz necessário configurar a anotação com "uponType = ScenarioType.EXAMPLE", algo como:

@BeforeScenario(uponType = ScenarioType.EXAMPLE)
public void antesCenarioTipoExemplo {}

Fonte: http://jira.codehaus.org/browse/JBEHAVE-548