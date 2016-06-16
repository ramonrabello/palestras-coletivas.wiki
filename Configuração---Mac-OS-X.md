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

## Instalando o Xcode
Para instalar o Xcode, siga os passos descritos [nesse link](http://installrails.com/steps/install_xcode). 

## Instalando o Bundler
Para instalar o Bundler, digite esse comando:

    gem install bundler

Se você estiver usando a versão El Captain (10.11) do Mac OS X, então terá que instalar o pacote openssl, pois o mesmo foi removido nesta versão. Para isso, digite:

    brew link --force openssl

Aproveite para instalar também o pacote eventmachine, caso contrário, o bundle do rails irá falhar. Digite o comando:

    gem install eventmachine

Se você estiver usando o El Captain, vai precisar instalar também o qt55 (removido do projeto WebKit nessa versão). Digite os comandos para instalar o qt55

    brew tap homebrew/versions
    brew install qt55
    brew link --force qt55

E depois o capybara-webkit:

    gem install capybara-webkit
    
## Inicializando o projeto
Para que o Bundler possa inicializar o projeto, digite o seguinte comando (dentro da pasta raíz do projeto):

    bundle install

Esse processo pode demorar ⌛. Então aproveite para tomar aquele café esperto! ☕ 

## Gerando dados com Rake
Digite o comando a seguir para preencher o banco com alguns dados:

    rake db:seed

## Iniciando o servidor do Rails
Para "startar" o server do rails, digite o comando: 

    rails s

Pronto! Agora digite a seguinte url no seu navegador favorito:
    
    localhost:3000

Parabéns! Você configurou perfeitamente o Palestras Coletivas no seu computador e poderá contribuir e evoluí-lo para ajudar a ficar cada vez melhor! 👍 
    

   


  