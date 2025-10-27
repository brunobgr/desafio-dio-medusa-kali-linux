# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Este projeto documenta um desafio prático de cibersegurança, onde foram simulados ataques de força bruta contra diferentes serviços utilizando a ferramenta Medusa no Kali Linux. O objetivo é compreender na prática o funcionamento desses vetores de ataque, aprender a identificá-los e implementar medidas de proteção eficazes.

> **⚠️ Aviso Legal**: Este projeto foi desenvolvido exclusivamente para fins educacionais e em um ambiente de laboratório controlado. Todas as técnicas demonstradas devem ser utilizadas apenas em sistemas para os quais você tenha permissão explícita e por escrito. O autor não se responsabiliza por qualquer uso indevido ou ilegal destas informações.

## Índice
- [Descrição do Desafio](#descrição-do-desafio)
- [Ferramentas Utilizadas](#ferramentas-utilizadas)
- [Configuração do Ambiente](#configuração-do-ambiente)
  - [Criação da Rede Host-Only](#criação-da-rede-host-only)
  - [Configuração das Máquinas Virtuais](#configuração-das-máquinas-virtuais)
- [Execução dos Ataques](#execução-dos-ataques)
  - [Cenário 1: Força Bruta no Serviço FTP (Metasploitable 2)](#cenário-1-força-bruta-no-serviço-ftp-metasploitable-2)
  - [Cenário 2: Força Bruta em Formulário Web (DVWA)](#cenário-2-força-bruta-em-formulário-web-dvwa)
  - [Cenário 3: Password Spraying em SMB (Metasploitable 2)](#cenário-3-password-spraying-em-smb-metasploitable-2)
- [Análise dos Resultados e Validação de Acesso](#análise-dos-resultados-e-validação-de-acesso)
- [Medidas de Mitigação e Recomendações](#medidas-de-mitigação-e-recomendações)
- [Conclusão e Aprendizados](#conclusão-e-aprendizados)
- [Licença](#licença)

## Descrição do Desafio

O desafio consistia em configurar um ambiente seguro para simular ataques de força bruta, documentar cada etapa e refletir sobre as vulnerabilidades exploradas e as respectivas contramedidas. Os objetivos específicos foram:

1.  **Configurar o Ambiente**: Implementar duas máquinas virtuais (Kali Linux como atacante e Metasploitable 2 como alvo) em uma rede isolada (Host-Only) no VirtualBox.
2.  **Executar Ataques Simulados**:
    *   Realizar um ataque de força bruta direto ao serviço FTP do Metasploitable 2.
    *   Automatizar tentativas de login em um formulário web do DVWA (Damn Vulnerable Web Application).
    *   Executar um ataque de "password spraying" no serviço SMB do Metasploitable 2, precedido por enumeração de usuários.
3.  **Documentar os Testes**: Criar registros detalhados dos comandos utilizados, das wordlists empregadas, dos resultados obtidos e das credenciais válidas descobertas.
4.  **Propor Mitigações**: Pesquisar e documentar estratégias eficazes para proteger cada um dos serviços testados contra esses tipos de ataques.

## Ferramentas Utilizadas

- **VirtualBox**: Software de virtualização para criar e gerenciar as máquinas virtuais.
- **Kali Linux**: Sistema operacional com ferramentas de pentest pré-instaladas, utilizado como máquina atacante.
- **Metasploitable 2**: Máquina virtual intencionalmente vulnerável, utilizada como alvo dos ataques.
- **DVWA (Damn Vulnerable Web Application)**: Aplicação web PHP/MySQL com vulnerabilidades, hospedada no Metasploitable.
- **Medusa**: Ferramenta de brute force paralela, rápida e modular, utilizada para automatizar os ataques.
- **Nmap**: Utilizado para reconhecimento de portas e serviços abertos no alvo.
- **rpcclient**: Ferramenta do Samba utilizada para enumeração de usuários no serviço SMB.

## Configuração do Ambiente

### Criação da Rede Host-Only

1.  No VirtualBox, acessar `Arquivo > Gerenciador de Rede do Host`.
2.  Criar uma nova rede `Host-Only` (ex: `vboxnet0`).
3.  Configurar o adaptador com um endereço IP estático (ex: `192.168.56.1` e máscara `255.255.255.0`), desabilitando o servidor DHCP para maior controle.

### Configuração das Máquinas Virtuais

1.  **Kali Linux**:
    *   Em `Configurações > Rede`, adaptador 1, selecionar `Adaptador apenas Host (Host-Only)` e escolher a rede criada (`vboxnet0`).
    *   Configurar um IP estático na interface de rede (ex: `192.168.56.10`).

2.  **Metasploitable 2**:
    *   Repetir o processo, conectando-a à mesma rede `Host-Only`.
    *   O Metasploitable 2 já vem com um IP DHCP, mas é recomendável configurá-lo como estático (ex: `192.168.56.20`) para facilitar os testes.

3.  **Teste de Conectividade**:
    *   A partir do Kali Linux, pingar o Metasploitable para garantir a comunicação:
      ```bash
      ping 192.168.56.20
      ```

## Execução dos Ataques

### Cenário 1: Força Bruta no Serviço FTP (Metasploitable 2)

**1. Reconhecimento:**
Primeiro, verificamos se o serviço FTP está ativo e qual sua versão.
```bash
nmap -sV -p 21 192.168.56.20
