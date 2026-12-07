<p align="center"><img src="assets/vozera-logo.png" alt="Logo do Vozera" width="120"></p>

<h1 align="center">Vozera</h1>
<p align="center"><strong>Seu estúdio de narração no Windows e no Mac.</strong><br>Transforme seus roteiros em áudio com sua conta ElevenLabs.</p>
<p align="center"><a href="#instalação-no-windows"><strong>Instalar ou atualizar no Windows</strong></a> · <a href="#instalação-no-mac"><strong>Instalar no Mac</strong></a> · <a href="#como-criar-sua-chave-da-elevenlabs"><strong>Configurar a ElevenLabs</strong></a></p>

> **Já tem o Vozera?** Para atualizar uma instalação antiga, feche o aplicativo e use o comando do seu sistema na mesma pasta da instalação anterior. Depois, as próximas atualizações poderão ser iniciadas pelo botão do aplicativo.

## Instalação no Windows

1. Abra o menu Iniciar, procure **PowerShell** e abra-o.
2. Copie e cole o comando abaixo e pressione **Enter**:

```powershell
irm https://raw.githubusercontent.com/djghuilbox-hub/vozera/main/atualizar.ps1 | iex
```

3. Aguarde o download e a verificação do instalador. Em seguida, pressione **Enter** para instalar em `C:\Vozera` ou digite **2** para escolher outro local no Explorador.
4. Acompanhe as etapas e aceite eventuais solicitações de instalação do FFmpeg, necessário para juntar os áudios. Em alguns computadores, pode ser necessário abrir o PowerShell como administrador para criar a pasta em `C:\`.
5. Abra o atalho **Vozera** na Área de Trabalho. As narrações ficam em `C:\Vozera\Narrações` ou no local escolhido.

O comando baixa a versão mais recente disponível, inclusive versões beta, e verifica a integridade do arquivo antes de iniciar o instalador. Ele executa o script público deste repositório: use-o somente se confiar na origem. Você não precisa instalar Git, Python ou Claude.

## O que você pode fazer

- Escolher suas vozes e modelos disponíveis na ElevenLabs e usar tags compatíveis.
- Dividir roteiros longos em partes e baixar o áudio completo ou as partes das novas narrações, com indicador de progresso.
- Preparar narrações em fila, acompanhar a geração e conferir se o download foi concluído.
- Juntar arquivos de áudio, consultar a biblioteca e dar um título às narrações.
- Acompanhar o saldo, uma estimativa de duração e uma estimativa de consumo.
- Usar o tutorial guiado e consultar o guia de tags sempre que precisar.
- Navegar pelas seções e consultar o histórico local por canal, voz e modelo.
- Ver, copiar ou reabrir roteiros salvos com resumo de voz, modelo, canal e data.
- Guardar automaticamente o MP3 e o TXT de cada nova narração em sua própria pasta.
- Identificar roteiros já gerados antes de enviar novamente e consultar os avisos no Início.
- Criar e renomear canais locais, abrir o histórico de cada canal e salvar voz ou modelo como configuração padrão.
- Conferir o roteiro antes de gerar, receber alertas de repetição e acompanhar o progresso.
- Configurar a ElevenLabs em Configurações → Plugins e diagnosticar problemas pelo botão Verificar.
- Ver a versão instalada no cabeçalho e receber um aviso fixo quando houver uma nova versão.
- Iniciar a atualização pelo aplicativo, com proteção para gerações em andamento e confirmação para trabalho não salvo.
- Receber um aviso quando a aba perder a conexão com o aplicativo local.

**Versão beta:** confira a narração completa antes de utilizá-la. A geração longa, especialmente no modelo v4 Turbo, ainda precisa de validação adicional. A estimativa de consumo não é uma cobrança confirmada.

## Antes de instalar

Você precisa de Windows ou macOS, internet e uma conta ElevenLabs com sua própria chave de API. Há acesso inicial gratuito com limitações e opções de pagamento conforme o uso; alguns recursos, limites ou direitos comerciais podem exigir plano pago. Gerar narração consome os créditos da sua conta.

## Instalação no Mac

1. Abra **Aplicativos → Utilitários → Terminal**.
2. Copie o comando abaixo, cole no Terminal e pressione **Enter**:

```bash
curl -fsSL https://raw.githubusercontent.com/djghuilbox-hub/vozera/main/instalar-mac.sh | bash
```

3. O comando identifica o processador, baixa a versão mais recente do Vozera, inclusive versões beta, e confere a integridade do instalador antes de iniciá-lo.
4. Pressione **Enter** para criar a pasta padrão `~/Vozera` ou digite **2** para escolher outro local. Para atualizar, feche o Vozera antes e escolha o mesmo local da instalação anterior.
5. O FFmpeg é necessário para juntar áudios. Se não estiver instalado, o instalador usará o Homebrew. Se o Homebrew também não estiver instalado, acesse [brew.sh](https://brew.sh/), conclua a instalação e execute o comando novamente.
6. Abra o atalho **Vozera** na Mesa ou o arquivo `Vozera.app` na pasta `Vozera/App`. Os áudios ficam em `Vozera/Narrações`.

O comando executa o script público deste repositório: use-o somente se confiar na origem. Se preferir baixar o arquivo, consulte os [instaladores para Mac](https://github.com/djghuilbox-hub/vozera/releases/tag/v0.9.11-beta).

O aplicativo para Mac **não possui assinatura de desenvolvedor nem notarização da Apple**. O macOS pode bloquear sua abertura: confira o aviso em **Ajustes do Sistema → Privacidade e Segurança** e, se confiar no arquivo, use a opção oferecida pelo sistema para abri-lo. As duas arquiteturas foram compiladas e testadas automaticamente no macOS 15; a instalação e o uso ainda precisam ser conferidos em Macs reais.

## Canais e roteiros

Os canais do Vozera são locais: eles organizam suas narrações, mas não se conectam ao YouTube. Em **Início → Seus canais**, crie ou abra um canal para consultar seu histórico e salvar a voz e o modelo. No Estúdio, ao selecionar esse canal, as opções salvas são aplicadas quando estão disponíveis na sua conta.

Nas narrações recentes ou na Biblioteca, clique em **Ver roteiro** para conferir o texto e as informações da geração. Para editar e usar o roteiro novamente, clique em **Abrir no Estúdio**. Alguns registros antigos não guardaram o texto ou os identificadores de voz e modelo; nesses casos, confira ou escolha as opções antes de gerar.

Cada nova geração com canal selecionado é salva dentro da pasta desse canal, em uma pasta própria com o MP3 e o roteiro TXT. Ao baixar uma narração vinculada pela biblioteca, a cópia também é organizada na pasta do canal e da narração, com o roteiro quando ele estiver disponível. No histórico da ElevenLabs, o roteiro disponível também acompanha o áudio em TXT. Sem canal, a pasta é criada diretamente em Narrações. Os arquivos anteriores continuam nos locais onde foram salvos. A partir da versão 0.9.6, as partes das novas narrações também ficam disponíveis na biblioteca. As partes de narrações mais antigas não podem ser recuperadas se não tiverem sido salvas.

A fila gera uma narração por vez. Revise e confirme cada roteiro antes de adicioná-lo; cada geração pode consumir créditos. A fila existe apenas na sessão aberta e não é retomada automaticamente ao fechar o aplicativo. Em caso de falha, a fila pausa sem refazer a geração.

## Tutorial e tags

Ao abrir o aplicativo pela primeira vez, aparece um tutorial em seis passos. Você pode avançar, voltar ou pular. Para ver novamente, clique em **Ver tutorial**. A seção **Ajuda e tags** fica disponível no aplicativo para consulta.

Tags são orientações entre colchetes, colocadas antes do trecho da narração. Por exemplo: `[curious] Como essa história começou?` ou `[whispers] Ninguém sabia do segredo.` Elas funcionam nos modelos Eleven v4, v4 Turbo e v3, mas a interpretação depende da voz e do contexto.

No app, há exemplos e um pedido pronto para copiar e usar no Claude, Codex ou Gemini: a sugestão pede a inserção de tags sem reescrever o roteiro. Revise o texto antes de gerar; o uso de ferramentas externas é opcional.

## Atualizar uma instalação existente

No Windows, feche o Vozera e seu terminal e siga o mesmo comando da seção [Instalação no Windows](#instalação-no-windows). Escolha o mesmo local da instalação anterior: para o padrão `C:\Vozera`, pressione **Enter**; se escolheu outro local, digite **2** e selecione a pasta que contém a pasta Vozera.

No Mac, feche o Vozera e seu terminal e siga o mesmo comando da seção [Instalação no Mac](#instalação-no-mac). Escolha o mesmo local da instalação anterior.

O instalador cria e confere uma cópia dos dados locais antes de substituir o aplicativo; se ela falhar, interrompe a instalação. A biblioteca e a chave continuam salvas no computador. Áudios exportados fora da biblioteca e a chave no Keychain do Mac não fazem parte dessa cópia; o instalador não os modifica. A partir da versão 0.9.4, clique em **Atualizar** no aplicativo para abrir o terminal e iniciar a instalação. Aguarde qualquer narração em andamento. Se houver rascunhos, o aplicativo avisa que eles serão perdidos e pede confirmação; roteiros ainda não gerados não consumiram créditos. As narrações completas já salvas não precisam ter suas partes baixadas separadamente. O título de Juntar áudios é preservado. Roteiros antigos que não foram guardados pela versão anterior podem não estar disponíveis no histórico local.

## Como criar sua chave da ElevenLabs

1. Entre na sua conta e acesse a [página de chaves de API](https://elevenlabs.io/app/api/api-keys).
2. Crie uma chave e copie o código. Nas permissões, habilite **Text to Speech** e a leitura de **Voices**; para saldo e histórico, habilite também a leitura de **User/Subscription** e **History**, quando disponíveis.
3. No Vozera, abra **Configurações → Plugins → ElevenLabs**, cole a chave e clique em **Conectar**. Os nomes das permissões podem mudar; o app oferece um tutorial na própria tela.

A chave é protegida pelo Windows ou armazenada no Acesso às Chaves do macOS. Não compartilhe sua chave com outras pessoas.

## Precisa de ajuda?

Se a instalação do FFmpeg não funcionar, confira as mensagens no terminal e tente novamente. Se o áudio for interrompido, salve as partes já geradas e confira o histórico da ElevenLabs antes de tentar outra geração: a tentativa anterior pode ter consumido créditos. O aplicativo precisa de internet para acessar a ElevenLabs.

O Vozera é uma ferramenta independente e utiliza a API da ElevenLabs. Os arquivos aqui são de distribuição; o código-fonte do aplicativo não está neste repositório público.
