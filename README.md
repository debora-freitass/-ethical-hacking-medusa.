# Ethical Hacking: estudo sobre força bruta e proteção de credenciais

> Projeto educacional de documentação para a formação da DIO. O material apresenta conceitos, metodologia, exemplos não executados e recomendações defensivas. **Nenhum ataque foi realizado e nenhum acesso foi obtido.**

## 1. Objetivo

Estudar como tentativas repetidas de autenticação podem comprometer serviços FTP, aplicações Web e compartilhamentos SMB quando existem senhas fracas, contas previsíveis ou controles insuficientes. O foco é compreender o risco e documentar formas de prevenção.

## 2. Escopo e responsabilidade

Este repositório é uma entrega **teórica e demonstrativa**. Não foram instaladas máquinas virtuais nem executados testes contra sistemas reais.

Qualquer validação prática futura deverá ocorrer exclusivamente em laboratório próprio, isolado e com autorização explícita. Não utilize listas de credenciais reais, contas de terceiros ou serviços expostos à Internet.

## 3. Conceitos fundamentais

- **Força bruta:** tentativa sistemática de combinações de credenciais até encontrar uma combinação válida.
- **Password spraying:** teste de poucas senhas comuns contra várias contas, buscando reduzir a chance de bloqueio por excesso de tentativas em uma única conta.
- **Wordlist:** arquivo de texto com valores de teste, como nomes de usuário ou senhas fictícias.
- **SMB (Server Message Block):** protocolo usado para compartilhamento de arquivos, impressoras e outros recursos em redes.
- **FTP (File Transfer Protocol):** protocolo tradicional de transferência de arquivos; FTP sem proteção criptográfica pode expor credenciais e dados.
- **DVWA:** aplicação Web deliberadamente vulnerável, criada para treinamento de segurança.
- **MFA:** autenticação multifator, que exige mais de uma evidência de identidade.
- **Falso positivo:** resultado interpretado como vulnerabilidade ou acesso válido sem evidência suficiente.

## 4. Ferramentas estudadas

| Ferramenta | Finalidade no laboratório |
|---|---|
| Kali Linux | Distribuição Linux com ferramentas de segurança |
| VirtualBox | Execução de máquinas virtuais isoladas |
| Metasploitable 2 | Sistema intencionalmente vulnerável para treinamento |
| Medusa | Ferramenta de auditoria de autenticação em serviços compatíveis |
| Nmap | Descoberta de hosts e identificação de serviços |
| smbclient | Cliente para interagir com compartilhamentos SMB |
| DVWA | Aplicação Web vulnerável para estudo controlado |

## 5. Arquitetura proposta para um laboratório

A topologia sugerida pela atividade contém duas máquinas virtuais:

```text
              Computador hospedeiro
                       |
                 VirtualBox
                       |
              Rede Host-only
                 /         \
                /           \
          Kali Linux    Metasploitable 2
          (auditoria)    (alvo de treino)
```

A rede Host-only permite a comunicação entre as VMs e o computador hospedeiro sem expor diretamente o laboratório à rede externa. A configuração deve ser conferida antes de qualquer prática.

**Observação:** DVWA pode ser instalada em um ambiente de laboratório separado, por exemplo em uma VM própria ou contêiner local. Ela não é automaticamente parte do Metasploitable 2 em todas as configurações.

## 6. Cenários estudados

### 6.1 FTP

**Risco:** contas com senhas fracas ou reutilizadas podem permitir acesso não autorizado. O FTP tradicional não protege o conteúdo da sessão por criptografia.

**Metodologia conceitual:**
1. Identificar, no laboratório autorizado, se o serviço FTP está ativo.
2. Verificar a configuração de autenticação e se há acesso anônimo habilitado.
3. Em um exercício controlado, avaliar a resistência das credenciais de teste.
4. Registrar apenas evidências fictícias ou sanitizadas.
5. Recomendar SFTP/FTPS, desativação de contas desnecessárias e monitoramento.

**Exemplo seguro de reconhecimento (não realiza força bruta):**

```bash
nmap -sV -p 21 <IP_DO_LABORATORIO>
```

O comando consulta o serviço na porta 21 e tenta identificar sua versão. Substitua o marcador somente pelo endereço da máquina de laboratório autorizada.

### 6.2 Formulário Web — DVWA

**Risco:** formulários de login sem limitação de tentativas, monitoramento ou proteção adequada podem ser alvo de automação.

**Metodologia conceitual:**
1. Configurar DVWA em ambiente local e manter o nível de segurança documentado.
2. Criar contas e senhas exclusivamente fictícias.
3. Observar como a aplicação responde a credenciais incorretas.
4. Verificar se existem atrasos, bloqueio progressivo, CAPTCHA ou alertas.
5. Registrar o comportamento sem testar sites públicos ou contas reais.

**Pontos de observação:** mensagens de erro, códigos HTTP, cookies de sessão, limitação de tentativas e registros de eventos. Uma mensagem genérica de erro, isoladamente, não prova que uma conta existe ou não existe.

### 6.3 SMB — password spraying

**Risco:** senhas comuns ou reutilizadas podem permitir acesso indevido a compartilhamentos e arquivos corporativos.

**Metodologia conceitual:**
1. Confirmar que o serviço SMB pertence ao laboratório autorizado.
2. Usar somente contas e senhas fictícias criadas para o exercício.
3. Estudar a diferença entre força bruta e password spraying.
4. Analisar alertas de autenticação, falhas repetidas e acessos bem-sucedidos.
5. Validar permissões de compartilhamento com uma conta de teste autorizada.

**Exemplo de consulta de compartilhamentos (sem tentativa de senha):**

```bash
smbclient -L //<IP_DO_LABORATORIO> -N
```

Esse exemplo tenta listar compartilhamentos usando sessão anônima. O resultado depende da configuração do servidor; falha ou sucesso não deve ser interpretado isoladamente como prova de vulnerabilidade.

## 7. Medusa: papel e cuidados

Medusa é uma ferramenta de auditoria que testa autenticação em serviços compatíveis. Em uma avaliação autorizada, o profissional define previamente o escopo, as contas de teste, os limites de tentativas e a janela de execução.

Este projeto **não executou o Medusa**. Para manter o material como documentação teórica, não há comando de ataque pronto nem lista de credenciais reais. A análise deve priorizar:
- autorização e escopo por escrito;
- contas sintéticas e senhas descartáveis;
- baixo volume de tentativas e janela controlada;
- interrupção imediata diante de impacto inesperado;
- armazenamento seguro e sanitização dos registros.

Para consultar a ajuda local da ferramenta, em uma instalação Kali:

```bash
medusa -h
```

Esse comando exibe a ajuda do programa; não inicia tentativas de autenticação.

## 8. Wordlists demonstrativas

Os arquivos em `wordlists/` contêm somente valores fictícios para ilustrar o formato de uma lista. Eles não representam usuários ou senhas reais e não foram utilizados em ataques.

- `usuarios-exemplo.txt`
- `senhas-exemplo.txt`

Evite publicar credenciais verdadeiras, mesmo que sejam de teste, caso possam ser reutilizadas em outros ambientes.

## 9. Como evitar interpretações incorretas (falsos positivos)

Um teste isolado pode produzir conclusões equivocadas. Para reduzir falsos positivos:

1. Confirme o endereço e o serviço antes de atribuir o resultado ao ativo correto.
2. Diferencie autenticação bem-sucedida de resposta genérica do serviço.
3. Não conclua que uma conta existe apenas por diferenças de mensagens sem validação.
4. Correlacione resultados com logs do servidor.
5. Repita a verificação de forma controlada e documente as condições.
6. Considere bloqueios, latência, regras de firewall e falhas temporárias.
7. Não registre como “acesso obtido” algo que não foi validado por evidência independente.

## 10. Medidas de mitigação

| Risco | Medida recomendada |
|---|---|
| Senhas fracas | Frases-senha longas, únicas e verificadas contra senhas comprometidas |
| Reutilização de senhas | Gerenciador de senhas e credenciais distintas por serviço |
| Tentativas automatizadas | Limitação de taxa, atrasos progressivos e detecção de anomalias |
| Password spraying | MFA resistente a phishing, monitoramento entre contas e alertas |
| FTP inseguro | Desativar FTP simples; preferir SFTP ou FTPS |
| SMB exposto | Restringir por firewall e segmentação; desabilitar SMBv1 |
| Privilégios excessivos | Menor privilégio e revisão periódica de permissões |
| Falta de visibilidade | Centralizar logs e criar alertas para falhas anormais |

O bloqueio de contas deve ser configurado com cuidado para não facilitar negação de serviço contra usuários legítimos. Prefira controles combinados, como limitação de taxa, detecção baseada em risco e MFA.

## 11. Evidências e resultados

Como o projeto é documental, não existem capturas de tela de execução nem resultados de autenticação. A pasta `images/` foi reservada para evidências futuras, caso sejam realizados testes autorizados.

| Cenário | Situação neste projeto |
|---|---|
| Reconhecimento FTP | Exemplo de comando documentado; não executado |
| Teste de formulário DVWA | Procedimento conceitual; não executado |
| Password spraying SMB | Conceito documentado; não executado |
| Validação com smbclient | Exemplo de consulta documentado; não executado |
| Medusa | Ferramenta estudada; não executada |

## 12. Conclusão

O estudo demonstra que ataques contra credenciais exploram principalmente senhas fracas, reutilização de credenciais e ausência de controles de autenticação. Ferramentas como Medusa ajudam profissionais autorizados a compreender e avaliar esses riscos, mas seu uso exige escopo definido e ambiente controlado.

A defesa não depende de uma única solução. MFA, senhas únicas, limitação de tentativas, segmentação de rede, atualização de serviços e monitoramento contínuo reduzem a possibilidade e o impacto de acessos indevidos.

## 13. Referências

- [Kali Linux — site oficial](https://www.kali.org/)
- [Medusa — documentação do projeto](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — documentação oficial](https://nmap.org/book/)
- [DVWA — repositório oficial](https://github.com/digininja/DVWA)
- [VirtualBox — downloads](https://www.virtualbox.org/wiki/Downloads)
- [GitHub — documentação](https://docs.github.com/pt)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)

---

**Autoria:** Débora  
**Formação:** Ciência da Computação  
**Tipo de entrega:** documentação teórica e demonstrativa  
**Status:** conteúdo preparado; sem execução prática de ataques.
