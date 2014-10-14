Servidor selenium: http://selenium-release.storage.googleapis.com/2.43/selenium-server-standalone-2.43.1.jar

Requisitos para execução do Servidor:

* interface gráfica 
* navegador (Firefox, Chrome e Internet Explorer) instalados na máquina
* JDK

# Linux
### Arquivos Necessários (Downloads)

Driver Chrome: http://chromedriver.storage.googleapis.com/2.9/chromedriver_linux32.zip

# Windows
### Arquivos Necessários (Downloads)

Driver Chrome: http://chromedriver.storage.googleapis.com/2.9/chromedriver_win32.zip

Driver Internet Explorer: http://selenium-release.storage.googleapis.com/2.43/IEDriverServer_Win32_2.43.0.zip

# Execução do Servidor Standalone

Comando de prompt do Windows/Linux utilizado para iniciar o Selenium Server Standalone:

```
java -Dwebdriver.chrome.driver=C:\CAMINHO\chromedriver.exe -Dwebdriver.ie.driver=C:\CAMINHO\IEDriverServer.exe -jar C:\Drivers\selenium-server-standalone-2.43.1.jar
```

No Linux não é necessário passar o parâmetro _webdriver.ie.driver_.

# Configuração dbehave

Alteração do arquivo behave.properties.

```
behave.runner.screen.type=RemoteWeb
behave.runner.screen.remote.name=chrome
behave.runner.screen.remote.url=http://localhost:4444/wd/hub
```