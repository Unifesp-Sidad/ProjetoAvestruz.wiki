Neste tutorial será explicado como submeter uma nova versão do aplicativo nu3 no **Google Play**.

Os procedimentos seguidos para atualizar uma versão no Google Play é diferente de quando postamos o aplicativo pela primeira vez. Nas próximas vezes, o Google Play precisa reconhecer que seu aplicativo é a mesma da postada anteriormente (porém modificado) e **substituí-la pela nova versão**. Para ocorrer esta identificação, todo aplicativo possui uma chave única **(keystore)** que funciona como uma assinatura digital. Esta chave é **secreta** e somente os integrantes do Projeto nu3 a tem (senão qualquer pessoa poderia modificar nosso aplicativo). Para ter acesso a keystore, fale com um dos integrantes.

![](http://postimg.org/image/anwizp9mh/)

###Atualizando a chave da nova versão

Na pasta do aplicativo (.../plataform/android), criar um aquivo texto chamado **ant.properties**. Dentro deste arquivo *.properties*, digite:
  
         key.store=/Users/username/Documents/path/to/my-release-key.keystore
         key.alias=app_name

#YOJIII, DEPOIS VC PODE MUDAR AS PARTES (acima) Q DEVEM SER MUDADAS, PLEASE?

Depois disso abra o prompt de comando e digite:

         phonegap build android

Assim que a execução terminar, verifique se na pasta (.../platforms/android/bin) foram criados os seguintes 5 arquivos:

        NOME_DO_APLICATIVO.ap_
        NOME_DO_APLICATIVO.ap_.d
        NOME_DO_APLICATIVO-debug.apk
        NOME_DO_APLICATIVO-debug-unaligned.apk
        NOME_DO_APLICATIVO-debug-unaligned.apk.d

###Versão Debug vs. Versão Release

Versão Debug é a versão de testes, que é constantemente mudada pelos desenvolvedores enquanto a Versão Release é a versão final, que será baixada pelo usuário. A Google Play aceita apenas a versão release (do usuário), portanto, é necessário transformar a versão debug em release. Perceba que todos os arquivos gerados anteriormente é do tipo *debug*.


_______________________________________________- Os próximos paragrafos estão em edição ainda
###Google Play

Vamos agora apenas conhecer o site em que as novas versões serão publicadas.

Entre no site do [Desenvolvedor](https://play.google.com/apps/publish) da Google Play. O site pedirá um usuário e uma senha. Peça estes dados a um dos integrantes do Projeto.