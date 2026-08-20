# Acesso remoto ao servidor do LGBio pelo VS Code + configuração do GitHub

!!! info "Sobre este tutorial"
    Este guia foi escrito para o servidor do **Laboratório de Genética &
    Biodiversidade (LGBio/UFG)**, utilizado por membros do LBB em
    colaboração. Os dados de conexão (endereço, porta, caminhos de
    diretório) são específicos daquele servidor — mas o procedimento
    (chaves SSH, Remote-SSH no VS Code, encaminhamento de agente para o
    GitHub) se aplica a qualquer servidor Linux.

**Laboratório de Genética & Biodiversidade (LGBio) — Universidade Federal de Goiás**

Público: alunos com conta no servidor (home no NAS, em `/media/lgbio-nas1/`).
Tempo estimado: 30–40 min na primeira vez. Depois, conectar é um clique.

---

## O que você vai ter no final

1. VS Code na sua máquina abrindo pastas **que ficam no servidor**, com terminal integrado rodando lá.
2. Login sem digitar senha (chave SSH).
3. `git push` e `git pull` funcionando de dentro do servidor, autenticando na sua conta do GitHub.

Entenda a arquitetura antes de começar, porque é a fonte de 90% da confusão:

```
    SUA MÁQUINA                        SERVIDOR LGBio                    GITHUB
  ┌──────────────┐                  ┌──────────────────┐            ┌──────────┐
  │   VS Code    │──── SSH ────────▶│  vscode-server   │            │  repos   │
  │              │   chave nº 1     │  git, python,    │            │          │
  │  ssh-agent   │                  │  seus dados      │            │          │
  │  ┌────────┐  │                  │        │         │            │          │
  │  │chave 2 │··│···· encaminhada ·│········▼········ │ ····SSH···▶│          │
  │  └────────┘  │   (agent fwd)    │  git push/pull   │  chave nº 2│          │
  └──────────────┘                  └──────────────────┘            └──────────┘
```

**As duas chaves ficam na sua máquina.** Nenhuma chave privada é gravada no servidor:

| | Chave nº 1 | Chave nº 2 |
| --- | --- | --- |
| Criada onde? | Na sua máquina | Na sua máquina |
| Autentica você em | Servidor LGBio | GitHub |
| A parte **pública** vai para | `~/.ssh/authorized_keys` no servidor | Configurações da sua conta GitHub |
| A parte **privada** | nunca sai da sua máquina | nunca sai da sua máquina |

> **Por que a chave do GitHub não fica no servidor?** Porque no LGBio ela simplesmente **não funcionaria** lá. Os *homes* em `/media/lgbio-nas1/` são montagens de rede (CIFS/SMB) configuradas com permissão fixa `0755` em todo arquivo. O OpenSSH **recusa** chave privada legível por outros: `Permissions 0755 are too open. This private key will be ignored.` Verificamos e **todas** as chaves privadas hoje existentes nos *homes* do NAS estão em `0755` — ou seja, inutilizáveis. O encaminhamento de agente resolve isso de forma definitiva, e como efeito colateral é mais seguro: sua chave nunca toca o disco de um servidor compartilhado.

---

## Parte 0 — Antes de começar

Você precisa ter em mãos:

- **Seu login no servidor** e a **senha inicial**, fornecidos pelo responsável do laboratório.
- Uma conta no GitHub ([github.com/signup](https://github.com/signup) se ainda não tiver).

Dados de conexão:

| Item | Valor |
| --- | --- |
| Endereço | `lg.bio.br` |
| Porta SSH | `53846` (não é a 22!) |
| Usuário | seu login (ex.: `maria.silva`) |

> **Atenção ao formato do login.** O servidor tem dois conjuntos históricos de contas para as mesmas pessoas: um com ponto (`maria.silva`) e um sem separador (`mariasilva`). São contas **diferentes**, com *homes* diferentes. As contas com *home* no NAS são as **com ponto**. Use exatamente o login que te passaram — se errar, você loga numa conta vazia e acha que perdeu seus arquivos.

> **Não tente adivinhar o caminho do seu *home*.** O nome da pasta no NAS **não** segue o login de forma consistente: de 106 contas, 42 divergem (`amanda.melo` tem *home* em `amandamelo`; já `luiz.baptista` tem em `luiz.baptista`). Ao logar você já cai no lugar certo. Para descobrir o caminho, rode no servidor:
>
> ```bash
> echo $HOME
> ```
>
> Nos exemplos deste tutorial escrevemos `/media/lgbio-nas1/mariasilva` — troque pelo que **esse comando** devolver, não pelo que você imagina que seja.

---

## Parte 1 — Instalar o VS Code e a extensão Remote-SSH (na sua máquina)

### 1.1 Instalar o VS Code

Baixe em [code.visualstudio.com/download](https://code.visualstudio.com/download) e instale normalmente.

- **Windows:** no instalador, marque a opção *"Add to PATH"*.
- **macOS:** arraste para a pasta Aplicativos.
- **Linux (Ubuntu/Debian):** baixe o `.deb` e instale com `sudo apt install ./code_*.deb`.

### 1.2 Conferir se você tem um cliente SSH

Abra um terminal — **PowerShell** no Windows, **Terminal** no macOS/Linux — e rode:

```bash
ssh -V
```

Deve aparecer algo como `OpenSSH_9.x`. Se der "comando não encontrado":

- **Windows 10/11:** Configurações → Sistema → Recursos opcionais → Adicionar recurso → *Cliente OpenSSH*.
- **Linux:** `sudo apt install openssh-client`
- **macOS:** já vem instalado; confirme que você está no Terminal.

> Não use PuTTY. A extensão Remote-SSH do VS Code não funciona com ele.

### 1.3 Instalar a extensão Remote-SSH

No VS Code: ícone de **Extensões** (`Ctrl+Shift+X` / `Cmd+Shift+X`), busque **Remote - SSH** e instale a da Microsoft (identificador `ms-vscode-remote.remote-ssh`).

---

## Parte 2 — Chave nº 1: sua máquina → servidor

### 2.1 Gerar o par de chaves

No terminal da **sua máquina** (não no servidor):

```bash
ssh-keygen -t ed25519 -C "seunome@lgbio" -f ~/.ssh/id_lgbio
```

No Windows, se o `~` der erro de caminho, use:

```powershell
ssh-keygen -t ed25519 -C "seunome@lgbio" -f $env:USERPROFILE\.ssh\id_lgbio
```

Duas perguntas vão aparecer:

- **`Enter passphrase`** — digite uma senha para proteger a chave. **Coloque.** Se seu notebook for roubado, a chave sozinha não dá acesso ao servidor. Você não vai digitar isso toda hora (ver 2.2).
- **`Enter same passphrase again`** — repita.

Resultado: dois arquivos.

| Arquivo | O que é | Pode compartilhar? |
| --- | --- | --- |
| `~/.ssh/id_lgbio` | chave **privada** | **NUNCA.** Não manda no WhatsApp, não commita, não copia para o servidor. |
| `~/.ssh/id_lgbio.pub` | chave **pública** | Sim, é feita para ser distribuída. |

### 2.2 Ligar o ssh-agent

O agente guarda suas chaves destravadas na memória. Ele é **obrigatório** neste tutorial — é o que vai levar sua chave do GitHub até o servidor na Parte 4.

**Windows** (PowerShell como Administrador, uma única vez):

```powershell
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

Depois, no PowerShell normal:

```powershell
ssh-add $env:USERPROFILE\.ssh\id_lgbio
```

**macOS:**

```bash
ssh-add --apple-use-keychain ~/.ssh/id_lgbio
```

**Linux:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_lgbio
```

Confira o que está carregado:

```bash
ssh-add -l
```

### 2.3 Criar o arquivo de configuração SSH

É o que faz o VS Code enxergar o servidor por um apelido curto. Edite (ou crie):

- **Windows:** `C:\Users\SEU_USUARIO\.ssh\config`
- **macOS/Linux:** `~/.ssh/config`

Pelo VS Code: `Ctrl+Shift+P` / `Cmd+Shift+P` → `Remote-SSH: Open SSH Configuration File` → escolha o arquivo na sua pasta de usuário.

Cole o bloco abaixo, **trocando `maria.silva` pelo seu login**:

```sshconfig
Host lgbio
    HostName lg.bio.br
    Port 53846
    User maria.silva
    IdentityFile ~/.ssh/id_lgbio
    IdentitiesOnly yes
    ForwardAgent yes
    ServerAliveInterval 60
    ServerAliveCountMax 5
```

O que cada linha faz:

- `Host lgbio` — o apelido. A partir daqui, `ssh lgbio` basta.
- `IdentitiesOnly yes` — força usar *só* essa chave. Sem isso o SSH oferece todas as chaves que encontrar, e como o servidor tem **fail2ban** (ver 2.5), isso pode te bloquear.
- `ForwardAgent yes` — **a linha decisiva.** Encaminha seu agente para o servidor, permitindo que o `git` de lá use a chave do GitHub que está aqui. Sem ela, a Parte 4 não funciona.
- `ServerAliveInterval 60` — manda um sinal por minuto para a conexão não cair. Essencial no VS Code, que mantém sessões abertas por horas.

No Windows, se `~` der problema, use o caminho completo: `IdentityFile C:\Users\SEU_USUARIO\.ssh\id_lgbio`.

> **Sobre o `ForwardAgent`:** enquanto você está conectado, o `root` do servidor tem, tecnicamente, como usar seu agente. É um servidor de laboratório administrado por gente conhecida, e o risco é bem menor que o de deixar uma chave privada permanentemente gravada num disco compartilhado. Mas você deve saber disso. Se preferir não encaminhar, veja a alternativa em 4.6.

### 2.4 Enviar sua chave pública para o servidor

Única vez em que você usa a senha da conta.

**macOS/Linux:**

```bash
ssh-copy-id -i ~/.ssh/id_lgbio.pub -p 53846 maria.silva@lg.bio.br
```

**Windows** — não existe `ssh-copy-id`. Rode no PowerShell (uma linha só):

```powershell
type $env:USERPROFILE\.ssh\id_lgbio.pub | ssh -p 53846 maria.silva@lg.bio.br "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Vai pedir a **senha da sua conta no servidor**. Digite — não aparece nada na tela enquanto você digita, é normal.

> **Não se assuste se as permissões continuarem `755`.** No NAS elas são fixas e o `chmod` não muda nada de forma permanente. Para o `authorized_keys` isso **não impede o login**: o `sshd` é rigoroso com chave *privada*, não com a pública. É exatamente por isso que a chave do GitHub não pode morar aqui.

### 2.5 Testar o login sem senha

```bash
ssh lgbio
```

Na primeira vez aparece um aviso sobre a autenticidade do host e um *fingerprint*. Digite `yes`. Deu certo se você entrar **sem digitar senha**:

```
maria.silva@lgbio-ProLiant-DL580-Gen10:/media/lgbio-nas1/mariasilva$
```

Confirme que o agente chegou junto:

```bash
ssh-add -l
```

Se listar sua chave, o encaminhamento está funcionando. Se disser "Could not open a connection to your authentication agent", revise `ForwardAgent yes` no `~/.ssh/config` e o passo 2.2.

Digite `exit` para sair.

> **Cuidado com tentativas erradas.** O servidor roda `fail2ban`: **5 falhas de autenticação em 10 minutos bloqueiam seu IP por 10 minutos.** Como o VS Code abre várias conexões SSH ao mesmo tempo, uma configuração errada gasta esse orçamento rápido. Se começar a levar "Connection refused" ou timeout depois de errar a senha algumas vezes, **espere 10 minutos**. Insistir só aumenta o bloqueio.

---

## Parte 3 — Conectar pelo VS Code

1. `Ctrl+Shift+P` / `Cmd+Shift+P` → **`Remote-SSH: Connect to Host...`**
2. Escolha **`lgbio`** (aparece porque você criou o `~/.ssh/config`).
3. Abre uma janela nova. Na primeira vez o VS Code instala o *vscode-server* no seu *home* — 1 a 3 minutos, com progresso na barra de status. Depois é quase instantâneo.
4. Terminado, o canto **inferior esquerdo** mostra `SSH: lgbio`. É seu indicador de que você está no servidor.
5. **File → Open Folder** e escolha sua pasta de trabalho. Descubra o caminho com `echo $HOME` — algo como `/media/lgbio-nas1/mariasilva/meuprojeto`.
6. **Terminal → New Terminal** (`Ctrl+` `` ` ``). Esse terminal roda **no servidor**, com os 144 núcleos disponíveis.

Onde o terminal está rodando? Digite `hostname`. Se responder `lgbio-ProLiant-DL580-Gen10`, é o servidor.

### 3.1 Extensões: local vs. remoto

Ao conectar, o VS Code separa as extensões em dois grupos — isso confunde todo mundo no começo:

- Temas, atalhos, aparência → ficam **locais**, funcionam automaticamente.
- Python, Jupyter, R, linters → precisam ser instaladas **no servidor**. No painel de Extensões, clique em **"Install in SSH: lgbio"**.

Instale no lado remoto pelo menos:

- **Python** (`ms-python.python`) — interpretador, debug, seleção de ambiente conda
- **Jupyter** (`ms-toolsai.jupyter`) — notebooks rodando no servidor
- **R** (`REditorSupport.r`) — se você usa R

### 3.2 Espaço em disco e desempenho do NAS

Duas coisas específicas do nosso ambiente:

**Espaço.** O `vscode-server` mais extensões ocupam de **200 MB a mais de 2 GB** no seu *home*. O volume do NAS está com **97% de uso** (3,5 TB livres de 102 TB). Confira o seu consumo:

```bash
df -h ~
du -sh ~/.vscode-server
```

Para limpar versões antigas acumuladas (seguro — o VS Code rebaixa o que precisar na próxima conexão):

```bash
# desconecte o VS Code primeiro, e então, por SSH normal:
rm -rf ~/.vscode-server
```

**Desempenho.** Seu *home* é um sistema de arquivos de rede, montado com blocos pequenos (`rsize=8192`). Operações com muitos arquivos pequenos — `conda install`, `git status` em repositório grande, indexação do Python — ficam bem mais lentas que em disco local. Isso é do NAS, não do VS Code. Se uma análise gera milhares de arquivos intermediários, converse com o responsável sobre usar um diretório de trabalho em disco local e manter no *home* apenas código e resultados finais.

---

## Parte 4 — Chave nº 2: acesso ao GitHub

Nesta parte você cria a chave **na sua máquina** e ela é usada no servidor através do encaminhamento de agente. Nada de chave privada no NAS.

### 4.1 Gerar a chave do GitHub (na SUA máquina)

Abra um terminal **local** — não o terminal do VS Code remoto:

```bash
ssh-keygen -t ed25519 -C "seuemail@exemplo.com" -f ~/.ssh/id_github
```

Coloque uma passphrase. Depois carregue no agente:

**Windows:**
```powershell
ssh-add $env:USERPROFILE\.ssh\id_github
```

**macOS:**
```bash
ssh-add --apple-use-keychain ~/.ssh/id_github
```

**Linux:**
```bash
ssh-add ~/.ssh/id_github
```

Confira que as **duas** chaves estão carregadas:

```bash
ssh-add -l
```

Devem aparecer duas linhas: a `id_lgbio` e a `id_github`.

### 4.2 Copiar a chave pública

Ainda na sua máquina:

```bash
# macOS/Linux
cat ~/.ssh/id_github.pub

# Windows
type $env:USERPROFILE\.ssh\id_github.pub
```

Copie a linha inteira, do `ssh-ed25519` até o comentário final:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... seuemail@exemplo.com
```

> Confira que você copiou o arquivo com `.pub`. Se a saída começar com `-----BEGIN OPENSSH PRIVATE KEY-----`, você pegou a chave **privada** — pare, não cole isso em lugar nenhum, e rode o comando de novo com o `.pub`.

### 4.3 Cadastrar no GitHub

1. Acesse [github.com/settings/keys](https://github.com/settings/keys), logado.
2. **New SSH key**.
3. **Title:** algo que identifique a origem, ex. `Notebook Maria — LGBio`. Isso importa: um dia você vai querer saber qual chave revogar.
4. **Key type:** `Authentication Key`.
5. **Key:** cole a linha do passo 4.2.
6. **Add SSH key** (o GitHub pede sua senha).

### 4.4 Dizer ao git quem você é (no servidor)

Agora sim, no terminal do VS Code **remoto**. Sem isso o git recusa criar commits:

```bash
git config --global user.name "Maria Silva"
git config --global user.email "maria@exemplo.com"
```

Use **o mesmo e-mail cadastrado no GitHub** — é assim que seus commits são vinculados ao seu perfil.

O git do servidor é a versão 2.25.1, que sempre cria repositório novo com o branch chamado `master`. Como o GitHub usa `main`, deixe isto configurado para lembrar:

```bash
git config --global init.defaultBranch main
```

> Essa configuração é **ignorada** pelo git 2.25.1 — ela só passa a valer se o servidor for atualizado. Até lá, você precisa renomear o branch manualmente (ver 5.2). Deixamos configurado para não ter que mudar nada quando a atualização acontecer.

Confira tudo:

```bash
git config --global --list
```

### 4.5 Testar, no servidor

No terminal remoto do VS Code:

```bash
ssh -T git@github.com
```

Na primeira vez ele pergunta sobre o *fingerprint* do `github.com`. Antes de aceitar, compare com a lista oficial em [docs.github.com — SSH key fingerprints](https://docs.github.com/authentication/keeping-your-account-secure/githubs-ssh-key-fingerprints). Se bater, digite `yes`.

Resposta esperada:

```
Hi mariasilva! You've successfully authenticated, but GitHub does not provide shell access.
```

Isso é **sucesso** — o GitHub não dá shell, ele só confirmou sua identidade. Repare no detalhe: você está **no servidor**, usando uma chave que está **na sua máquina**. É o encaminhamento de agente funcionando.

Se aparecer `Permission denied (publickey)`, vá para a seção 6.4.

### 4.6 Alternativa: se você não pode usar encaminhamento de agente

Se por algum motivo o encaminhamento não for viável, a opção é o **HTTPS com token**, e não gravar chave no NAS:

1. Gere um *Fine-grained personal access token* em [github.com/settings/tokens](https://github.com/settings/tokens), com escopo apenas nos repositórios que você precisa e permissão de *Contents: Read and write*.
2. No servidor, use URL HTTPS: `git clone https://github.com/mariasilva/projeto.git`
3. Quando o git pedir senha, cole o token.

Para não digitar o token a cada operação, você pode guardá-lo em cache temporário (uma hora):

```bash
git config --global credential.helper 'cache --timeout=3600'
```

> **Não use `credential.helper store`** no servidor: ele grava o token em texto puro em `~/.git-credentials`, e no NAS esse arquivo fica com permissão `0755` — legível por outros usuários. O `cache` mantém em memória e é a escolha correta aqui.

### 4.7 Se a rede bloquear a porta 22

Algumas redes bloqueiam SSH na porta 22. O GitHub oferece a 443 como alternativa (testada e funcionando a partir do servidor do LGBio). Adicione ao `~/.ssh/config` **do servidor**:

```sshconfig
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

---

## Parte 5 — Fluxo de trabalho no dia a dia

### 5.1 Clonar um repositório existente

Use sempre a URL **SSH** (começa com `git@github.com:`), não a HTTPS. No GitHub: botão verde **Code** → aba **SSH** → copiar.

```bash
cd ~                       # seu home no NAS
git clone git@github.com:mariasilva/meu-projeto.git
cd meu-projeto
```

Depois, no VS Code: **File → Open Folder** → selecione `meu-projeto`. A aba **Source Control** (`Ctrl+Shift+G`) passa a mostrar suas alterações graficamente.

### 5.2 Criar um repositório novo a partir de uma pasta no servidor

```bash
cd ~/minha-analise
git init
git add .
git commit -m "Primeiro commit"
git branch -m main
```

> **Por que o `git branch -m main`?** O git do servidor é a versão **2.25.1**, anterior à opção `init.defaultBranch`. Testamos: `git init` cria `master` mesmo com a configuração global definida, e `--initial-branch` retorna "unknown option". O `git branch -m main` tem que vir **depois** do primeiro commit — antes disso o branch ainda não existe de fato e o comando falha com `refname refs/heads/master not found`.

Crie o repositório vazio no GitHub ([github.com/new](https://github.com/new)), **sem** README nem `.gitignore`, e conecte:

```bash
git remote add origin git@github.com:mariasilva/minha-analise.git
git push -u origin main
```

### 5.3 O ciclo normal

Pelo VS Code, aba **Source Control**: escreva a mensagem, `Ctrl+Enter` para commitar, botão **Sync Changes** para enviar. Pelo terminal:

```bash
git status                      # o que mudou
git add arquivo.py              # selecionar
git commit -m "mensagem clara"  # registrar
git push                        # enviar ao GitHub
git pull                        # trazer alterações
```

### 5.4 O que NÃO commitar

Crítico num servidor de bioinformática: o GitHub limita 100 MB por arquivo e não é lugar para dados brutos. Crie um `.gitignore` na raiz do projeto:

```gitignore
# Dados brutos e intermediários — ficam no servidor, não no GitHub
*.fastq
*.fastq.gz
*.fq.gz
*.bam
*.sam
*.cram
*.vcf.gz
*.sra
data/
raw/
resultados/

# Ambientes e caches
__pycache__/
*.pyc
.venv/
.Rhistory
.RData
.ipynb_checkpoints/

# Credenciais — NUNCA
*.pem
*.key
.env
```

> O servidor **não tem git-lfs instalado**. Não conte com ele para arquivos grandes: mantenha os dados no NAS e versione apenas código, scripts e resultados pequenos (tabelas, figuras).

### 5.5 Jobs longos: não confie na aba do VS Code

Se você fechar o VS Code ou a conexão cair, processos lançados no terminal integrado podem morrer. Para análises de horas, use `tmux` (já instalado):

```bash
tmux new -s minha_analise     # cria a sessão
# rode seu comando aqui
# Ctrl+B, depois D  → sai deixando rodando
tmux attach -t minha_analise  # volta depois, até de outro computador
```

> Um detalhe do encaminhamento de agente: dentro do `tmux` o endereço do agente pode ficar desatualizado ao reconectar, e o `git push` para de funcionar com "Permission denied". Se isso acontecer, saia e volte ao `tmux`, ou faça o `push` num terminal novo, fora dele.

---

## Parte 6 — Resolução de problemas

### 6.1 "Could not establish connection to lgbio" / timeout

```bash
ssh -v lgbio       # -v mostra exatamente onde falha
```

- Confirme que a porta no `~/.ssh/config` é **53846**, não 22. É o erro mais comum.
- Está numa rede que bloqueia portas altas? Teste pelo 4G do celular para isolar.
- Errou senha ou chave várias vezes nos últimos 10 minutos? O fail2ban pode ter bloqueado seu IP. **Espere 10 minutos.**

### 6.2 Ainda pede senha, mesmo com a chave configurada

Confirme que sua chave pública chegou lá. Entre com senha e rode:

```bash
cat ~/.ssh/authorized_keys
```

Se estiver vazio ou sem sua chave, repita o passo 2.4. Lembre: no NAS as permissões ficam `755` e isso é normal para o `authorized_keys` — não é a causa do problema.

### 6.3 A conexão cai sozinha depois de alguns minutos

Faltam `ServerAliveInterval 60` e `ServerAliveCountMax 5` no seu `~/.ssh/config` (passo 2.3).

### 6.4 `git push` dá "Permission denied (publickey)"

Diagnostique em ordem, **no servidor**:

```bash
ssh-add -l                     # o agente foi encaminhado?
ssh -T git@github.com          # o GitHub aceita a chave?
git remote -v                  # a URL é SSH ou HTTPS?
```

- **`ssh-add -l` diz "Could not open a connection to your authentication agent"** — o encaminhamento não chegou. Verifique `ForwardAgent yes` no `~/.ssh/config` da sua máquina e se a chave está carregada localmente (`ssh-add -l` na sua máquina). Reconecte o VS Code depois de corrigir.
- **`ssh-add -l` lista as chaves, mas o GitHub recusa** — a chave pública provavelmente não foi cadastrada. Repita 4.2 e 4.3.
- **`git remote -v` mostra `https://github.com/...`** — troque para SSH:
  ```bash
  git remote set-url origin git@github.com:mariasilva/meu-projeto.git
  ```

### 6.5 "Permissions 0755 are too open. This private key will be ignored."

Você criou uma chave privada dentro do seu *home* no NAS. Ela **não vai funcionar**: as montagens de rede forçam `0755` em todo arquivo e o `chmod` não corrige isso de forma permanente. Não insista no `chmod`.

A solução é a Parte 4: crie a chave na **sua máquina** e use o encaminhamento de agente. Se você já criou uma chave no *home* do servidor, apague-a e remova a pública correspondente do GitHub:

```bash
rm -f ~/.ssh/id_github ~/.ssh/id_github.pub
```

### 6.6 O comando `gh` faz coisas estranhas

**Não use `gh` no servidor do LGBio.** O `/usr/bin/gh` **não é** o GitHub CLI — é o `gitsome`, um projeto Python descontinuado que ocupa o mesmo nome de comando. `gh auth login` não vai autenticar nada; vai abrir uma ferramenta abandonada e provavelmente dar erro de dependência.

Todo o fluxo deste tutorial funciona só com `git` e chave SSH, então você não precisa do `gh`. Se precisar do CLI oficial (para abrir *pull requests* pelo terminal), fale com o responsável — ver Apêndice A.3.

### 6.7 O VS Code trava ao clicar em Sync / Pull

Normalmente é a passphrase esperando ser digitada onde não há onde digitar. Confirme que a chave está no agente **da sua máquina** (`ssh-add -l`) e reconecte. Se persistir, use `git push` / `git pull` pelo terminal integrado.

### 6.8 Reinstalar o vscode-server do zero

Quando a conexão fica corrompida (instalação interrompida, NAS que encheu):

- Pelo VS Code: `Ctrl+Shift+P` → **`Remote-SSH: Uninstall VS Code Server from Host...`**
- Ou por SSH normal, com o VS Code fechado: `rm -rf ~/.vscode-server`

Reconecte em seguida; ele se reinstala limpo.

### 6.9 O terminal está no lugar errado

```bash
hostname   # lgbio-ProLiant-DL580-Gen10 = servidor; outra coisa = sua máquina
echo $HOME # deve começar com /media/lgbio-nas1/
```

Se o canto inferior esquerdo do VS Code não mostrar `SSH: lgbio`, você está numa janela local.

---

## Apêndice A — Itens opcionais para o administrador (requer sudo)

Nada aqui é necessário para o tutorial funcionar. O servidor **já atende** todos os pré-requisitos do VS Code Remote-SSH:

| Requisito do VS Code | Servidor LGBio | Status |
| --- | --- | --- |
| kernel ≥ 4.18 | 5.15.0-139-generic | OK |
| glibc ≥ 2.28 | 2.31 (Ubuntu 20.04.6) | OK |
| libstdc++ ≥ 3.4.25 | GLIBCXX 3.4.28 | OK |
| Acesso a `update.code.visualstudio.com` | HTTP 200 | OK |
| Acesso ao Marketplace de extensões | HTTP 200 | OK |
| `git` presente | 2.25.1 | OK |
| SSH de saída para o GitHub (22 e 443) | testado, funcionando | OK |
| Encaminhamento de agente (`AllowAgentForwarding`) | default `yes` | OK |
| `vscode-server` em *home* no NAS | em uso por 4 contas hoje | OK |

Melhorias que dependem de `sudo`, em ordem de utilidade para uma turma:

**A.1 — Permitir chaves SSH nos *homes* do NAS (resolve a raiz do problema)**

Hoje as 98 montagens CIFS usam `file_mode=0755,dir_mode=0755`, o que torna **impossível** guardar chave privada no *home*: o OpenSSH recusa com `bad permissions`. Verificado: todas as chaves privadas existentes nos *homes* do NAS estão em `0755`, isto é, inutilizáveis — os usuários que tentaram configurar git por SSH lá estão com isso quebrado silenciosamente.

Duas formas de resolver:

- **Preferível** — remontar os shares com `file_mode=0600,dir_mode=0700`. Restringe demais para uso geral, então funciona melhor combinado com a opção abaixo.
- **Mais cirúrgico** — criar um diretório em disco local para as chaves, com permissão correta, e apontar o SSH para lá por usuário:
  ```bash
  # <DISCO_LOCAL> = um volume em disco local do servidor, fora do NAS
  install -d -m 700 -o <user> -g <user> /media/<DISCO_LOCAL>/sshkeys/<user>
  # no ~/.ssh/config do usuário:
  #   IdentityFile /media/<DISCO_LOCAL>/sshkeys/<user>/id_github
  ```

Enquanto nada disso for feito, o encaminhamento de agente (Parte 4 deste tutorial) é a solução correta e não requer intervenção.

**A.2 — Atualizar o git (elimina o passo `git branch -m main`)**

O git 2.25.1 do Ubuntu 20.04 ignora `init.defaultBranch` — confirmado por teste. Atualizar dispensa ensinar o rename a cada aluno:

```bash
sudo add-apt-repository ppa:git-core/ppa
sudo apt update && sudo apt install git
```

(O PPA `git-core` está acessível a partir do servidor — verificado.)

**A.3 — Resolver o conflito do comando `gh`**

O pacote `gitsome` é dono de `/usr/bin/gh` e impede instalar o GitHub CLI oficial no mesmo caminho:

```bash
sudo apt remove gitsome
# depois instalar o gh oficial seguindo cli.github.com
```

**A.4 — Espaço no NAS**

O volume está em **97%** (3,5 TB livres de 102 TB). Cada `.vscode-server` de aluno consome de 200 MB a mais de 2 GB. Uma turma inteira soma dezenas de GB. Para auditar:

```bash
for h in $(getent passwd | awk -F: '$6 ~ /lgbio-nas1/ {print $6}'); do
  [ -d "$h/.vscode-server" ] && du -sh "$h/.vscode-server"
done
```

**A.5 — Instalar o git-lfs**

Ausente hoje (candidato apt 2.9.2-1). Útil se algum projeto precisar versionar arquivos médios:

```bash
sudo apt install git-lfs
```

**A.6 — Lembretes de criação de contas**

- `/etc/default/useradd` define `SHELL=/bin/sh` — passar `-s /bin/bash` explicitamente, senão o aluno cai no `sh` (sem histórico, sem autocompletar).
- A política de senha (`pam_pwquality` com `enforce_for_root`) exige mínimo de 8 caracteres com maiúscula, minúscula, dígito e caractere especial. Senha inicial fraca faz o `chpasswd` falhar.
- Para acesso aos dados compartilhados de sequenciamento, adicionar ao grupo `admin_lgbio`.
- **Nome da pasta do *home* no NAS:** hoje 42 das 106 contas têm o nome da pasta diferente do login (`amanda.melo` → `amandamelo`). Padronizar nas contas novas reduziria confusão — enquanto isso, o tutorial ensina o aluno a usar `echo $HOME`.

---

## Apêndice B — Cartão de referência rápida

**Conectar:** `Ctrl+Shift+P` → `Remote-SSH: Connect to Host` → `lgbio`

**Atalhos no VS Code**

| Ação | Windows/Linux | macOS |
| --- | --- | --- |
| Paleta de comandos | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Terminal integrado | `Ctrl+` `` ` `` | `Cmd+` `` ` `` |
| Source Control (git) | `Ctrl+Shift+G` | `Cmd+Shift+G` |
| Extensões | `Ctrl+Shift+X` | `Cmd+Shift+X` |
| Buscar arquivo | `Ctrl+P` | `Cmd+P` |

**Diagnóstico em cinco comandos** (rode no servidor)

```bash
hostname                # estou no servidor?
echo $HOME              # qual é o meu home?
df -h ~                 # tenho espaço?
ssh-add -l              # o agente foi encaminhado?
ssh -T git@github.com   # o GitHub me reconhece?
```

**Onde fica cada coisa**

| Onde | Arquivo | Para que |
| --- | --- | --- |
| Sua máquina | `~/.ssh/config` | apelido `lgbio`, porta 53846, `ForwardAgent yes` |
| Sua máquina | `~/.ssh/id_lgbio` | chave nº 1, privada |
| Sua máquina | `~/.ssh/id_github` | chave nº 2, privada |
| Servidor | `~/.ssh/authorized_keys` | chave nº 1, pública |
| GitHub (web) | Settings → SSH keys | chave nº 2, pública |

**Regras de ouro**

1. Chave privada nunca sai da sua máquina — no NAS ela nem funcionaria.
2. Dados brutos ficam no servidor; só código vai para o GitHub.
3. Nunca adivinhe o caminho do seu *home*: `echo $HOME`.
4. Errou a senha? Espere 10 minutos em vez de insistir (fail2ban).
5. Análise longa? `tmux`.
6. `gh` no servidor não é o GitHub CLI — não use.
