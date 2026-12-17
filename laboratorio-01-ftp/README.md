# Laboratório 01 — Auditoria de Autenticação FTP

## Objetivo

Investigar serviços FTP disponíveis no Metasploitable 2, identificar suas versões e avaliar mecanismos de autenticação e possíveis falhas de configuração.

## Ambiente

- **Atacante:** Kali Linux.
- **Alvo:** Metasploitable 2.
- **IP:** `192.168.150.136`.

## 1. Reconhecimento

Durante a análise inicial com Nmap, foram identificados dois serviços FTP:

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 2121 | FTP | ProFTPD 1.3.1 |

## 2. Investigação dos serviços

Nesta etapa serão analisados:

- Identificação dos serviços e suas versões.
- Configurações de autenticação.
- Possibilidade de acesso anônimo.
- Permissões de acesso aos diretórios.
- Comportamento diante de autenticações inválidas.

## 3. Avaliação de autenticação

Será realizada uma avaliação controlada dos mecanismos de autenticação, utilizando ferramentas de auditoria disponíveis no Kali Linux.

**Ferramenta principal:** Medusa.

## 4. Resultados

*Etapa em andamento. Os resultados serão documentados após a execução dos testes.*

## 5. Mitigações

- Desabilitar acesso anônimo quando desnecessário.
- Utilizar autenticação segura.
- Restringir permissões de diretórios.
- Substituir serviços desatualizados.
- Monitorar tentativas de autenticação.
- Preferir SFTP ou FTPS conforme a necessidade.

## 6. Conclusão

A atividade busca compreender os riscos associados à exposição de serviços FTP e avaliar como configurações inadequadas de autenticação podem comprometer a segurança de uma infraestrutura.
