# Auditoria controlada de autenticação com Kali Linux e Medusa

Projeto de estudo da atividade **“Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux”**, da DIO. O objetivo é documentar, em laboratório local e autorizado, como tentativas repetidas de autenticação podem expor serviços mal configurados e quais controles ajudam a reduzir esse risco.

> **Escopo:** execute qualquer teste somente contra máquinas virtuais próprias, em uma rede isolada. Não use estes procedimentos contra sistemas, contas ou redes de terceiros.

## Ambiente

| Componente | Versão/configuração usada |
| --- | --- |
| Kali Linux | Imagem VirtualBox Kali Linux 2026.3 |
| Metasploitable 2 | Metasploitable 2 |
| Hipervisor | Oracle VirtualBox 6.1.50 |
| Rede das VMs | Host-only (`vboxnet0`) |
| IP do Kali no laboratório | `192.168.56.101` |
| IP do alvo no laboratório | `192.168.56.102` |

Antes dos testes, confirme que Kali e Metasploitable estão na mesma rede isolada e que o alvo é a VM vulnerável. Não use modo bridge para expor o alvo à rede doméstica ou à Internet.

## Preparação

1. Inicie as VMs e registre as versões e o tipo de rede.
2. Identifique o endereço IP da VM vulnerável dentro do laboratório.
3. Confirme conectividade e quais serviços estão ativos, sem sair do escopo autorizado.
4. Use listas pequenas, criadas para este exercício, e credenciais de teste. Não inclua senhas reais ou dados pessoais neste repositório.

### Wordlists de laboratório

Foram criadas no Kali, em `/home/kali/desafio-dio`, duas listas pequenas para os testes controlados. Cópias dos arquivos estão incluídas neste repositório em `wordlists/`.

Comandos executados:

```bash
printf 'incorreta\npassword\nmsfadmin\n' > senhas-lab.txt
printf 'msfadmin\nadmin\n' > usuarios-lab.txt
```

Conteúdo de `wordlists/senhas-lab.txt`:

```text
incorreta
password
msfadmin
```

Conteúdo de `wordlists/usuarios-lab.txt`:

```text
msfadmin
admin
```

O scan focado de SMB, incluindo as portas TCP `139` e `445`, está registrado junto à saída do enum4linux em `evidencias/enumeracao-smb.txt`. Use somente listas pequenas e sintéticas, sem credenciais reais ou dados pessoais.

Estrutura dos arquivos de apoio:

```text
wordlists/
  usuarios-lab.txt
  senhas-lab.txt
evidencias/
  enumeracao-smb.txt
  ftp-login-manual.txt
  hydra-dvwa.txt
  medusa-ftp.txt
  medusa-smb-spray.txt
images/
  dvwa-home-logado.png
  ftp-login-manual.png
  hydra-dvwa.png
  medusa-smb-spray.png
```

## Cenários e resultados

Registre apenas o que você executou e observou. Remova ou anonimize informações sensíveis das capturas antes de publicá-las.

### FTP

- Serviço/alvo dentro do laboratório: FTP em `192.168.56.102` (Metasploitable 2)
- Ferramenta e comando usados: Medusa 2.3 com as listas pequenas do laboratório; `medusa -h 192.168.56.102 -U usuarios-lab.txt -P senhas-lab.txt -M ftp -t 1 -f`
- Resultado observado: a Medusa reportou `ACCOUNT FOUND` para o usuário `msfadmin` e a senha de laboratório `msfadmin` (`[SUCCESS]`). Em seguida, o login foi validado manualmente pelo cliente FTP: o servidor respondeu `230 Login successful`, `pwd` mostrou `/home/msfadmin` e `ls` listou o diretório `vulnerable`.
- Evidências: [`evidencias/medusa-ftp.txt`](evidencias/medusa-ftp.txt) e [`images/ftp-login-manual.png`](images/ftp-login-manual.png)

### Formulário web (DVWA)

- URL/IP local da aplicação: `http://192.168.56.102/dvwa/login.php`
- Ferramenta/procedimento: Hydra 9.7 com `http-post-form`, listas pequenas do laboratório e uma tentativa de controle inválida (`teste`/`teste`) antes da lista.
- Resultado observado: a tentativa de controle não encontrou credencial válida; na execução das listas, Hydra reportou `admin` / `password` como par válido. A tela do DVWA informa essas credenciais padrão, e a captura da aplicação mostra uma sessão autenticada como `admin`.
- Observação: Medusa 2.3 `web-form.mod` parou no HTTP 302 do `login.php`; as execuções anteriores que marcaram combinações como `[SUCCESS]` após opções inválidas ou cookie-placeholder foram descartadas como falsos positivos.
- Evidências: [`evidencias/hydra-dvwa.txt`](evidencias/hydra-dvwa.txt), [terminal com resultado Hydra](images/hydra-dvwa.png) e [DVWA autenticado como admin](images/dvwa-home-logado.png)

### SMB: enumeração e password spraying

- Alvo: `192.168.56.102` (Metasploitable 2); Nmap encontrou Samba nas portas TCP `139` e `445`.
- Enumeração: `enum4linux -U -r 192.168.56.102`; sessão anônima aceita e usuários enumerados, incluindo `msfadmin` e `user`.
- Password spraying: Medusa 2.3, módulo `smbnt`, uma senha (`msfadmin`) aplicada aos usuários de `usuarios-lab.txt` (`msfadmin` e `admin`), com uma thread.
- Resultado observado: Medusa encontrou `msfadmin` / `msfadmin` e informou `SUCCESS (ADMIN$ - Access Allowed)`. O usuário `msfadmin` também apareceu na enumeração SMB. A lista usada foi a lista geral do laboratório, não uma lista SMB separada.
- Evidências: [`evidencias/enumeracao-smb.txt`](evidencias/enumeracao-smb.txt), [`evidencias/medusa-smb-spray.txt`](evidencias/medusa-smb-spray.txt) e [captura do resultado](images/medusa-smb-spray.png)

## Análise

Os resultados mostram que credenciais fracas e reutilizadas podem expor serviços diferentes no mesmo host: `msfadmin` / `msfadmin` foi aceito no FTP e no SMB, enquanto o formulário DVWA aceitou `admin` / `password`. A enumeração SMB revelou nomes de contas antes do password spraying, reduzindo o espaço de tentativa. Os testes foram restritos ao Metasploitable 2 em rede host-only. O teste HTTP com Medusa não foi considerado válido porque o módulo parou no redirecionamento `302`; o teste do formulário foi concluído com Hydra após calibrar a mensagem de falha com uma tentativa inválida.

## Recomendações de mitigação

- Use senhas longas, exclusivas e armazenadas em gerenciador de senhas.
- Aplique limitação progressiva de tentativas, bloqueio temporário e monitoramento de falhas de autenticação.
- Prefira MFA quando disponível e desative contas/serviços que não são necessários.
- Restrinja serviços por firewall e mantenha sistemas e aplicações atualizados.
- Revise logs e alerte sobre padrões de tentativa distribuída ou password spraying.

## Aprendizados

As listas pequenas facilitaram a revisão dos resultados. A resposta `302` do DVWA exigiu escolher uma ferramenta e uma condição de falha compatíveis com o fluxo do formulário; uma tentativa inválida de controle ajudou a evitar falsos positivos. No SMB, a enumeração de usuários orientou o password spraying com uma senha por rodada. Em um ambiente real, aplicaria autorização formal, contas de teste, limitação de tentativas e monitoramento, além de evitar reutilização de senhas.

## Estrutura do repositório

```text
.
├── README.md
├── wordlists/
│   ├── usuarios-lab.txt
│   └── senhas-lab.txt
├── evidencias/    # resultados de comandos
└── images/        # capturas limpas e sem dados sensíveis, se usadas
```

## Referências

- [Atividade DIO: Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux](https://web.dio.me/lab/criando-um-ataque-de-brute-force-de-senhas-com-medusa-e-kali-linux)
- [Medusa — documentação](https://foofus.net/jmk/medusa/medusa.html)
- [Kali Linux — site oficial](https://www.kali.org/)
- [DVWA — site oficial](https://dvwa.co.uk/)

