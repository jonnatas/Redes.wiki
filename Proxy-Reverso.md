# Proxy vs Proxy Reverso
Primeiramente o que é um Proxy?

O objetivo principal de um servidor proxy é possibilitar que máquinas de uma rede privada possam acessar uma rede pública, como a Internet, sem que para isto tenham uma ligação direta com esta.

O proxy reverso:
servidor instalado entre a internet e os servidores web internos. 

O proxy reverso é a única interface que comunica o Servidor Web com os clientes da rede, Protegendo os dados do servidor a acesso externo.

# Alguns serviços utilizados no proxy reverso

1. Segurança: É a única interface externa da rede, escondendo os demais servidores;
2. Criptografia: Pode-se implementar a criptografia SSL no Proxy Reverso;
3. Balanceamento de carga: Distribui a carga de requisições para vários servidores;
4. Cache: Também pode realizar cache como um Proxy comum;
5. Compressão – Otimizar e comprimir o conteúdo tornando o acesso mais rápido;

# Balanceamento de Carga
Supondo que você tenha diversos web Servers rodando a mesma aplicação, ao instalar o Proxy reverso, este saberá distribuir as requisições para o web server que não esteja sendo utilizado. Este procedimento é conhecido como balanceamento de carga.


![logoPrincipal](http://i.imgur.com/nDIFYbx.png)
Fonte: http://www.codeproject.com

# Alguns serviços utilizados no proxy reverso

* Segurança: É a única interface externa da rede, escondendo os demais servidores;
* Criptografía: Pode-se implementar a criptografía SSL no Proxy Reverso;
* Balanceamento de carga: Distribui a carga de requisições para vários servidores;
* Cache: Também pode realizar cache como um Proxy comum;
* Compressão – Otimizar e comprimir o conteúdo tornando o acesso mais rápido;

# Balanceamento de Carga

Supondo que você tenha diversos web servers rodando a mesma aplicação, ao instalar o Proxy reverso, este saberá distribuir as requisições para o web server que não esteja sendo utilizado. Este procedimento é conhecido como balanceamento de carga.

![fonte: https://imagens.canaltech.com.br/28890.44208-Balanceamento-de-Carga.png](https://imagens.canaltech.com.br/28890.44208-Balanceamento-de-Carga.png)

# Materiais utilizados
Apache2 				Configuração dos servidores e do Proxy

# A abordagem

* Implementou-se somente a funcionalidade de balanceamento de carga.
* 192.168.133.XX			      Cliente
* 192.168.133.200                       Servidor Proxy Reverso
* 192.168.133.44                        Servidor WEB 1
* 192.168.133.65                        Servidor WEB 2

Necessário configurar o DNS, optou-se pela utilização do BIND9 como servidor DNS, porém não conseguimos o resultado esperado, e configurou-se o DNS localmente no arquivo “/etc/hosts”

# Configura-se o DNS para apontar para o Proxy
\# /etc/hosts

* 127.0.0.1		localhost
* 127.0.1.1		jonnatas-pc
* 192.168.133.200		test.com
* 192.168.133.200		example.com
* ::1     ip6-localhost 	ip6-loopback
* fe00::0 		ip6-localnet
* ff00::0 		ip6-mcastprefix
* ff02::1 		ip6-allnodes
* ff02::2 		ip6-allrouters

# Instalação
Instala-se o Apache com os módulos necessários

root # apt-get install apache2
root # a2enmod proxy  proxy_balancer proxy_connect proxy_html proxy_http

Cria o arquivo que faz o redirecionamento
root\# vim /etc/apache2/sites-enabled/(nome da configuracao).conf

![00default.conf](http://i.imgur.com/avdviLf.png)

* ProxyRequests – Em Off evita que usem seu servidor para relay de spammers.
* ServerName – Endereço que vem na URL e que vai ser usado para proxy do endereço interno.
* Balancer-Manager– gerenciamento de como será feito a carga,
* ProxyPreserveHost – Em ON ele vai preservar o endereço do host que está fazendo o proxy e não daquele da diretiva ProxyPass.
* ProxyPass – O endereço do site após URL (/ raiz do site), e depois em qual servidor e porta está o site

# Reinicia o apache2
root \# service apache2 restart

# Dificuldades
* Implementar um DNS.
* Muitos tutoriais diferentes para p Proxy reverso.
* Documentação do Apache confusa.
* Subestimar o problema de configuração.
* Entender a real necessidade de utilizar um proxy reverso

# Resultados
Proxy reverso implementado com sucesso!

# Conclusão
Houve bastante dificuldade no início da implementação, uma vez que nenhum dos integrantes possui experiência com o apache, além de entender conceitualmente a necessidade de utilizar um proxy reverso. 
O Proxy Reverso foi implementado com sucesso