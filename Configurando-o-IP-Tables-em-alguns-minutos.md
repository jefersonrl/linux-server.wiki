<H1>Implementando em 10 minutos um Firewall Pessoal via iptables</H1>

<P>
<B><em>Colaboração: José Messias Alves da Silva</em></B>
</P>
<P>
<B><em>Data de Publicação: 02 de abril de 2008</em></B>
</P>
<P>
Atualmente, vivemos em uma contínua guerra virtual, onde tentativas de invasão são frequentes não só em ambientes corporativos como também em ambientes domésticos. Assim, pretende-se mostrar aqui como se pode implementar um pequeno <em>firewall</em> pessoal como base no <CODE>iptables</CODE>, o filtro de pacotes instalado por padrão em todas as distribuições de GNU/Linux, com o intuito de aumentar a segurança das estações de trabalho de usuários domésticos. Para tanto, utilizar-se-á apenas a tabela <CODE>filter</CODE> do <CODE>iptables</CODE>, visto que para este caso as demais tabelas são desnecessárias.
</P>
<P>
Vale ressaltar que nessa dica não há uma rigidez na construção das regras para o <em>firewall</em>, visto que o que pode ser bom para um certo usuário pode não ser bom para outro.
</P>
<P>
Entretanto, a intenção aqui é procurar apresentar um conjunto comum de regras aplicáveis a todos, podendo posteriormente, de acordo com o usuário, ser realizado apenas algumas adaptações.
</P>
<P>
A dica baseia-se na distribuição Debian, porém, pode ser utilizada para todas as distribuições. Como requerimentos, caso ainda não estejam carregados, será necessário o acréscimo dos módulos do Kernel <CODE>ip_tables</CODE> e <CODE>ipt_LOG</CODE>
</P>

<PRE>
  # modprobe ip_tables
  # modprobe ipt_LOG
</PRE>

<H2>Verificando serviços instalados e portas abertas</H2>

<P>
O primeiro passo é verificar quais são os serviços que estão sendo executados na estação já que, em geral, de acordo com a instalação de uma dada distribuição, certos serviços já estarão rodando, tais como:
</P>

<TABLE BORDER="1" CELLPADDING="4">
<TR>
<TD><B>sshd</B></TD>
<TD>Secure Shell Server, serviço de terminal remoto seguro.</TD>
</TR>
<TR>
<TD><B>http</B></TD>
<TD>Servidor web Apache</TD>
</TR>
<TR>
<TD><B>rpcbind</B></TD>
<TD>utilizado por alguns serviços de arquivos, como NFS. Seu uso deve ser evitado.</TD>
</TR>
</TABLE>

<P>
Para tanto, pode-se fazer uso das ferramentas <CODE>netstat</CODE> ou <CODE>nmap</CODE>.
</P>
<P>
Tendo <CODE>nmap</CODE> instalado na máquina, pode-se executar o seguinte comando para identificar os serviços e portas abertas na estação:
</P>

<PRE>
  # nmap -sS Nome_da_sua_Maquina  ou Seu_endereco_IP
</PRE>

<PRE>
  
  Starting Nmap 4.50 ( http://insecure.org ) at 2008-03-18 17:18 BRT
  Interesting ports on Sua_Maquina (Seu endereco_IP):
  Not shown: 1704 closed ports
  PORT     STATE SERVICE
  22/tcp   open  ssh
  80/tcp   open  http
  111/tcp  open  rpcbind
  113/tcp  open  auth
  
  Nmap done: 1 IP address (1 host up) scanned in 0.671 seconds
</PRE>

<P>
Pela saída do comando, podemos observar que há na estação os serviços <CODE>ssh</CODE>, o servidor web Apache (<CODE>http</CODE>), o serviço <CODE>rpcbind</CODE> (<em><B>R</B>emote <B>P</B>rocedure <B>C</B>all</em>, Chamada Remota de Procedimentos), utilizado pelo NFS para montar uma unidade remotamente. Há, também, o serviço <CODE>auth</CODE>, que é utilizado para identificação e autorização, muito freqüentemente usado por servidores de notícias, IRC (<em>Internet Relay Chat</em>) ou Correio.
</P>
<P>
Todos esse serviços da estação estão abertos a conexões provenientes de outras máquinas e,  em geral, não se necessita disponibilizá-los, exceto feita ao
</P>
<P>
o serviço <CODE>ssh</CODE>, que poderá ser necessário para se conectar a partir de uma outra máquina e que se costuma liberar apenas se esta tiver um endereço IP fixo.
</P>
<P>
Assim, é necessário apenas escolher quais serviços se deseja disponiblizar o acesso externo. Para esta dica foi escolhido o seguinte esquema de filtragem:
</P>

<UL>
<LI>Acesso total a estação localmente. Ou seja, todos os serviços devem estar disponíveis para o <CODE>localhost</CODE> ou endereço IP <CODE>127.0.0.1</CODE>.
<P></P>
<LI>Tentativas de conexão originadas de uma máquina remota para os serviços <CODE>rcpbind</CODE>,  <CODE>http</CODE> e <CODE>auth</CODE> devem ser bloqueadas.
<LI>Permitir acesso por meio do protocolo udp apenas para servidores DNS.
<P></P>
<LI>Permitir a acesso ssh apenas a apartir de certos endereços específicos, por exemplo, <CODE>192.168.0.10</CODE>.
<P></P>
<LI>Conexões estabelecidas e já relacionadas a algum conexão devem ser autorizadas.
<P></P>
<B>Nota:</B> Convém comentar (para os leitores iniciantes) sobre os termos <CODE>new</CODE>, <CODE>established</CODE> e <CODE>related</CODE>, relacionados ao protocolo TCP. TCP é um protocolo orientado a Conexão. Por Orientado a Conexão entende-se que todos os pacotes chegarão ao destino, sem qualquer perda de pacotes em trânsito. Caso um pacote seja perdido, há a retransmissão do mesmo. Essas propriedades são obtidas por meio de um conjunto de <em>flags</em>.  As principais flags são <CODE>SYN</CODE> (<B>SYN</B>chronize, Sincronizar) e <CODE>ACK</CODE> (<B>ACK</B>nowledge, Confirmar). Por exemplo, quando se clica em um determinado <em>link</em> no navegador, seu computador envia um pacote <CODE>SYN</CODE> para o servidor remoto que hospeda o <em>link</em>.  Esse processo é o ínicio de nova conexão, representado por <CODE>NEW</CODE>.
<P></P>
Quando o servidor recebe o pedido que tem a flag <CODE>SYN</CODE>, envia um aviso de confirmação de volta para a sua máquina, fixando a ele uma <em>flag</em> <CODE>SYN-ACK</CODE> .  Podemos chamar essa etapa de "relacionamento" da conexão, representada por <CODE>RELATED</CODE>. Assim que a sua máquina recebe o pacote <CODE>SYN-ACK</CODE>, ela responde com um pacote <CODE>ACK</CODE> final, que informa a máquina remota que o pacote foi realmente recebido.  Nesse momento, a conexão está estabelecida, o que se representa por <CODE>ESTABLISHED</CODE>.
<P></P>
Esse mecanismo é chamado de <em>Three-Way-Handshake</em>.
<P></P>
<LI>Não permitir o ínicio de uma nova conexão (<CODE>NEW</CODE>) para a estação a partir de uma máquina remota, ou seja, conexões só devem ser iniciadas pela estação.
<P></P>
<LI>Permitir todas as conexões originadas a partir estação.
<P></P>
<LI>Restringir todas as demais conexões de entrada.
</UL>

<H2>Construindo as Regras</H2>

<P>
Permitir a <CODE>localhost</CODE> acesso a tudo
</P>

<PRE>
  
  iptables -A INPUT -s 127.0.0.1 -j ACCEPT
  
  iptables -A OUTPUT -s 127.0.0.1 -j ACCEPT
  
</PRE>

<P>
Permitir todas conexões tcp estabelecidas e já relacionadas a alguma conexão para a máquina
</P>

<PRE>
  iptables -A INPUT -p tcp -m state --state ESTABLISHED,RELATED -j ACCEPT
</PRE>

<P>
Permitir acesso pelo protocolo udp apenas para o servidor DNS, supondo que este seja 192.168.0.1
</P>

<PRE>
  iptables -A INPUT -p udp -s 192.168.0.1 -j ACCEPT
</PRE>

<P>
Permitir acesso SSH apenas a partir do IP 192.168.0.10
</P>

<PRE>
  iptables -A INPUT -p tcp -s $IP_LIBERADO --dport 22 -j ACCEPT
</PRE>

<P>
Permitir todas as conexões de saída a partir da máquina
</P>

<PRE>
  iptables -A OUTPUT -j ACCEPT
</PRE>

<P>
Deste ponto em diante, colocar-se-á Regras de Negação.
</P>
<P>
Negar todas as novos conexões tcp a partir de máquinas remotas, registrando as tentativas.
</P>

<PRE>
  
  iptables -A INPUT -p tcp -m state --state NEW -j LOG
  
  iptables -A INPUT -p tcp -m state --state NEW -j DROP
  
</PRE>

<P>
Bloquear a porta 80 do servdior web Apache da máquina e, da mesma forma, também registrar as tentativas de conexão.
</P>

<PRE>
  
  iptables -A INPUT -p tcp -s 0/0 --dport 80 -j LOG
  
  iptables -A INPUT -p tcp -s 0/0 --dport 80 -j DROP
  
</PRE>

<P>
<B>Nota:</B> A regra <CODE>LOG</CODE> sempre deve anteceder a respectiva regra de filtragem.
</P>
<P>
Bloquear os demais acessos a SSH para a máquina, registrando tentativas.
</P>

<PRE>
  
  iptables -A INPUT -p tcp -s 0/0 --dport 22 -j LOG
  
  iptables -A INPUT -p tcp -s 0/0 --dport 22 -j DROP
  
</PRE>

<P>
Por fim, negar tudo que não se enquadrar em nenhuma das regras.
</P>

<PRE>
  
  iptables -A INPUT -j DROP
  
  iptables -A FORWARD -j DROP
  
</PRE>

<H2>Elaborando um script para automatizar o processo</H2>

<P>
Para automatizar, cria-se um arquivo em <CODE>/etc/init.d/firewall</CODE> com o seguinte contéudo:
</P>

<PRE>
  #!/bin/sh
  #
  # Exemplo de script Firewall Pessoal para GNU/Linux 2.6.x e iptables
  #
  # por Jose' Messias Alves da Silva
  #
  #
  
  LO_IFACE="lo"
  LO_IP="127.0.0.1"
  
  IP_LIBERADO="192.168.0.10"
  DNS="192.168.0.1"
  
  IPTABLES="/sbin/iptables"
  
  case "$1" in
  
  start)
  
          echo -e 'Iniciando Firewall Pessoal..\n'
  
          # Carregando os Modulos do Kernel
  
          modprobe ip_tables
          modprobe ipt_LOG
  
          # LocalHost - Aceita todos os pacotes
  
          $IPTABLES -A INPUT -s $LO_IP -j ACCEPT
          $IPTABLES -A OUTPUT -s $LO_IP -j ACCEPT
  
          $IPTABLES -A OUTPUT -j ACCEPT
  
          $IPTABLES -A INPUT -p udp -s $DNS -j ACCEPT
  
          $IPTABLES -A INPUT -p tcp -m state --state ESTABLISHED,RELATED -j ACCEPT
  
          $IPTABLES -A INPUT -p tcp -m state --state NEW -j LOG
          $IPTABLES -A INPUT -p tcp -m state --state NEW -j DROP
  
          $IPTABLES -A INPUT -p tcp -s 0/0 --dport 80 -j LOG
          $IPTABLES -A INPUT -p tcp -s 0/0 --dport 80 -j DROP
  
          # Permitir acesso SSH apenas a partir do IP 192.168.0.10
          $IPTABLES -A INPUT -p tcp -s $IP_LIBERADO --dport 22 -j ACCEPT
  
          #As demais tentativas a SSH, negar
          $IPTABLES -A INPUT -p tcp -s 0/0 --dport 22 -j LOG
          $IPTABLES -A INPUT -p tcp -s 0/0 --dport 22 -j DROP
  
          # Negar tudo que nao se enquadrar nas regras anteriores
          $IPTABLES -A INPUT -j DROP
          $IPTABLES -A FORWARD -j DROP
  
          echo -e 'Firewall Pessoal Iniciado ..\n'
  
  ;;
  
  stop)
  
          echo -e 'Parando Firewall Pessoal ..\n'
  
          # Limpando regras
          $IPTABLES -F
  
  ;;
  
  restart)
  
          echo -e 'Reiniciando Firewall Pessoal, aguarde ..\n'
  
          $0 stop
          sleep 2
          $0 start
  ;;
  
  *)
          echo "Sintaxe: $0 [ start | stop | restart ]"
  ;;
  
  esac
  
</PRE>

<P>
Após a criação do arquivo, é necessário torná-lo executável:
</P>

<PRE>
  # chmod +x /etc/init.d/firewall
</PRE>

<P>
Por fim, digita-se o seguinte comando para criar os links simbólicos nos diretórios de inicialização:
</P>

<PRE>
  # update-rc.d firewall defaults
</PRE>

<P>
Para iniciar o firewall, basta executar:
</P>

<PRE>
  # /etc/init.d/firewall start
</PRE>

<P>
ou
</P>

<PRE>
  # invoke-rc.d firewall start
</PRE>
