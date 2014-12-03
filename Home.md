# Como Instalar o Patent2Net no GNU/Linux (Ubuntu 1404)
_por Alexsandro Carvalho (alexsandroccarv@ccarvalho.net)_

## Instalando
**Atualizando o sistema operacional**

`sudo apt-get update && sudo apt-get dist-upgrade -y`

**Instalando python e demais dependências**

`sudo apt-get install python python-pip python-networkx python-requests -y && sudo apt-get install python-software-properties `

**Instalando java**

`sudo add-apt-repository ppa:webupd8team/java && sudo apt-get update && sudo apt-get install oracle-java7-installer -y`

**instalando git**

`sudo apt-get install git`

**Baixando o Patent2Net**

`git clone git://github.com/Patent2net/Patent2Net.git`
`git clone git://github.com/55minutes/python-epo-ops-client.git`


## Usando o Patent2Net
**ir para o diretório**

`cd patents2net/Current`

**Realizando a pesquisa**

`python OpsGather-PatentList.py Your_File.dump "search expression"`
