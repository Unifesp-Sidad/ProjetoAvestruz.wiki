Bem vindo ao Projeto nu3!

Por meio deste texto, será explicado quais os primeiros passos que você deve dar para iniciar o Projeto nu3 conosco. É necessário instalar alguns programas, por exemplo.

###GitHub

Crie uma conta no [GitHub](https://github.com/). É por aqui que os integrantes trocam e atualizam as informações sobre os códigos do projeto. Ele será útil quando você estiver programando.

Instale também o [Git](http://git-scm.com/). Se você estiver operando o Linux, abra o terminal e digite **sudo apt-get install git** e dê enter.

###Laboratório Sidad

Nosso laboratório na Unifesp localiza-se no térreo, ao lado da biblioteca (Lab 02). Há computadores disponíveis no local para que você possa desenvolver o projeto. Se preferir, você pode utilizar seu próprio computador portátil.

Seria interessante que você aprimorasse seus conhecimentos sobre Linux, pois todas as máquinas (computadores) do Lab estão configuradas para Linux. Os procedimentos para instalar um programa no Linux é diferente de quando instalamos o mesmo programa no Windows, por exemplo. Porém, tome muito cuidado ao manipular as variáveis do sistema!


###Java

Abra o Terminal (Linux) ou o Prompt de Comando (Windows) e verifique se o Java está instalado.
* Digite **java -version** e dê enter

Caso não esteja instalado, acesse o site do [Java](https://www.java.com) e instale-o. Se você estiver usando o Linux, leia as [instruções](https://www.java.com/pt_BR/download/help/linux_x64_install.xml) primeiramente. (Obs: verifique se as instruções se aplicam a sua plataforma. Se não, no mesmo site em que entrou, há links que o redirecionarão para outros tutoriais.)

###Phonegap / Apache Cordova

[Phonegap](http://phonegap.com) e Cordova são duas plataformas distintas que têm a mesma função de auxiliar no desenvolvimento de Aplicativos Web para Mobiles. Ou seja, na hora da instalação, você pode optar por um ou outro. Neste tutorial, optou-se pelo [Cordova](https://cordova.apache.org).

Pasos para a instalação do Cordova:

1. Instalar **NodeJS** (biblioteca):  entre [neste tutorial](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager) e procure qual a versão do seu Sistema Operacional (Windows, tipo do Linux...) e siga os passos de instalação. Caso ele peça para que você rode algo em "*root*", basta escrever a palavra **sudo** no terminal, antes do comando.
2. Para ver se a instalação foi efetivada, invoque o comando **node** e **npm**.
3. Instalar **Ant** (compilador): digite **sudo apt-get -u install ant**.
4. Por fim, instalar o **Cordova**: digite **sudo npm install -g cordova** no terminal.

bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb

ECLIPSE - DEIXAR MAIS PARA O FINAL DO TUTORIAL (ele serve para encontrar os erros do programa mais facilmente. logcat)
* Instalar o Eclipse (de preferencia pelo ADT Bundle do Android: http://developer.android.com/sdk/index.html, existe agora a IDE própria do Android, eu ainda estou avaliando-a para ver se é melhor do que o eclipse)
* (WINDOWS) Setar as variáveis do sistema para o Android:
**set ANDROID_HOME=C:\Users\"seu usuário"\AppData\Local\Android\sdk** (pode mudar dependendo da sua instalação do sdk...)
**set PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools**

bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb

# Primeiro projeto teste:
* Siga os passos do Getting Started do Android:
http://developer.android.com/training/basics/firstapp/creating-project.html
* Siga os passos do Getting Started do Phonegap/Cordova:
http://docs.phonegap.com/en/1.9.0/guide_getting-started_android_index.md.html  

# Passos para configuração do MongoDB
Lembre-se de usar todo comando com o prefixo "sudo" para evitar quaisquer tipo de problemas relacionados com permissão.

- Primeiramente, baixe o arquivo compactado do MongoDB na sua máquina, pelo site http://www.mongodb.org/downloads
- Em seguida, descomprima o arquivo baixado em 3 pastas, que servirão para a arquitetura Master-Slave que formarão o cluster das máquinas Mongo.
- Dentro de cada pasta descompactada, há uma outra chamada "bin" onde deverá ser criado um arquivo mongodb.conf. Depois de criado, insira as seguintes linha no arquivo:

	dbpath= "caminho onde esta a pasta descompactada"

	bind_ip= "IP da sua máquina"

	port=27018

	replSet=damon

	rest=true
  
        Os números da porta deverão ser diferentes.

- Levante cada uma das instâncias através do comando a seguir, em cada uma das pastas descompactadas.

	mongod -f <caminho da pasta>/bin/mongodb.conf

- Execute o comando "mongo" em uma das instâncias criadas, que será a máquina primária (master).

	mongo --port "porta configurada no mongodb.conf"

	![](http://oi59.tinypic.com/slr3tl.jpg)

- Inicialize a instância escolhida

        rs.initiate()

   ![](http://oi59.tinypic.com/iehwgh.jpg)

	A qualquer momento você poderá checar a situação do seu cluster pelo comando rs.status()

- Adicione as máquinas secundárias ao cluster da primária


        rs.add("<IP da sua máquina>:<porta da máquina secundária>")

        Dependendo da quantidade de máquinas, repita esse processo

- Verifique se tudo funcionou e as máquinas foram classificadas como "primary" ou "secundary", e se estão em cluster

	rs.status()

![](http://i58.tinypic.com/2hwgxnk.png)

- Teste a configuração do cluster. Primeiramente através do Primary, e depois pelo Secundary

	use test

	db.coll.insert( { count:1 } )

        db.coll.find()     (leitura pelo primary)

        rs.slaveOk()       (leitura pelo secundary)

        db.coll.find()

![](http://i57.tinypic.com/dbplcm.png)


Pode-se utilizar a interface do mongo no browser para checar o status do cluster. Digitando "localhost:28017/_replSet" no browser, aparecerá uma interface parecida com a imagem abaixo:

![](http://i59.tinypic.com/hrcxlt.png)