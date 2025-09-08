# Monitoramento de Rede em Tempo Real com tcpdump

## 1. O que é o tcpdump?

`tcpdump` é um analisador de pacotes de dados via linha de comando. Ele "escuta" o tráfego em uma interface de rede e exibe os pacotes que correspondem a uma expressão booleana que você define. É uma ferramenta extremamente leve e versátil, disponível na maioria dos sistemas Unix (Linux, macOS, etc.).

## 2. Pré-requisitos

- **Acesso de Administrador (root/sudo)**
- **tcpdump instalado**

### Instalação
**Debian/Ubuntu:**
```bash
sudo apt-get update && sudo apt-get install tcpdump
```
**CentOS/RHEL/Fedora:**
```bash
sudo dnf install tcpdump
# ou
sudo yum install tcpdump
```

## 3. Uso Básico
```bash
sudo tcpdump
```
Pressione Ctrl + C para parar.

### Exemplo de saída
```
19:15:01.123456 IP meu-pc.local.ssh > servidor-remoto.com.443: Flags [P.], seq 123:456, ack 789, win 502, length 333
```

## 4. Parâmetros Essenciais
- **-i <interface>**: especifica a interface
- **-n / -nn**: evita resolução de nomes
- **-c <numero>**: captura um número específico de pacotes
- **-v / -vv / -vvv**: aumentar verbosidade

## 5. Filtros
### a) Por Host
```bash
sudo tcpdump -i eth0 -nn host 192.168.1.10
sudo tcpdump -i eth0 -nn src host 8.8.8.8
sudo tcpdump -i eth0 -nn dst host 192.168.1.50
```
### b) Por Porta
```bash
sudo tcpdump -i eth0 -nn port 80
sudo tcpdump -i eth0 -nn src port 443
sudo tcpdump -i eth0 -nn dst port 22
```
### c) Por Protocolo
```bash
sudo tcpdump -i eth0 -nn icmp
sudo tcpdump -i eth0 -nn udp
```
### d) Combinação de Filtros
```bash
sudo tcpdump -i eth0 -nn 'host 192.168.1.10 and (port 80 or port 443)'
sudo tcpdump -i eth0 -nn 'dst net 10.0.0.0/24 and not port 22'
sudo tcpdump -i eth0 -nn 'src host 192.168.1.15 and icmp[icmptype] = icmp-echo'
```

## 6. Exemplos Práticos
```bash
# Site não carregando
sudo tcpdump -i any -nn 'host IP_DO_SERVIDOR_WEB and port 443'

# Servidor DNS
sudo tcpdump -i any -nn 'port 53'

# Força bruta SSH
sudo tcpdump -i eth0 -nn 'dst port 22 and tcp[tcpflags] & tcp-syn != 0'
```

## 7. Salvando Capturas
```bash
# Salvar captura
sudo tcpdump -i eth0 -nn 'port 443' -w captura_https.pcap

# Ler captura salva
tcpdump -nn -r captura_https.pcap 'host 1.1.1.1'
```

**Fluxo recomendado:** Captura ampla -> salvar `.pcap` -> analisar no Wireshark.
