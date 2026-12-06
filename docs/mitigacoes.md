# Recomendações de mitigação

## Identidade e credenciais
- Exigir senhas longas, únicas e não reutilizadas.
- Incentivar gerenciadores de senhas.
- Implementar MFA, preferencialmente métodos resistentes a phishing.
- Remover contas inativas e revisar contas privilegiadas.

## Proteção contra automação
- Aplicar limitação de taxa e atrasos progressivos.
- Detectar tentativas distribuídas contra várias contas.
- Alertar sobre falhas incomuns, origem e horário atípicos.
- Evitar depender apenas de bloqueio rígido de conta, que pode ser abusado para causar indisponibilidade.

## Serviços e rede
- Desativar serviços e protocolos desnecessários.
- Preferir SFTP/FTPS a FTP sem criptografia.
- Desabilitar SMBv1 e restringir SMB às redes e hosts necessários.
- Aplicar firewall, segmentação e menor privilégio.

## Monitoramento e resposta
- Centralizar logs de autenticação.
- Correlacionar falhas, sucessos e alterações de privilégios.
- Criar procedimento de resposta para suspeita de comprometimento.
- Após incidente, redefinir credenciais afetadas, revogar sessões e investigar a origem.
