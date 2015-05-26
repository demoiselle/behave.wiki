## Pré Requisitos

1. Java
2. Image Magick
3. Projeto **dbehave**
4. Maven

#### Java

É necessário ter o Java (JDK) instalado para que o processo funcione, normalmente as máquinas que já rodam o **dbehave** já possuem a versão necessária.

Para verificar se a JDK está instalada corretamente rode o seguinte comando:

```
java -version
```

A saída do console deverá ser parecida com esta:

```
java version "1.6.0_35"
OpenJDK Runtime Environment (IcedTea6 1.13.7) (6b35-1.13.7-1ubuntu0.12.04.2)
OpenJDK Server VM (build 23.25-b01, mixed mode)
```

#### Image Magick

Para que o processo de comparação dos layouts funcione corretamente é necessário que a biclioteca Image Magick (http://www.imagemagick.org) seja instalada.


A instalação desta biblioteca em muitas distribuições Linux, como a Ubuntu 12.04, pode ser feita através do seguinte comando:

```
sudo apt-get install imagemagick
```

Após a instalação acesse o Promp/Terminar do computador que irá rodar os testes e rode o seguinte comando 

```
compare --version
```

E o resultado deverá ser algo como o seguinte texto:

```
Version: ImageMagick 6.9.0-0 Q16 i686 2014-11-24 http://www.imagemagick.org
Copyright: Copyright (C) 1999-2014 ImageMagick Studio LLC
Features: DPC OpenMP
Delegates (built-in): png x zlib
```

#### Projeto **dbehave**

Pre


#### Maven

Pre


## Configuração do Projeto dbehave

Esta sessão descreve como o projeto **dbehave** deve ser configurado para 

#### Configurações Básicas


#### Repositório Local de Imagens

#### Repositório FTP de Imagens

## Rodando o Teste de Regressão