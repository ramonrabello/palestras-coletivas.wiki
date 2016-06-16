Este guia irá orientá-lo a instalar o ambiente de desenvolvimento necessário para executar o Palestras Coletivas (PC) no Mac OS X (versão 10.7 ou superior).

###Clonando o repositório
Para dar um clone do projeto, digite o seguinte comando:

    git clone https://github.com/ramonrabello/palestras-coletivas.git

###Instalando Homebrew
O [Homebrew](http://brew.sh/) é um gerenciador de pacotes para Mac OS X. Para instalar, basta digitar o comando:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Após a instalação, será possível instalar os pacotes por meio do comando:

    brew install <nome_do_pacote>

###Instalando Ruby (RVM)
É aconselhável você usar o [RVM](https://get.rvm.io), principalmente se você deseja manter várias versões do Ruby na sua máquina. Para isso, digite o seguinte comando:

    curl -sSL https://get.rvm.io | bash -s stable

Depois:

   rvm install ruby-2.2.1

Aguarde a instalação do RVM. Se você já tiver instalado, ele irá atualizar automaticamente. Para testar se a instalação funcionou corretamente, digite o comando:
   
    rvm --version

Se tudo ocorrer bem, deve aparecer a seguinte mensagem:

    VM reloaded!
    rvm X.XX.X (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]

## Instalando MongoDB
Para instalar o [MongoDB](https://www.mongodb.com/), digite o seguinte comando:

    brew install mongodb

Aproveite para instalar o [Genghis](http://genghisapp.com/), a biblioteca que gerencia o MongoDB. Digite o comando:

    gem install genghisapp

