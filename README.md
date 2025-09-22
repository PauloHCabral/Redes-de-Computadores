# Redes-de-Computadores
Modelo OSI


O que é o modelo OSI e pra que serve

O Modelo OSI (Open Systems Interconnection) é um modelo conceitual em 7 camadas criado pela ISO para padronizar como sistemas de rede comunicam-se entre si.
Ele não é um protocolo, é uma referência que ajuda a entender responsabilidades (cada camada tem tarefas próprias), projetar redes e resolver problemas (diagnóstico por camadas).


Principais objetivos:

Separar funções de rede em camadas para modularidade.

Facilitar interoperabilidade entre fabricantes.

Ajudar no diagnóstico (separar problemas por camada).

Visão geral das 7 camadas (de cima para baixo)
7 — Aplicação (Application)

O que faz: Interface entre o usuário/aplicativo e a rede. Fornece serviços de alto nível (e-mail, web, transferência de arquivos).

Funções principais: protocolos de aplicação, apresentação/formatos (às vezes), autenticação, interface com apps.

Protocolos/Exemplos: HTTP, HTTPS, FTP, SMTP, IMAP, DNS, SSH, Telnet, SNMP.

PDU (unidade de dados): Dados (message).


6 — Apresentação (Presentation)

O que faz: Formatação e tradução de dados, serialização, compressão, criptografia/cripto-descriptação.

Funções principais: conversão de codificações (ASCII/UTF-8), compressão (ZIP), criptografia (TLS/SSL — historicamente atribuídos aqui).

Protocolos/Exemplos: TLS/SSL (às vezes considerado aqui ou na aplicação), MIME, codecs (JPEG, MPEG).

PDU: Dados.


5 — Sessão (Session)

O que faz: Gerencia sessões/diálogos entre aplicações (estabelecer, manter, finalizar).

Funções principais: controle de diálogo, sincronização (checkpoints), gerenciamento de conexões lógicas.

Protocolos/Exemplos: NetBIOS, RPC, SIP (parte de sessões em VoIP). (Na prática muitas funções do nível de sessão estão embutidas em camadas superiores.)

PDU: Dados.


4 — Transporte (Transport)

O que faz: Transporte de dados fim-a-fim entre hosts; confiabilidade, controle de fluxo, multiplexação por porta.

Funções principais: segmentação/reassemble, números de porta, controle de erros, retransmissão (se necessário), controle de congestionamento (para TCP).

Protocolos/Exemplos: TCP (confiável, orientado à conexão), UDP (não confiável, sem conexão), SCTP.

PDU: Segmento (TCP) / Datagram (UDP).

3 — Rede (Network)

O que faz: Encaminhamento (routing) e endereçamento lógico para mover pacotes entre redes.

Funções principais: endereçamento IP, roteamento, fragmentação/MTU, seleção de caminho.

Protocolos/Exemplos: IPv4, IPv6, ICMP, OSPF, BGP.

PDU: Pacote (packet).

2 — Enlace de Dados (Data Link)

O que faz: Transmissão confiável de quadros entre nós na mesma rede física; controle de acesso ao meio.

Funções principais: encapsular pacotes em frames, endereçamento físico (MAC), detecção/correção de erros (FCS/CRC), controle de acesso (CSMA/CD, etc.), tratamento de retransmissões locais.

Protocolos/Exemplos: Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), PPP, ARP (funciona na fronteira L2/L3).

Dispositivos: Switches, bridges, NICs.

PDU: Frame (quadro).

1 — Física (Physical)

O que faz: Transporte de bits brutos pelo meio físico.

Funções principais: sinais elétricos/ópticos/rádio, taxas de transmissão, conectores, topologia física, codificação de bits, sincronização de bits.

Exemplos: cabos (CAT5/6), fibra óptica, repetidores, hubs, padrões como Ethernet física, Wi-Fi (camada física).

PDU: Bits (0s e 1s, sinais).

Encapsulamento — como os dados se movem (passo a passo)

Quando uma aplicação envia algo (ex.: um navegador pede uma página HTTP):

Aplicação (7) cria a mensagem HTTP.

Apresentação (6) pode cifrar/comprimir (ex.: TLS).

Sessão (5) abre controla o diálogo (se necessário).

Transporte (4): TCP segmenta a mensagem, adiciona cabeçalho (porta origem/destino, seq/ack). → Segmento

Rede (3): encapsula segmento em um pacote IP (endereço IP origem/destino). → Pacote

Enlace (2): coloca pacote em quadro Ethernet (MAC origem/destino), adiciona CRC/FCS. → Frame

Física (1): converte o quadro em sinais físicos e envia.

No receptor: processo inverso (desencapsulamento) — física → enlace → rede → transporte → ... → aplicação.

Alguns conceitos importantes

Endereços lógicos vs físicos: IP = endereço lógico (Camada 3). MAC = endereço físico (Camada 2).

Portas: identificam aplicações (Camada 4). Ex.: 80 (HTTP), 443 (HTTPS), 53 (DNS/UDP).

Checksum/CRC: verificação de integridade em L2 (FCS), L3 (IP header checksum), L4 (TCP/UDP checksum).

MTU e Fragmentação: MTU é o tamanho máximo em L2; se pacote > MTU, pode ocorrer fragmentação no nível de rede.

Fluxo vs Congestionamento: controle de fluxo (L4, evita inundar receptor); controle de congestionamento (L4, TCP ajusta envio conforme rede).

Mapas práticos: protocolos e dispositivos por camada

L1 (Física): cabos, repetidores, hubs.

L2 (Enlace): switches, bridges, NICs, protocolos Ethernet/802.11, ARP.

L3 (Rede): roteadores, firewalls de nível 3, IP, ICMP, OSPF, BGP.

L4 (Transporte): gateways/LB orientados a portas, TCP/UDP, NAT (trabalha em L3/L4).

L5/6/7 (Sessão/Apresentação/Aplicação): proxies, servidores web, servidores DNS, serviços (TLS, HTTP, SMTP).

Diferença entre OSI e o modelo TCP/IP

O modelo TCP/IP (4 camadas) é o usado na prática e agrupa várias camadas do OSI:

Aplicação (OSI 7/6/5) → Aplicação TCP/IP

Transporte (OSI 4) → Transporte (TCP/UDP)

Internet (OSI 3) → Internet (IP)

Link (OSI 2/1) → Acesso à rede

OSI é mais didático/teórico; TCP/IP é prático/implementado.

Exemplo prático resumido

Navegador → pedido HTTP para www.exemplo.com:

App cria HTTP (L7) → TLS cifra (L6) → TCP segmenta e porta 443 (L4) → IP coloca roteamento (L3) → Ethernet adiciona MAC do gateway (L2) → bits na fibra/cabo (L1).

Uso na prática: troubleshooting (diagnóstico por camada)

Diagnóstico por camada facilita achar onde está o problema:

L1 (Física): cabos, LEDs da NIC, sincronização. Comandos/ações: verificar cabos, trocar porta, testar loopback, ethtool/ip link.

L2 (Enlace): VLANs, MAC, switch. Comandos: arp -a (checar MACs), show mac address-table (switch).

L3 (Rede): rotas, IPs, gateway. Comandos: ping, traceroute/tracert, ip route, route.

L4 (Transporte): portas e sockets. Comandos: netstat -tulpn / ss -tulpn, telnet host port para testar porta.

L7 (Aplicação): DNS, serviço, autenticação. Comandos: nslookup/dig, checar logs do serviço (webserver/db).

Exemplos rápidos:

ping 8.8.8.8 — testa L3 (ICMP).

tracert google.com (Windows) / traceroute google.com (Linux) — rastrear rota L3.

arp -a — tabela ARP (L2 ↔ L3).

nslookup exemplo.com / dig exemplo.com — resolver DNS (L7).

telnet servidor 80 — ver se porta TCP está aberta (L4/L7).

Segurança por camada (exemplos)

L1: proteção física, cabos seguros.

L2: 802.1X (autenticação), VLANs, MAC filtering.

L3: IPsec (VPN), ACLs em roteadores.

L4: firewalls baseados em portas, limitadores de taxa.

L7: WAFs (Web Application Firewall), TLS, autenticação no app, validação de entrada.

Erros/fragilidades e casos especiais

ARP é “meio caminho” (L2/L3) — resolve IP → MAC.

MPLS frequentemente chamado de L2.5.

NAT atua na fronteira de L3/L4 (altera endereços/ports).

TLS historicamente L6 mas muitas vezes implementado na camada de aplicação.

Tabela resumo (compacta)
Camada	Função principal	PDU	Exemplos
7 Aplicação	Interface app/serviço	Dados	HTTP, DNS, SMTP
6 Apresentação	Formato / Cripto	Dados	TLS, JPEG, MIME
5 Sessão	Controle de diálogo	Dados	NetBIOS, RPC
4 Transporte	Confiabilidade / Portas	Segmento / Datagram	TCP, UDP
3 Rede	Endereçamento / Roteamento	Pacote	IP, ICMP, OSPF
2 Enlace	Frames / MAC / Switch	Frame	Ethernet, ARP, 802.11
1 Física	Bits / Sinais	Bits	Cabos, fibra, hubs
Dicas práticas e boa leitura

Use o modelo OSI como mapa mental para separar problemas.

Lembre-se: no mundo real, camadas se misturam — o modelo é uma ferramenta.

Ferramentas úteis: ping, traceroute/tracert, arp, ip/ifconfig, netstat/ss, tcpdump/wireshark, nslookup/dig.
