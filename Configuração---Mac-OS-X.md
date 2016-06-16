## Configurando o Palestras-Coletivas no Mac OS X
Este guia irá orientá-lo a instalar o ambiente de desenvolvimento necessário para executar o Palestras Coletivas (PC) no Mac OS X (versão 10.7 ou superior).

###Instalando Homebrew
O [Homebrew](http://brew.sh/) é um dos gerenciadores de pacotes para Mac OS X. Para instalar, basta digitar o comando:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

###Instalando Ruby (RVM)
É aconselhável você usar o gerenciador de versões Ruby (RVM). Para isso, siga os passos. Então, abra o Terminal e digite o seguinte comando:

    curl -sSL https://get.rvm.io | bash -s stable

Aguarde a instalação do RVM. Se você já tiver instalado, ele irá atualizar automaticamente. Para testar se a instalação funcionou corretamente, digite o comando:
   
    rvm --version

Se tudo ocorrer bem, deve aparecer a seguinte mensagem:

    VM reloaded!
    rvm 1.27.0 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]

## Instalando MongoDB
Para instalar o MongoDB, digite o seguinte

