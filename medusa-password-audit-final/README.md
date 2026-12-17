# Projeto: Auditoria de Senhas com Medusa

## Sobre o projeto

Este projeto foi desenvolvido como uma atividade prática de estudo na área de segurança da informação. A ideia foi montar um laboratório com máquinas virtuais e conhecer algumas ferramentas utilizadas em testes de segurança, principalmente para analisar serviços de rede e verificar a segurança de autenticação.

Durante a atividade utilizei o Kali Linux como máquina de análise e o Metasploitable 2 como alvo de laboratório. Também utilizei o DVWA para praticar com um formulário de login web.

> **Aviso:** todos os testes deste projeto foram planejados para um ambiente virtual próprio e isolado. Não utilize essas técnicas em sistemas ou redes de terceiros sem autorização.

## 1. Objetivo

O objetivo foi praticar:
- identificação de máquinas e serviços disponíveis na rede;
- reconhecimento de versões de serviços com Nmap;
- uso do Medusa em testes controlados de autenticação;
- enumeração de informações SMB;
- registro dos comandos, resultados e evidências;
- identificação de riscos e possíveis formas de prevenção.

## 2. Ambiente utilizado

| Componente | Utilização |
|---|---|
| Kali Linux | Máquina utilizada para executar as ferramentas |
| Metasploitable 2 | Máquina vulnerável utilizada como alvo de laboratório |
| DVWA | Aplicação web para prática de segurança |
| VirtualBox | Virtualização das máquinas |
| Rede Host-Only | Comunicação isolada entre as máquinas virtuais |
| Nmap | Reconhecimento de portas e serviços |
| Medusa | Testes controlados de autenticação |
| enum4linux | Enumeração de informações SMB |
| smbclient | Consulta de compartilhamentos SMB |

**Endereço do Metasploitable 2 utilizado:** `192.168.56.3`

**Endereço do DVWA:** `http://192.168.56.3/dvwa/login.php`

## 3. Reconhecimento da rede

Primeiro foi necessário identificar o alvo e verificar quais serviços estavam disponíveis. Para isso, utilizei o Nmap:

```bash
nmap -sV -n -p 21,22,80,139,445 192.168.56.0/24
```

O parâmetro `-sV` tenta identificar a versão dos serviços, `-n` evita a resolução de nomes DNS e `-p` define as portas que seriam verificadas.

Na varredura da rede do laboratório, o host `192.168.56.3` foi identificado com os seguintes serviços:

| Porta | Serviço identificado |
|---|---|
| 21/tcp | FTP — vsftpd 2.3.4 |
| 22/tcp | SSH — OpenSSH 4.7p1 |
| 80/tcp | HTTP — Apache 2.2.8 |
| 139/tcp | NetBIOS/Samba |
| 445/tcp | SMB/Samba |

Essas informações ajudaram a escolher os serviços que seriam observados nas próximas etapas.

**Evidência:** inserir a captura do resultado do Nmap em `evidencias/01-nmap.png`.

## 4. Teste de autenticação FTP

Depois do reconhecimento, utilizei o módulo FTP do Medusa com pequenas listas de usuários e senhas criadas para o laboratório.

Comando utilizado:

```bash
medusa -h 192.168.56.3 -U users.txt -P pass.txt -M ftp -t 6
```

As listas foram criadas com os seguintes comandos:

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt
```

O objetivo foi observar como o serviço FTP responde às tentativas de autenticação. O resultado precisa ser conferido na saída do próprio Medusa.

**Resultado observado:** [ESCREVA AQUI O QUE APARECEU NO TERMINAL. Se não encontrou credenciais, informe isso.]

**Evidência:** inserir a captura do terminal em `evidencias/02-medusa-ftp.png`.

## 5. Teste no formulário web DVWA

Também foi preparado um teste para o formulário de login do DVWA, acessado pelo endereço:

`http://192.168.56.3/dvwa/login.php`

A intenção era entender como uma ferramenta de auditoria pode testar combinações de credenciais em uma aplicação web. No histórico de comandos, a tentativa foi feita com o módulo HTTP do Medusa, mas a linha registrada ficou com parâmetros e barras invertidas que precisam ser conferidos com a ajuda da versão instalada.

Por esse motivo, não estou considerando esse teste como concluído apenas porque o comando foi digitado. Antes de registrar um resultado, é necessário confirmar que o módulo reconheceu corretamente a página, os campos do formulário e a mensagem de falha.

**Comando/ajuste validado:** [COLE AQUI O COMANDO FINAL QUE FUNCIONOU, OU INFORME QUE NÃO FOI POSSÍVEL VALIDAR.]

**Resultado observado:** [DESCREVA A SAÍDA REAL.]

**Evidência:** inserir a captura em `evidencias/03-medusa-dvwa.png`.

## 6. Teste de autenticação SMB

Para o serviço SMB, preparei uma lista de usuários e outra de senhas:

```bash
echo -e 'user\nmsfadmin\nservice' > smb_users.txt
echo -e 'password\n123456\nWelcome123\nmsfadmin' > senhas_spray.txt
```

O comando registrado para o teste foi:

```bash
medusa -h 192.168.56.3 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Esse procedimento foi utilizado para observar a resposta do serviço SMB às tentativas de autenticação. Como foram utilizadas várias senhas para vários usuários, descrevo esta etapa como um teste de combinações de credenciais SMB, e não como password spraying estrito.

**Resultado observado:** [PREENCHA COM A SAÍDA REAL DO MEDUSA.]

**Evidência:** inserir a captura em `evidencias/04-medusa-smb.png`.

## 7. Enumeração SMB

Além do teste de autenticação, utilizei o enum4linux para consultar informações disponibilizadas pelo serviço SMB:

```bash
enum4linux -a 192.168.56.3 | tee enum4_output.txt
```

Para consultar o arquivo salvo:

```bash
less enum4_output.txt
```

Também utilizei o smbclient para listar os compartilhamentos:

```bash
smbclient -L //192.168.56.3 -U msfadmin
```

A enumeração ajuda a entender quais informações um serviço pode disponibilizar na rede. O que foi possível obter depende das permissões e da configuração do serviço.

**Resultado observado:** [RESUMA AQUI O QUE O enum4linux E O smbclient MOSTRARAM.]

**Evidências:** inserir as capturas em `evidencias/05-enum4linux.png` e `evidencias/06-smbclient.png`.

## 8. O que aprendi

Com a atividade consegui praticar a configuração de uma rede isolada no VirtualBox, identificar serviços com o Nmap e conhecer melhor o funcionamento do Medusa em testes de autenticação. Também pude observar a importância da enumeração SMB e de registrar os resultados de cada etapa.

Uma parte importante do exercício foi perceber que não basta executar um comando: é necessário entender os parâmetros, conferir a resposta da ferramenta e guardar evidências para conseguir explicar o que foi feito.

## 9. Recomendações de segurança

Com base nos riscos estudados durante a atividade, algumas medidas importantes são:
- utilizar senhas fortes e diferentes para cada serviço;
- habilitar autenticação multifator quando disponível;
- limitar e monitorar tentativas repetidas de login;
- revisar contas e permissões, removendo acessos que não são mais necessários;
- restringir o acesso a serviços como FTP e SMB por meio de firewall e segmentação de rede;
- desativar serviços que não são utilizados;
- manter sistemas e serviços atualizados;
- acompanhar logs de autenticação para identificar comportamentos suspeitos.

## 10. Conclusão

O projeto foi uma oportunidade de colocar em prática alguns conceitos de segurança da informação em um ambiente controlado. A atividade ajudou a entender melhor o reconhecimento de serviços, os testes de autenticação e a enumeração de informações de rede.

Também ficou claro que os resultados precisam ser analisados com cuidado. Uma ferramenta pode apresentar falhas de configuração ou parâmetros incorretos, então é importante validar cada etapa antes de tirar uma conclusão.

---

**Observação para finalizar a entrega:** substitua somente os trechos entre colchetes pelos resultados reais dos seus testes e adicione as capturas de tela indicadas. Não é necessário inventar resultados.
