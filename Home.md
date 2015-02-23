### Avestruz primeiros passos:
# Meios de comunicação:
* Crie uma conta no GitHub para poder sincronizar os códigos

# Configuração do ambiente de trabalho:
* Verificar as máquinas do laboratório Sidad
* Melhorar os conhecimentos em Linux (comandos e instalações, alguns erros podem ocorrer durante alguns comandos, e a maioria das soluções envolve ter as variáveis do sistema adequadas, como o PATH, deem uma boa pesquisada sobre isso, _**mas muito cuidado ao mexer com variáveis do sistema!**_)
* Verifique se o java ta instalado "**java -version**" senão, instale-o (link de ajuda: https://www.digitalocean.com/community/articles/how-to-install-java-on-ubuntu-with-apt-get)
* Instalar Git: **$ sudo apt-get install git**
* Instalar o Eclipse (de preferencia pelo ADT Bundle do Android: http://developer.android.com/sdk/index.html, existe agora a IDE própria do Android, eu ainda estou avaliando-a para ver se é melhor do que o eclipse)
* Siga os passos de instalação do ADT Bundle: http://developer.android.com/sdk/installing/bundle.html
* (WINDOWS) Setar as variáveis do sistema para o Android:
**set ANDROID_HOME=C:\Users\"seu usuário"\AppData\Local\Android\sdk** (pode mudar dependendo da sua instalação do sdk...)
**set PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools**
* Instalar o Phonegap/Cordova:
 1. Instalar NodeJS: https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
 2. Instalar Ant: **$ sudo apt-get -u install ant**
 3. Teste a instalação do Node invocando **node** e **npm** no console
 4. Instale o Phonegap/Cordova: **$ sudo npm install -g cordova**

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