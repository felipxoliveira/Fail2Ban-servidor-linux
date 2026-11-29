# 🛡️ Home SOC Lab | Threat Detection & Incident Response

![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian)
![Linux](https://img.shields.io/badge/Linux-Server-FCC624)
![Security](https://img.shields.io/badge/Security-Blue_Team-blue)
![Fail2Ban](https://img.shields.io/badge/Fail2Ban-Active-green)
![SOC](https://img.shields.io/badge/SOC-Home_Lab-blue)

## 📌 Sobre o projeto

Este projeto consiste na implementação de um laboratório doméstico de operações de segurança (SOC), utilizando um servidor físico com Debian GNU/Linux 13 (Trixie) e apenas 2 GB de memória RAM.

O objetivo é aplicar conceitos de segurança da informação, monitoramento de eventos, detecção de ameaças, análise de logs, contenção automática e investigação de incidentes.

## 🎯 Objetivos

- Implementar mecanismos de detecção de ameaças.
- Monitorar registros de autenticação Linux.
- Desenvolver políticas de segurança.
- Simular ataques em ambiente controlado.
- Automatizar a contenção de ameaças.
- Investigar possíveis comprometimentos.
- Elaborar relatórios de incidentes.

## 🖥️ 1. Infraestrutura do laboratório

| Recurso | Configuração |
|---|---|
| Sistema operacional | Debian GNU/Linux 13 (Trixie) |
| Memória RAM | 2 GB |
| Servidor | Computador físico residencial |
| IP do servidor | 192.168.0.184 |
| Estação de monitoramento | Windows |
| Cliente SSH | Termius |
| Dispositivo de simulação | Smartphone |
| Ferramenta de segurança | Fail2Ban |
| Firewall | nftables |
| Fonte de eventos | systemd Journal |
| Ambiente | Rede local |

## 📐 2. Arquitetura

```mermaid
flowchart TD
    A[Smartphone - Simulação] -->|Falhas de autenticação| B[Servidor Debian - SSH]
    B --> C[Systemd Journal]
    C --> D[Fail2Ban]
    D --> E{Limite de falhas atingido?}
    E -->|Sim| F[nftables - Bloqueio do IP]
    E -->|Não| G[Continua monitorando]
    D --> H[Logs de segurança]
    H --> I[Estação SOC - Windows]
    F --> J[Investigação e relatório]
```

O acesso do terminal pelo Windows foi utilizada para administração e monitoramento do servidor, enquanto um smartphone conectado à rede local foi utilizado para gerar eventos controlados de autenticação.

Essa separação permitiu realizar os testes sem bloquear o terminal administrativo.

## ⚙️ 3. Instalação do Fail2Ban

O Fail2Ban é uma ferramenta de prevenção de intrusões que monitora registros de serviços e aplica ações automáticas quando identifica comportamentos previamente definidos como suspeitos.

Inicialmente, foram atualizados os índices dos repositórios Debian:

```bash
sudo apt update
```

Em seguida, foram instalados os pacotes necessários:

```bash
sudo apt install fail2ban python3-systemd -y
```

A instalação foi validada utilizando:

```bash
fail2ban-client --version
sudo systemctl status fail2ban --no-pager
```

O serviço apresentou o estado active (running).

Durante a verificação inicial, o consumo de memória reportado pelo serviço foi de aproximadamente 15,3 MB, demonstrando sua viabilidade em um ambiente com recursos limitados.

### Evidência da instalação

![Instalação do Fail2Ban](images/01-instalacao-fail2ban.png)

## 🔐 4. Configuração da política de segurança

Foi criada uma política personalizada para monitoramento do serviço SSH.

Arquivo utilizado:

```text
/etc/fail2ban/jail.d/99-soc-lab.local
```

Configuração:

```ini
[sshd]
enabled = true
port = 22
filter = sshd
backend = systemd
maxretry = 5
findtime = 600
bantime = 60
banaction = nftables
```

### Parâmetros de segurança

| Parâmetro | Finalidade |
|---|---|
| enabled | Ativar a proteção |
| port | Monitorar a porta SSH |
| filter | Identificar eventos de autenticação |
| backend | Consultar registros do systemd |
| maxretry | Limite de cinco falhas |
| findtime | Janela de detecção de dez minutos |
| bantime | Bloqueio temporário de 60 segundos |
| banaction | Aplicar bloqueio através do nftables |

O tempo reduzido de bloqueio foi definido especificamente para fins educacionais e validação do laboratório.

### Evidência da configuração

![Política de segurança](images/02-configuracao-jail.png)

## ✅ 5. Validação da configuração

Antes da aplicação da política, foi utilizado o comando de validação:

```bash
sudo fail2ban-client -t
```

Os parâmetros foram consultados utilizando:

```bash
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
```

### Evidência da validação

![Validação da configuração](images/03-validacao-configuracao.png)

Após a configuração, o serviço foi reiniciado:

```bash
sudo systemctl restart fail2ban
```

O estado inicial da regra foi verificado através de:

```bash
sudo fail2ban-client status sshd
```

Inicialmente, não havia falhas contabilizadas ou endereços IP bloqueados.

![Estado inicial da Jail SSH](images/04-status-sshd.png)

## ⚔️ 6. Simulação controlada de ataque

Foi realizado um teste controlado de falhas repetidas de autenticação SSH utilizando um smartphone conectado à rede local.

| Informação | Valor |
|---|---|
| Identificador | SOC-INC-001 |
| Data | 29/11/2026 |
| Técnica simulada | Brute Force |
| MITRE ATT&CK | T1110 |
| IP de origem | 192.168.0.181 |
| IP de destino | 192.168.0.184 |
| Serviço | SSH |
| Porta | TCP/22 |
| Ferramenta de detecção | Fail2Ban |

O teste foi realizado exclusivamente em dispositivos próprios, sem exposição do servidor à internet e sem utilização de sistemas de terceiros.

### Evidência da simulação

![Simulação controlada](images/05-simulacao-ataque.png)

## 🔍 7. Detecção e monitoramento de eventos

Durante a simulação, os registros foram acompanhados em tempo real utilizando:

```bash
sudo tail -f /var/log/fail2ban.log
```

O Fail2Ban identificou cinco eventos de falha de autenticação provenientes do endereço IP utilizado na simulação.

Ao atingir o limite definido na política de segurança, foi registrado um evento de bloqueio automático.

### Eventos identificados

| Horário | Evento |
|---|---|
| 16:12:12 | Primeira falha detectada |
| 16:12:16 | Segunda falha detectada |
| 16:12:27 | Terceira falha detectada |
| 16:12:38 | Quarta falha detectada |
| 16:12:43 | Quinta falha detectada |
| 16:12:43 | Bloqueio automático registrado |

### Evidência da detecção

![Detecção de ameaças](images/06-deteccao-logs.png)

## 🚨 8. Contenção automática

A contenção foi acionada pelo Fail2Ban após a identificação das cinco falhas de autenticação.

O intervalo observado entre a primeira detecção e o registro de bloqueio foi de aproximadamente 31 segundos.

Para acompanhar a situação do endereço IP, foi utilizado:

```bash
sudo fail2ban-client status sshd
```

### Evidência do bloqueio

![IP bloqueado](images/07-ip-bloqueado.png)

## 🧱 9. Análise do firewall

A configuração utiliza o nftables como mecanismo de aplicação das regras de bloqueio.

Para investigar as regras do firewall, foi utilizado:

```bash
sudo nft list ruleset
```

Esse procedimento permite verificar as regras associadas à contenção automática e identificar os endereços bloqueados.

### Evidência do firewall

![Regras do firewall](images/08-regra-firewall.png)

## 🔓 10. Recuperação do acesso

A política de segurança foi configurada com um período de bloqueio temporário de 60 segundos.

Após esse período, espera-se que o Fail2Ban remova automaticamente o endereço IP da lista de bloqueios.

A investigação dos registros de desbloqueio foi realizada utilizando:

```bash
sudo tail -n 30 /var/log/fail2ban.log
```

### Evidência de desbloqueio

![Desbloqueio automático](images/09-ip-desbloqueado.png)

## 🕵️ 11. Investigação do incidente

Após a detecção e contenção, foi iniciada a investigação dos registros de autenticação SSH.

O objetivo foi verificar as atividades realizadas durante a janela temporal do incidente.

```bash
sudo journalctl -u ssh --since "2026-11-29 16:12:00" --until "2026-11-29 16:15:00" --no-pager
```

### Evidência da investigação

![Investigação dos logs SSH](images/10-investigacao-ssh.png)

### 11.1. Verificação de autenticações bem-sucedidas

Foi realizada uma consulta específica para identificar registros de autenticação bem-sucedida associados ao IP da simulação.

```bash
sudo journalctl -u ssh --since "2026-11-29 16:12:00" --until "2026-11-29 16:15:00" --no-pager | grep -E 'Accepted.*192\.168\.0\.181'
```

A consulta não retornou registros de autenticação bem-sucedida.

Esse resultado indica que não foram identificadas evidências de acesso bem-sucedido dentro do escopo consultado.

A ausência de resultados não representa, isoladamente, uma garantia de inexistência de comprometimento.

![Verificação de acessos](images/11-verificacao-acessos.png)

### 11.2. Reconstrução da linha do tempo

Para reunir os eventos associados ao endereço IP investigado, foi utilizado:

```bash
sudo grep -F '192.168.0.181' /var/log/fail2ban.log
```

A análise permite correlacionar eventos de detecção, bloqueio e desbloqueio registrados pela ferramenta.

![Timeline do incidente](images/12-timeline-incidente.png)

## 📋 12. Relatório de incidente

O cenário foi documentado seguindo conceitos de investigação e resposta a incidentes utilizados por equipes de segurança.

O relatório inclui:

- Identificação do incidente.
- Classificação de severidade.
- Endereços envolvidos.
- Análise de registros.
- Linha do tempo.
- Ações de contenção.
- Avaliação de impacto.
- Recomendações de segurança.

[Consultar relatório SOC-INC-001](incident-reports/SOC-INC-001.md)

## 📊 13. Resultados obtidos

| Indicador | Resultado |
|---|---|
| Falhas detectadas | 5 |
| Bloqueio registrado | Sim |
| Tempo entre primeira detecção e bloqueio | Aproximadamente 31 segundos |
| Tempo de bloqueio configurado | 60 segundos |
| Autenticações bem-sucedidas identificadas | Nenhuma na consulta realizada |
| Evidências técnicas | 12 |
| Ambiente utilizado | Laboratório local |

## 🛡️ 14. Aplicação em operações SOC

O laboratório permitiu aplicar conceitos relacionados às atividades de um Security Operations Center.

| Conceito | Aplicação prática |
|---|---|
| Security Monitoring | Monitoramento de eventos SSH |
| Log Analysis | Investigação de registros Linux |
| Threat Detection | Detecção de falhas repetidas |
| Event Correlation | Identificação de padrões de autenticação |
| Incident Triage | Análise e classificação do alerta |
| Automated Response | Acionamento automático de bloqueio |
| Containment | Contenção do endereço IP |
| Incident Investigation | Verificação de acessos |
| Incident Timeline | Reconstrução dos eventos |
| Incident Reporting | Documentação técnica |

## 🔧 15. Recomendações de segurança

- Priorizar autenticação SSH por chaves.
- Desabilitar autenticação por senha quando viável.
- Restringir acessos administrativos.
- Manter os pacotes do sistema atualizados.
- Monitorar regularmente os registros de segurança.
- Revisar políticas de bloqueio.
- Investigar eventos antes de classificá-los como incidentes reais.


## 📚 Referências

- [Fail2Ban](https://github.com/fail2ban/fail2ban)
- [Debian](https://www.debian.org/)
- [MITRE ATT&CK - T1110](https://attack.mitre.org/techniques/T1110/)
- [nftables](https://wiki.nftables.org/)

## 👨‍💻 Autor

Felipe de Oliveira Albino

Profissional de Tecnologia da Informação, formado em Análise e Desenvolvimento de Sistemas, com experiência em suporte técnico, hospedagem de sites, servidores Linux e Windows e administração de DNS.

Áreas de interesse: Infraestrutura, SysAdmin, Segurança da Informação.

[Projeto anterior - Linux Server & Pi-hole](https://github.com/felipxoliveira/linux-server-pi-hole)

---
Projeto desenvolvido para fins educacionais, desenvolvimento profissional e aplicação prática de conhecimentos em infraestrutura e segurança da informação.
