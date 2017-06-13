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

[Fonte: http://www.codeproject.com](http://imgur.com/a/pQytX)!
Fonte: http://www.codeproject.com
