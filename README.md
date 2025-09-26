Para o desenvolvimento do projeto de virtualização o grupo utilizou o Next JS para a integração de uma aplicação web com um codigo backend responsável por acessar o repositório docker e virtualizar os containers em uma VM. VM essa que foi criada em AWS EC2 como requisitado no enunciado do Projeto

O grupo decidiu fazer uma aplicação web básica para servir como uma espécie de guia para a universidade onde temos paginas que contam mais sobre o mackenzie e o porque de se escolher essa universidade. O backend é composto por configurações como a porta que vai ser aberto e funções que o dockerfile deve executar, no arquivo docker do back escolhemos a pasta que sera feito o push e alguns comando como run install para que as dependencias sejam baixadas ao iniciar e EXPOSE 25000, para expor a porta que sera aberta. Já na pasta front end temos a pagina Index que é o html principal e principalmente o dockerfile onde também temos o comando EXPOSE porem para a porta 8080.
Foi feito o push nas duas respectivas pastas para um repositório docker, com suas respectivas dependencias, e foi feita a conexão atráves de um fetch para um ip privado que acessa o repositório pela porta privada 25000 para poder acessar as imagens 

Após criar os arquivos para a aplicação web e integrar ao backend criamos um docker file para cada pasta respectiva então encapsulamos cada pasta em arquivo image em um repositório do docker

No ambiente AWS fizemos duas etapas:
1. Criação da VPC: onde nos criamos duas subnets para cada arquivo, ja que são duas aplicações diferentes. A Vpc criada utilizando IPv4 10.0.0.0/16 (ip privado) e nela, criamos duas subredes para cada tipo de aplicação, publica e privada 
2. Criação da instância EC2 : também foi criada uma instância para cada arquivo, com grupos de seguranças e permissões diferentes. A aplicação web tem um IP público para que assim possa acessar a Internet. Ja o backend está em uma instância privada

Criamos uma Subnet publica, que consiga fazer requisições web e possui um IP publico, conseguindo acessar a internet e também criamos uma subnet privada, que não possua IP publico e que seja acessado apenas pela EC2 do front, por meio de um NAT Gateway com tabela de rotas

Para cada maquina virtual foi criado um Security Group, afim de configurar as permissões e meios de acessos de cada VM. O grupo de securança da VM publica está aberta da porta padrão 8080, como requisitado, e também a porta 22 para o SSH. Já  o grupo de segurança da EC2 privada está aberta na porta 25000, sendo permitido entrada apenas por um ip especifico

Algumas dificuldades encotradas ao longo do projeto foram principalmente na criação e configuração do ambiente AWS, tanto quanto a criação e configuração do security group, alterando permissões e acessos e direcionamentos especificos quanto na comunicação das instancias front e web, uma vez que uma deve ser blindada e não se expor ao acesso a internet e outra poder possuir um IP público. A configuração de conexão entre as duas instâncias foi o ambito mais problematico na elaboração do projeto  
