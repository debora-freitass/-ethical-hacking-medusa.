# Comandos e observações

Os comandos abaixo são exemplos de reconhecimento e consulta. Não executam ataques de força bruta.

## Verificar conectividade

```bash
ping -c 4 <IP_DO_LABORATORIO>
```

Verifica se há resposta ICMP do host de laboratório. A ausência de resposta não prova que o host está desligado: ICMP pode estar bloqueado.

## Identificar serviço FTP

```bash
nmap -sV -p 21 <IP_DO_LABORATORIO>
```

Consulta a porta TCP 21 e tenta identificar o serviço/versão.

## Consultar compartilhamentos SMB anonimamente

```bash
smbclient -L //<IP_DO_LABORATORIO> -N
```

Tenta listar compartilhamentos sem fornecer senha. O servidor pode negar essa operação por política.

## Consultar a ajuda do Medusa

```bash
medusa -h
```

Exibe as opções de ajuda. Não realiza autenticação.

## Cuidados ao registrar

- Substitua o marcador pelo IP de uma VM própria e autorizada.
- Não inclua senhas reais, tokens, cookies ou dados pessoais em prints.
- Não publique logs que revelem informações de terceiros.
- Diferencie claramente comandos apenas documentados de comandos efetivamente executados.
