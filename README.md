# Simulação de Rede Corporativa — Cisco Packet Tracer

Projeto desenvolvido no **Cisco Packet Tracer** para simular a infraestrutura de rede de uma empresa, incluindo segmentação da rede local em três sub-redes, servidores, impressoras, roteamento, DNS e acesso à Internet.

---

## Visão geral

A rede da empresa é dividida em três segmentos:

- **Escritório 1**
- **Escritório 2**
- **Técnicos**

Cada segmento possui uma sub-rede própria.

Além da rede interna, o projeto simula uma pequena Internet contendo servidores web para:

- `google.com`
- `facebook.com`
- `instagram.com`
- `sitedaempresa.com`

Também existe um servidor DNS simulado utilizando o endereço `8.8.8.8`.

---

# Topologia

```text
                          INTERNET
                             |
                       Fibra Óptica
                             |
                       ┌───────────┐
                       │  Roteador │
                       │    ISP    │
                       └─────┬─────┘
                             |
                       ┌─────┴─────┐
                       │  Roteador │
                       │  Empresa  │
                       └─────┬─────┘
                             |
                       ┌─────┴─────┐
                       │   Switch  │
                       │   Core    │
                       └─────┬─────┘
                             |
          ┌──────────────────┼──────────────────┐
          |                  |                  |
          |                  |                  |
     VLAN 10            VLAN 20            VLAN 30
 Escritório 1         Escritório 2          Técnicos
          |                  |                  |
     ┌────┴────┐        ┌────┴────┐        ┌────┴────┐
     |         |        |         |        |         |
    PCs    Impressoras PCs   Impressoras  PCs    Servidores
     6         2        6         2        4         2
```

---

# Estrutura da empresa

## Escritório 1

Equipamentos:

- 6 computadores
- 2 impressoras

Total:

```text
8 dispositivos
```

Rede:

```text
192.168.10.0/24
```

Gateway:

```text
192.168.10.1
```

---

## Escritório 2

Equipamentos:

- 6 computadores
- 2 impressoras

Total:

```text
8 dispositivos
```

Rede:

```text
192.168.20.0/24
```

Gateway:

```text
192.168.20.1
```

---

## Setor de Técnicos

Equipamentos:

- 4 computadores
- 1 servidor de dados
- 1 servidor web

Total:

```text
6 dispositivos
```

Rede:

```text
192.168.30.0/24
```

Gateway:

```text
192.168.30.1
```

---

# Endereçamento IP

| Setor | VLAN | Rede | Máscara | Gateway |
|---|---:|---|---|---|
| Escritório 1 | 10 | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` |
| Escritório 2 | 20 | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` |
| Técnicos | 30 | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` |

---

# Endereçamento dos dispositivos

## Escritório 1

| Dispositivo | IP |
|---|---|
| PC1 | `192.168.10.10` |
| PC2 | `192.168.10.11` |
| PC3 | `192.168.10.12` |
| PC4 | `192.168.10.13` |
| PC5 | `192.168.10.14` |
| PC6 | `192.168.10.15` |
| Impressora 1 | `192.168.10.20` |
| Impressora 2 | `192.168.10.21` |

Gateway:

```text
192.168.10.1
```

DNS:

```text
8.8.8.8
```

---

## Escritório 2

| Dispositivo | IP |
|---|---|
| PC1 | `192.168.20.10` |
| PC2 | `192.168.20.11` |
| PC3 | `192.168.20.12` |
| PC4 | `192.168.20.13` |
| PC5 | `192.168.20.14` |
| PC6 | `192.168.20.15` |
| Impressora 1 | `192.168.20.20` |
| Impressora 2 | `192.168.20.21` |

Gateway:

```text
192.168.20.1
```

DNS:

```text
8.8.8.8
```

---

# Técnicos

| Dispositivo | IP |
|---|---|
| PC Técnico 1 | `192.168.30.10` |
| PC Técnico 2 | `192.168.30.11` |
| PC Técnico 3 | `192.168.30.12` |
| PC Técnico 4 | `192.168.30.13` |
| Servidor de Dados | `192.168.30.20` |
| Servidor Web | `192.168.30.21` |

Gateway:

```text
192.168.30.1
```

DNS:

```text
8.8.8.8
```

---

# VLANs

## VLAN 10 — Escritório 1

```text
VLAN ID: 10
Nome: ESCRITORIO1
Rede: 192.168.10.0/24
```

## VLAN 20 — Escritório 2

```text
VLAN ID: 20
Nome: ESCRITORIO2
Rede: 192.168.20.0/24
```

## VLAN 30 — Técnicos

```text
VLAN ID: 30
Nome: TECNICOS
Rede: 192.168.30.0/24
```

---

# Comunicação entre VLANs

O roteador realiza o roteamento entre as três redes.

```text
192.168.10.0/24
       |
     VLAN 10
       |
       ↓
   ┌──────────────────┐
   │     Roteador     │ 
   └──────────────────┘
      ↑              ↑
   VLAN30         VLAN20
      |              |
192.168.30.0/24 192.168.20.0/24

       ↑
     VLAN 30
       |
192.168.30.0/24
```

A comunicação entre VLANs permite que dispositivos de diferentes setores se comuniquem quando permitido pela configuração da rede.

---

# Conexão com a Internet

A empresa possui uma conexão com um roteador que representa o provedor de Internet.

```text
Rede Corporativa
       |
Roteador Empresa
       |
       | Fibra Óptica
       |
Roteador ISP
       |
    INTERNET
```

---

# Enlace WAN

O enlace entre a empresa e o ISP utiliza uma rede separada.

```text
Empresa                ISP
10.0.0.1          10.0.0.2
    |                  |
    └──── Fibra ───────┘
```

Rede utilizada:

```text
10.0.0.0/30
```

| Dispositivo | IP |
|---|---|
| Roteador Empresa | `10.0.0.1` |
| Roteador ISP | `10.0.0.2` |

---

# Roteamento

O roteador da empresa possui uma rota padrão para o ISP:

```text
0.0.0.0/0 → 10.0.0.2
```

Configuração:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

O roteador ISP possui as rotas necessárias para alcançar as redes internas e as redes que representam a Internet.

---

# NAT

Para simular uma rede corporativa acessando a Internet, pode ser utilizado NAT/PAT.

As redes privadas:

```text
192.168.10.0/24
192.168.20.0/24
192.168.30.0/24
```

são traduzidas para o endereço público da empresa.

Exemplo:

```text
192.168.10.10
       |
       ↓
   NAT/PAT
       |
       ↓
200.0.0.2
       |
       ↓
   INTERNET
```

---

# Servidores da Internet

Para representar a Internet no Packet Tracer, foram criados servidores web simulando diferentes sites.

## Servidor Google

```text
Domínio:
google.com

IP:
200.0.0.10
```

## Servidor Facebook

```text
Domínio:
facebook.com

IP:
200.0.0.11
```

## Servidor Instagram

```text
Domínio:
instagram.com

IP:
200.0.0.12
```

## Servidor da Empresa

```text
Domínio:
sitedaempresa.com

IP:
200.0.0.13
```

---

# Servidores Web

Cada servidor possui o serviço HTTP habilitado.

Ao acessar:

```text
http://google.com
```

o computador consulta o DNS, descobre o endereço IP do servidor e realiza uma conexão HTTP.

O mesmo processo ocorre para:

```text
http://facebook.com
http://instagram.com
http://sitedaempresa.com
```

---

# Servidor DNS

O projeto possui um servidor DNS simulado utilizando o endereço:

```text
8.8.8.8
```

O servidor mantém os seguintes registros:

| Domínio | Endereço IP |
|---|---|
| `google.com` | `200.0.0.10` |
| `facebook.com` | `200.0.0.11` |
| `instagram.com` | `200.0.0.12` |
| `sitedaempresa.com` | `200.0.0.13` |

---

# Funcionamento do DNS

Quando um computador tenta acessar:

```text
google.com
```

ele envia uma consulta para:

```text
8.8.8.8
```

O DNS responde:

```text
google.com → 200.0.0.10
```

Então o computador acessa o servidor:

```text
200.0.0.10
```

Fluxo:

```text
┌──────────┐
│   PC     │
└────┬─────┘
     │
     │ google.com
     ↓
┌──────────┐
│   DNS    │
│ 8.8.8.8  │
└────┬─────┘
     │
     │ 200.0.0.10
     ↓
┌──────────┐
│  Router  │
└────┬─────┘
     │
     │ Internet
     ↓
┌──────────────┐
│ Google Web   │
│ 200.0.0.10   │
└──────────────┘
```

---

# Servidor de Dados

O setor de técnicos possui um servidor dedicado ao armazenamento de dados.

```text
Servidor de Dados

IP:
192.168.30.20

Rede:
192.168.30.0/24
```

Ele pode ser utilizado para simular:

- FTP
- armazenamento de arquivos
- banco de dados
- backup

---

# Servidor Web da Empresa

A empresa possui seu próprio servidor web:

```text
IP interno:
192.168.30.21
```

Externamente, o servidor é representado pelo domínio:

```text
sitedaempresa.com
```

No DNS:

```text
sitedaempresa.com → 200.0.0.13
```

---

# Testes

## Teste de conectividade local

A partir de um computador do Escritório 1:

```bash
ping 192.168.10.1
```

---

## Teste entre subnets

Do Escritório 1:

```bash
ping 192.168.20.10
```

Do Escritório 2:

```bash
ping 192.168.30.20
```

Esses testes verificam o funcionamento do roteamento entre as VLANs.

---

## Teste do servidor DNS

No PC:

```bash
nslookup google.com
```

Resultado esperado:

```text
google.com → 200.0.0.10
```

Também podem ser testados:

```bash
nslookup facebook.com
nslookup instagram.com
nslookup sitedaempresa.com
```

---

## Teste dos servidores Web

No navegador do PC:

```text
http://google.com
```

```text
http://facebook.com
```

```text
http://instagram.com
```

```text
http://sitedaempresa.com
```

Cada domínio deve apresentar a página correspondente hospedada no servidor web simulado.

---

# Tecnologias e conceitos utilizados

- Cisco Packet Tracer
- IPv4
- Ethernet
- Fibra óptica
- VLAN
- Subnetting
- Switching
- Routing
- Roteamento estático
- Rota padrão
- NAT/PAT
- DNS
- HTTP
- Servidores Web
- Redes LAN
- Redes WAN

---

# Estrutura do repositório

```text
packet-tracer-network/
│
├── README.md
│
├── packet-tracer/
│   └── empresa-network.pkt
│
└── docs/
    └── images/
        ├── topologia.png
        ├── vlans.png
        ├── router.png
        ├── dns.png
        ├── web-servers.png
        └── testes.png
```

---

# Como executar

1. Instale o **Cisco Packet Tracer**.
2. Clone este repositório.
3. Abra o arquivo:

```text
packet-tracer/empresa-network.pkt
```

4. Verifique as configurações dos dispositivos.
5. Utilize o modo **Simulation** para acompanhar os pacotes.
6. Realize os testes de conectividade.

---
