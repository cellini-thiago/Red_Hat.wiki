### PowerPath - Remoção de Discos

1º - Verificar Quais **Devices** Serão Removidos. A Equipe de **DataBase** Tem Que Informar os **Devices** a Serem Removidos.

2º - Coletar os **Wwns** dos Discos, Grepando os **Devices** Fornecidos por DataBase:

<pre><code>root@redhat # syminq -wwn -nodots | egrep -w "/dev/emcpowerXX|/dev/emcpowerXZ" | grep emcpower
/dev/emcpowerXX :EMC :SYMMETRIX :60000000000000000000000000000000
/dev/emcpowerXZ :EMC :SYMMETRIX :60000000000000000000000000000000</code></pre>

3º - Coletar os **Wwids** e a **Volumetria** dos Discos, Grepando os **Devices** Fornecidos por DataBase:

<pre><code>root@redhat # syminq -nodots | egrep -w --color "/dev/emcpowerXX|/dev/emcpowerXZ" | grep emcpower
/dev/emcpowerXX  :EMC     :SYMMETRIX       :0000  :70 00000 000 :    77760000
/dev/emcpowerXZ  :EMC     :SYMMETRIX       :0000  :70 00000 000 :    77760000</code></pre>

4º - Desassociar os **Divices** do Servidor:

<pre><code>root@redhat # blockdev --flushbufs /dev/emcpowerXX
root@redhat # blockdev --flushbufs /dev/emcpowerXZ</code></pre>

5º - Remover os **Devices** do Servidor:

<pre><code>root@redhat # powermt remove dev=emcpowerXX
root@redhat # powermt remove dev=emcpowerXZ</code></pre>

6º - Executar os Comandos **Release** & **Check** No Servidor Pós Remoção dos **Devices**:

<pre><code>root@redhat # powermt release
root@redhat # powermt check</code></pre>

### Atenção! Caso Sejam Discos "**Shared**", Realizar Procedimento Acima em Todos os Servidores.

**Feito!**
