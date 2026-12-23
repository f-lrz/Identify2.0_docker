# Manual do usuário — IDENTIFY 2.0

Este manual é para quem vai usar o IDENTIFY 2.0 pela primeira vez. Não é
preciso saber nada de informática além de abrir um site e escolher arquivos no
computador.

A [seção 2](#2-instalar-e-ligar-o-sistema-do-zero) explica como instalar e
ligar o sistema num computador novo, do zero até a página de entrada. Ela só
precisa ser feita uma vez. Se o sistema já estiver ligado, vá direto para a
[seção 3](#3-antes-de-começar).

## Sumário

1. [O que o IDENTIFY 2.0 faz](#1-o-que-o-identify-20-faz)
2. [Instalar e ligar o sistema (do zero)](#2-instalar-e-ligar-o-sistema-do-zero)
3. [Antes de começar](#3-antes-de-começar)
4. [Passo a passo](#4-passo-a-passo)
5. [Entendendo o resultado](#5-entendendo-o-resultado)
6. [Avisos e erros](#6-avisos-e-erros)
7. [Dicas para fotos melhores](#7-dicas-para-fotos-melhores)
8. [Perguntas frequentes](#8-perguntas-frequentes)
9. [Glossário](#9-glossário)

---

## 1. O que o IDENTIFY 2.0 faz

Você envia fotos da plantação tiradas com o drone, e o sistema:

- **conta as agaves** que aparecem em cada foto;
- **aponta as plantas com suspeita de doença**, marcando-as com uma caixa
  vermelha na foto.

Você acessa o sistema pelo navegador, entrando com usuário e senha. Depois, pode
**ampliar as fotos com zoom** para examinar cada planta suspeita de perto e
**baixar as fotos marcadas**.

> **Importante: o IDENTIFY 2.0 faz triagem, não diagnóstico.** Ele indica
> *onde vale a pena olhar primeiro*. A confirmação de que uma planta está doente
> é sempre feita por uma pessoa, em campo.

## 2. Instalar e ligar o sistema (do zero)

O IDENTIFY 2.0 roda dentro do **Docker**, um programa que liga o sistema
inteiro (o site e a inteligência artificial) com um único comando, sem precisar
instalar Python, bibliotecas ou modelos à mão. Esta seção é feita **uma vez
só**, no computador que vai ficar com o sistema ligado. Os outros usuários
apenas abrem o endereço no navegador.

### O que o computador precisa ter

| O que | Mínimo |
|---|---|
| **Sistema operacional** | Windows 10 (64 bits, atualizado) ou Windows 11. Também funciona em Linux e macOS, com os mesmos comandos |
| **Memória (RAM)** | 8 GB. O sistema ligado usa cerca de 3 GB |
| **Espaço livre em disco** | Cerca de 10 GB (Docker + sistema, que ocupa ~2,7 GB) |
| **Internet** | Para baixar os programas e, na primeira vez, cerca de 1 GB de bibliotecas |
| **Placa de vídeo** | Não precisa. O sistema roda só no processador |

### Passo A — Instale o Docker Desktop

1. Acesse **https://www.docker.com/products/docker-desktop/** e clique em
   **Download for Windows**.
2. Abra o arquivo baixado (*Docker Desktop Installer.exe*) e siga a instalação
   com as opções padrão. Deixe marcada a opção **Use WSL 2** (é o que permite
   ao Docker rodar no Windows).
3. Se o instalador pedir, **reinicie o computador**.
4. Abra o **Docker Desktop** pelo menu Iniciar e aceite os termos de uso. Não
   é preciso criar conta: dá para pular o login.
5. Espere aparecer **Engine running** no canto inferior esquerdo da janela do
   Docker. O ícone da baleia também aparece perto do relógio do Windows.

> Se o Docker avisar que o **WSL precisa ser atualizado**, abra o PowerShell
> como administrador (botão direito no menu Iniciar → *Terminal
> (Administrador)*), digite `wsl --update`, aperte Enter e reinicie o
> computador.

### Passo B — Baixe o sistema

O sistema fica no GitHub, em **https://github.com/f-lrz/Identify2.0_docker**.
Escolha um dos dois jeitos:

- **Sem instalar mais nada (mais simples):** abra o endereço acima, clique no
  botão verde **Code** e depois em **Download ZIP**. Abra a pasta Downloads,
  clique com o botão direito no arquivo `Identify2.0_docker-main.zip`, escolha
  **Extrair tudo** e extraia para a pasta **Documentos**.
- **Com o Git** (se ele já estiver instalado, ou instalando pelo site
  **https://git-scm.com/download/win**): abra o PowerShell e digite

  ```
  cd $HOME\Documents
  git clone https://github.com/f-lrz/Identify2.0_docker.git
  ```

Os dois jeitos criam uma pasta com o sistema dentro de Documentos. Dentro dela
deve haver o arquivo **docker-compose.yml** e as pastas `backend`, `frontend`
e `docs`.

### Passo C — Abra o terminal dentro da pasta do sistema

1. No Explorador de Arquivos, entre na pasta do sistema (a que tem o
   `docker-compose.yml`).
2. Clique com o botão direito num espaço vazio da pasta e escolha **Abrir no
   Terminal**. Outro jeito: clique na barra de endereço da pasta, apague o que
   está escrito, digite `powershell` e aperte Enter.

Abre uma janela preta ou azul, já posicionada na pasta certa.

### Passo D — Ligue o sistema

Com o Docker Desktop aberto (Passo A), digite no terminal e aperte Enter:

```
docker compose up -d --build
```

- **Na primeira vez, demora de 5 a 15 minutos**: o Docker baixa as bibliotecas
  (cerca de 1 GB) e monta o sistema. Aparecem muitas linhas passando; é normal.
- Quando terminar, as últimas linhas devem ser parecidas com:

  ```
  ✔ Container identify2-backend-1   Healthy
  ✔ Container identify2-frontend-1  Started
  ```

  *Healthy* quer dizer que a inteligência artificial já foi carregada e está
  pronta para analisar fotos.

Para conferir a qualquer momento se o sistema está ligado, digite
`docker compose ps`. Os dois itens devem aparecer como **Up**, e o backend
como **(healthy)**:

```
NAME                   ...  STATUS
identify2-backend-1    ...  Up 2 minutes (healthy)
identify2-frontend-1   ...  Up 2 minutes
```

### Passo E — Abra o site e entre

1. Abra o navegador (Chrome, Edge ou Firefox).
2. Digite na barra de endereço **http://localhost:8080** e aperte Enter.
3. Aparece a página de entrada do IDENTIFY 2.0. Entre com usuário **admin** e
   senha **admin**, como mostra o
   [Passo 1 da seção 4](#passo-1--abra-o-sistema-e-entre).

**Para usar de outro computador da mesma rede:** no computador onde o sistema
está ligado, abra o terminal, digite `ipconfig` e anote o número em
*Endereço IPv4* (algo como `192.168.0.127`). Nos outros computadores, abra
**http://192.168.0.127:8080** (trocando pelo número anotado). Se o Windows
perguntar se permite o acesso do Docker à rede, clique em **Permitir**.

### Ligar e desligar no dia a dia

O Docker só precisa montar o sistema (o `--build`) na primeira vez. Depois:

| O que fazer | Como |
|---|---|
| **Desligar o sistema** | No terminal, dentro da pasta do sistema: `docker compose down` |
| **Ligar de novo** | Abra o Docker Desktop e, no terminal, dentro da pasta: `docker compose up -d` (leva menos de 1 minuto) |
| **Depois de reiniciar o computador** | Basta abrir o Docker Desktop: o sistema volta sozinho, a não ser que tenha sido desligado com `docker compose down` |

### Se algo der errado na instalação

| Mensagem ou situação | O que fazer |
|---|---|
| *"O termo 'docker' não é reconhecido como nome de cmdlet..."* | O Docker Desktop não foi instalado, ou o terminal foi aberto antes da instalação. Feche o terminal e abra de novo |
| *"error during connect ... dockerDesktopLinuxEngine"* | O Docker Desktop está fechado. Abra-o, espere o *Engine running* e repita o comando |
| *"no configuration file provided: not found"* | O terminal não está na pasta do sistema. Refaça o Passo C |
| *"ports are not available ... 8080"* | Outro programa já usa a porta 8080. Crie na pasta do sistema um arquivo `.env` com a linha `PORTA=9090`, rode `docker compose up -d` e use **http://localhost:9090** |
| A página **não abre** logo depois de ligar | O sistema ainda está carregando a inteligência artificial. Espere 1 ou 2 minutos e confira com `docker compose ps` |
| Mais detalhes técnicos | Veja o guia de operação, `docs/operacao-docker.md`, na pasta do sistema |

## 3. Antes de começar

Você vai precisar de:

| O que | Detalhe |
|---|---|
| **Um navegador** | Chrome, Edge ou Firefox, no computador |
| **O endereço do sistema** | Nesta instalação: **http://localhost:8080**. De outro computador da rede, quem administra o sistema informa o endereço (algo como `http://192.168.0.127:8080`) |
| **Usuário e senha** | Informados por quem administra o sistema. Nesta instalação: usuário **admin**, senha **admin** |
| **As fotos originais do drone** | Arquivos JPG do jeito que saíram do drone, sem cortar, reduzir nem passar por WhatsApp (ver [seção 7](#7-dicas-para-fotos-melhores)) |
| **Internet** | O visual da página é carregado da internet; sem ela, a página abre sem formatação |

## 4. Passo a passo

### Passo 1 — Abra o sistema e entre

Digite o endereço no navegador. Aparece a página de entrada:

![Página de entrada (login)](img/00-login.png)

1. Em **Usuário**, digite o usuário (nesta instalação: `admin`).
2. Em **Senha**, digite a senha (nesta instalação: `admin`).
3. Clique em **Entrar** ou aperte **Enter**.

Se aparecer *"Usuário ou senha incorretos."*, confira o que foi digitado
(letras maiúsculas e minúsculas contam) e tente de novo.

Depois de entrar, aparece a tela inicial. O botão **Sair**, no canto superior
direito, volta para a página de entrada:

![Tela inicial do IDENTIFY 2.0](img/01-tela-inicial.png)

Você continua conectado se atualizar a página (F5). Ao fechar a aba ou o
navegador, será preciso entrar de novo.

### Passo 2 — Escolha as fotos

1. Clique em **Escolher imagens**.
2. Na janela que abrir, vá até a pasta com as fotos do drone.
3. Selecione **uma ou várias** fotos. Para escolher várias, segure **Ctrl** e
   clique em cada uma, ou use **Ctrl + A** para selecionar todas da pasta.
4. Clique em **Abrir**.

A análise começa sozinha assim que você confirma.

### Passo 3 — Aguarde a análise

![Tela de análise em andamento](img/02-analisando.png)

- Cada foto leva **cerca de 15 a 20 segundos**. Com 10 fotos, conte uns 3 minutos.
- A tela mostra qual foto está sendo processada (por exemplo, *"Processando
  imagem 1 de 2"*).
- **Não feche nem atualize a página** enquanto aparecer *"Analisando
  imagem..."*. Se fizer isso, a análise é perdida e é preciso enviar de novo.

### Passo 4 — Confira o resultado

Quando termina, aparece **"Identificação concluída"** com todas as fotos, uma
embaixo da outra:

![Tela de resultado com duas fotos](img/03-resultado.png)

No topo ficam:

- quantas imagens foram analisadas;
- o lembrete de que as caixas vermelhas são **suspeitas** a conferir em campo;
- o botão **Baixar todas as fotos**, que só aparece quando há mais de uma foto.

Para cada foto, você vê:

- o **nome do arquivo**;
- a **foto com as plantas suspeitas marcadas** em vermelho;
- o **Resumo da identificação**, ao lado:

| Linha do resumo | O que significa |
|---|---|
| **Agaves detectadas** | Quantas agaves o sistema encontrou na foto |
| **Sem suspeita** | Quantas não mostraram sinal de doença |
| **Com suspeita de doença** | Quantas foram marcadas em vermelho. O número fica **vermelho** quando é maior que zero |

Com muitas fotos, **role a lista** com a rodinha do mouse para ver as demais:

![Rolando a lista de resultados](img/04-resultado-segunda-foto.png)

Uma foto com **0** suspeitas não tem caixa vermelha. É o resultado normal da
maioria das fotos, já que a doença é rara (cerca de 1 planta a cada 100).

### Passo 5 — Veja a foto em tamanho grande

Clique na foto ou no botão **Visualizar imagem**:

![Foto ampliada](img/05-visualizar-ampliada.png)

**Dar zoom e percorrer a foto.** As caixas vermelhas são pequenas na foto
inteira; use o zoom para ver a planta de perto:

| Para... | Faça |
|---|---|
| **Aproximar ou afastar** | Role a **rodinha do mouse** sobre o ponto que quer ver: o zoom vai na direção do cursor. Ou use os botões **+** e **−** (canto superior direito), ou as teclas **+** e **−** |
| **Percorrer a foto com zoom** | **Clique e arraste** a foto (o cursor vira uma mãozinha) |
| **Aproximar rápido um ponto** | **Duplo clique** sobre ele. Outro duplo clique volta ao tamanho normal |
| **Voltar ao tamanho normal** | Botão com a **seta circular**, ou a tecla **0** |
| **Tela de toque** (notebook, tablet) | Afaste ou junte **dois dedos** para dar zoom; arraste com um dedo |

O número ao lado dos botões mostra o zoom atual (100% = foto inteira; vai até 1000%):

![Foto com zoom em uma planta suspeita](img/05b-zoom.png)

- O botão com as **quatro setas** abre a foto em **tela cheia**, que também
  aceita zoom e arraste. É o melhor jeito de examinar as plantas.
- Para sair da tela cheia, aperte **Esc** ou clique de novo nas quatro setas.
- Para fechar a foto: clique no **X**, aperte **Esc** (fora da tela cheia) ou
  clique fora da foto.

### Passo 6 — Baixe as fotos marcadas

- **Baixar foto** (ao lado de cada foto): salva aquela foto, já com as caixas
  vermelhas, na pasta de Downloads. O nome do arquivo começa com `agaves_`
  (por exemplo, `agaves_DJI_0125.JPG`).
- **Baixar todas as fotos** (no topo): salva todas, uma após a outra. Na
  primeira vez, o navegador pode perguntar se permite **baixar vários
  arquivos**. Clique em **Permitir**.

As fotos baixadas têm a resolução original, então dá para ampliar e localizar a
planta com precisão.

### Passo 7 — Analise outras fotos

Clique em **Enviar novas imagens**, no fim da página, e repita a partir do
[Passo 2](#passo-2--escolha-as-fotos). Os resultados anteriores somem da tela.
Baixe antes o que quiser guardar.

### Passo 8 — Saia do sistema

Ao terminar, clique em **Sair**, no canto superior direito. O sistema volta para
a página de entrada.

> **Atenção:** ao sair, os resultados que estão na tela são descartados e uma
> análise em andamento é cancelada. **Baixe antes** as fotos que quiser guardar
> ([Passo 6](#passo-6--baixe-as-fotos-marcadas)).

Fechar a aba ou o navegador também encerra o acesso: na próxima vez, será
preciso entrar de novo.

## 5. Entendendo o resultado

### A caixa vermelha e o número em cima dela

![Detalhe de uma planta suspeita](img/08-detalhe-suspeita.png)

Cada planta suspeita recebe uma **caixa vermelha** com um **número de 0 a 1**
em cima. O número é a **probabilidade de doença** estimada pelo sistema:

| Número | Como ler |
|---|---|
| **perto de 1,00** | O sistema está bem confiante de que a planta parece doente. **Confira primeiro** |
| **entre 0,50 e 0,80** | Suspeita moderada. Vale conferir, mas pode ser outra coisa (sombra, poeira, folha seca) |

Só aparecem na foto as plantas com número **a partir de 0,50**.

### Como examinar uma planta suspeita

Na foto inteira, a caixa vermelha é pequena. Para olhar a planta de perto:

1. Clique na foto para abri-la ampliada ([Passo 5](#passo-5--veja-a-foto-em-tamanho-grande)).
2. Clique nas **quatro setas** para usar a **tela cheia**.
3. Coloque o cursor sobre a caixa vermelha e **role a rodinha do mouse** até
   enxergar bem a planta (300% a 500% costuma bastar).
4. Para ir à próxima suspeita, **arraste a foto** até ela, ou volte ao tamanho
   normal (tecla **0**) e repita o passo 3.
5. Anote o que precisa ser conferido em campo. Para levar a foto, use
   **Baixar foto** ([Passo 6](#passo-6--baixe-as-fotos-marcadas)).

### O que o sistema chama de "suspeita de doença"

O sistema aprendeu com fotos aéreas marcadas por pessoas, olhando o aspecto da
planta vista de cima: miolo amarelado, folhas com cor alterada. Por isso:

- **Planta seca ou morta** (tufo cinza, cor de palha) **não** é marcada como
  doente. Ela foi ensinada assim de propósito.
- **Doença no início**, que ainda não mudou a aparência da planta, **pode não
  ser apontada**.
- **Em testes**, o sistema encontrou cerca de **8 em cada 10** plantas doentes,
  e cerca de **8 em cada 10** das plantas que ele marcou estavam realmente
  doentes.

### Contagem de agaves

A contagem é uma **estimativa**: em testes, errou cerca de 5% para mais ou para
menos numa foto típica. Plantas muito juntas ou cobertas por outras podem ser
contadas juntas ou ficar de fora.

## 6. Avisos e erros

### Ao entrar no sistema

| Mensagem | Causa | O que fazer |
|---|---|---|
| *"Usuário ou senha incorretos."* | O usuário ou a senha não conferem. Letras maiúsculas e minúsculas contam, e um espaço a mais na senha também | Digite de novo. Se não lembrar, fale com quem administra o sistema |
| A página não abre (*"Não é possível acessar esse site"*) | O sistema está desligado ou o endereço está errado | Confira o endereço; se estiver certo, avise quem administra o sistema |

### Avisos (caixa amarela)

Um aviso **não impede** a análise, mas diz que o resultado daquela foto merece
menos confiança:

![Aviso de foto tirada muito baixo](img/06-aviso.png)

| Aviso começa com... | O que aconteceu | O que fazer |
|---|---|---|
| *"As plantas aparecem com ~XXXpx nesta foto: o drone provavelmente voou mais baixo..."* | O drone estava baixo demais e as plantas ficaram grandes na foto. O sistema foi treinado com fotos mais altas, então ele **perde e corta plantas** | Use fotos da **altura de voo padrão**. Não confie na contagem dessa foto |
| *"Imagem de ... pequena demais..."* | A foto foi **reduzida** antes de chegar ao sistema (WhatsApp, e-mail, editor de imagem) | Envie o **arquivo original** do drone |

### Erros (tela "Erro na análise")

![Tela de erro](img/07-erro.png)

Clique em **Tentar novamente** para voltar à tela inicial e enviar de novo.

| Mensagem | Causa | O que fazer |
|---|---|---|
| *"O arquivo ... não é uma imagem válida"* | Foi escolhido um arquivo que não é foto (PDF, vídeo, documento) | Escolha apenas fotos (JPG ou PNG) |
| *"O arquivo ... está vazio"* ou *"Erro ao ler a imagem ..."* | O arquivo está corrompido ou não terminou de copiar | Copie a foto de novo do cartão do drone |
| *"Não foi possível conectar ao backend..."* | O sistema está desligado ou o computador está sem acesso a ele | Avise quem administra o sistema |
| *"Erro ao processar a imagem ..."* | Falha inesperada no servidor | Tente de novo; se repetir, avise quem administra o sistema |

Se várias fotos foram enviadas e uma delas der erro, **a análise para nessa
foto**. Retire o arquivo com problema e envie as demais de novo.

## 7. Dicas para fotos melhores

O sistema funciona melhor com fotos parecidas com as que ele viu no treino:

- **Use o arquivo original do drone.** Não reduza, não corte, não mande por
  WhatsApp. O tamanho original é 5472 x 3078 pixels.
- **Câmera apontada para baixo** (vista de cima, a 90°). Fotos inclinadas, de
  lado, não foram testadas.
- **Altura de voo padrão.** Muito baixo, as plantas ficam grandes demais e o
  sistema avisa. Muito alto, ficam pequenas demais.
- **Com luz do dia.** Sombras fortes do fim da tarde atrapalham.

## 8. Perguntas frequentes

**Esqueci o usuário ou a senha. O que faço?**
Fale com quem administra o sistema. Nesta instalação, o usuário e a senha são
`admin` e `admin`. Não há cadastro de novos usuários nem recuperação de senha.

**Posso fechar a página depois do resultado?**
Pode, mas o resultado não fica salvo no sistema: baixe as fotos antes. Ao abrir
de novo, será preciso entrar com usuário e senha.

**Por que a rodinha do mouse não dá zoom na lista de resultados?**
Na lista, a rodinha só rola a página. O zoom funciona na **foto ampliada**:
clique na foto (ou em **Visualizar imagem**) e use a rodinha ali.

**Até quanto dá para ampliar? A imagem fica borrada?**
Até 1000%. Como a foto tem a resolução original do drone, entre 300% e 500% a
planta aparece com detalhe. Acima disso a imagem começa a mostrar os pixels.

**O sistema guarda as minhas fotos?**
Não. A foto é analisada e descartada; nada fica armazenado no servidor.

**Quantas fotos posso enviar de uma vez?**
Não há limite na tela, mas cada foto leva de 15 a 20 segundos. Para um voo
inteiro, divida em lotes de 10 a 20 fotos.

**Uma planta que eu sei que está doente não foi marcada. O que houve?**
O sistema não acha todas: em testes, deixou passar cerca de 2 em cada 10. Doença
no começo, plantas na sombra ou cortadas na borda da foto são os casos mais
comuns. Por isso ele é uma triagem e não substitui a inspeção de campo.

**Por que uma planta seca não foi marcada?**
Porque planta seca ou morta não conta como doente neste sistema. Foi uma
decisão do projeto.

**E o botão de interrogação no canto da tela?**
Mostra uma mensagem orientando a procurar o suporte. Em caso de dúvida, fale
com quem administra o sistema.

## 9. Glossário

| Termo | Significado |
|---|---|
| **Agave** | A planta analisada pelo sistema |
| **Login (entrar)** | Informar usuário e senha na página de entrada para usar o sistema |
| **Sessão** | O período em que você fica conectado: vai do login até clicar em **Sair** ou fechar a aba |
| **Triagem** | Separação inicial que aponta o que conferir primeiro. Não é um diagnóstico |
| **Suspeita de doença** | Planta que o sistema considera com aparência de doente (número a partir de 0,50) |
| **Probabilidade** | O número de 0 a 1 sobre a caixa vermelha: quanto mais perto de 1, mais confiante o sistema está |
| **Foto original** | O arquivo do jeito que saiu do drone, sem nenhuma alteração |
| **Zoom** | Aproximar a imagem para ver detalhes. 100% é a foto inteira na tela |
| **Tela cheia** | A foto ocupando a tela toda, sem o resto da página |
| **Altura de voo padrão** | A altura usada nos voos com que o sistema foi treinado |
