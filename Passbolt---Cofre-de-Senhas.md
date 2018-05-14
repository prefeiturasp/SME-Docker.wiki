### Passbolt 
É uma ferramenta de gerenciamento de senhas para times. Livre, com código aberto,  extensível, baseada em OpenPGP e pode ser configurada em um servidor local. Veja mais informações no [site oficial](https://www.passbolt.com/) da ferramenta. Para a administração de servidores e sistemas, há necessidade da utilização de acessos administrativos do ambiente, deixar apenas uma pessoa com acesso admnistrativo é inseguro, caso ocorra um problema ou alguma intervenção seja necessária e o responsável não esteja presente, não há o que fazer até que o mesmo seja localizado. Por isso e para tornar a transferência de informações mais segura a COTIC adotou um cofre de senhas. Com o passbolt é possível salvar e compartilhar senhas de forma segura.

### Instalação e configuração - via docker-compose:

**Requisitos obrigatórios:**
* Docker CE

**Requisitos Opcionais:**
* MySQL >= 5.0 Se há intenção de não utilizar o mysql em um container do docker 
* docker-compose se planeja usar um arquivo docker-compose.yml para rodar o passbolt (veja [aqui](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-centos-7) como instalar o docker-compose em um centOS) 

**Instalando com docker-compose em um centOS 7**

`git clone https://github.com/passbolt/passbolt_docker`

`cd passbolt_docker`

Após clonar e ir para a pasta execute o comando para rodar o containter:

 `docker-compose -f docker-compose.yml up`

Em uma outra aba do terminal no mesmo diretório crie o primeiro usuário:

 `docker-compose exec passbolt su -m -c "/var/www/passbolt/bin/cake \`

                                `passbolt register_user \`

                                `-u <seu@email.com> \`

                                `-f <seunome> \`

                                `-l <seusobrenome> \`

                                `-r admin" -s /bin/sh www-data`



A resposta desse comando deve ser algo similar a:

`https://seudominio.com/setup/install/1eafab88-a17d-4ad8-97af-77a97f5ff552/f097be64-3703-41e2-8ea2-d59cbe1c15bc`

Copie e cole no seu navegador e termine as configurações via interface gráfica.

