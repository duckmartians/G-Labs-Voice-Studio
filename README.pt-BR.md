<h1 align="center">G-Labs Voice Studio: Clonagem de voz e texto para fala com IA no seu computador</h1>

<p align="center"><b>Um app desktop de voz com IA que roda no seu próprio computador - clone uma voz a partir de poucos segundos de áudio, leia textos em vários idiomas, crie diálogos com várias vozes, transcreva áudio/vídeo em legendas e traduza legendas com IA.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <b>Português</b> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="Baixar para Windows" src="https://img.shields.io/badge/Baixar-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>&nbsp;
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="Microsoft Store" src="https://img.shields.io/badge/Baixar-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="Baixar para macOS (Apple Silicon)" src="https://img.shields.io/badge/Baixar-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/voice-studio/"><img alt="Site" src="https://img.shields.io/badge/Site-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/voice-studio/"><img alt="G-Labs Voice Studio - Local AI voice cloning and text to speech" src="docs/screenshots/en/cover.webp" width="860"></a></p>

App de voz com IA que roda no seu computador: clone uma voz a partir de uma amostra de 5-10 segundos, fala multilíngue, diálogo com várias vozes, transcrição e tradução de legendas, MCP &amp; REST API para agentes de IA.

**Guia completo, capturas de tela e vídeos: [duckspace.net/en/voice-studio](https://duckspace.net/en/voice-studio/)**

---

## Comece aqui

### Baixar

Baixe a versão mais recente em [duckspace.net](https://duckspace.net/en/voice-studio/) ou pelos links abaixo:

| Seu computador | Download | Observação |
|---|---|---|
| 🪟 **Windows 10/11 (64 bits)** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | Instalador assinado, não precisa de direitos de administrador |
| 🍎 **Mac com chip Apple (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | Um `.dmg`, requer macOS 12 ou mais recente |

> **Macs com Intel não são suportados** - só existe versão para Apple Silicon. Não sabe qual chip o seu Mac tem? Clique no menu  → **Sobre Este Mac**: uma linha **Chip** com "Apple M…" funciona; uma linha **Processador** com "Intel…" não.

### Instalação

<details open>
<summary><b>🪟 No Windows</b></summary>

1. Abra o **`G-Labs-Voice-Studio-setup.exe`** baixado e siga o instalador até o fim. Ele instala só para a sua conta do Windows, então não precisa de direitos de administrador. O disco precisa de pelo menos 10 GB livres (os modelos de IA baixados depois ocupam vários GB).
2. O instalador é assinado digitalmente por **DUCKMARTIANS**. Se uma versão recém-lançada ainda mostrar **"O Windows protegeu o computador"** (SmartScreen), confira se o editor é DUCKMARTIANS e clique em **Mais informações** → **Executar assim mesmo**.
3. Abra o app pelo **Menu Iniciar**. Se também quiser um atalho na Área de Trabalho, marque essa opção no instalador.

> ⏳ **A primeira abertura pode levar 30-60 segundos** (a tela de abertura fica parada) enquanto o Windows faz a verificação de segurança do app e das bibliotecas gráficas. Aguarde, não feche - as próximas aberturas são mais rápidas.

> 📦 **Usa uma versão zip antiga?** Basta executar o instalador: suas configurações, vozes e modelos baixados são mantidos. Tire os áudios de que precisa da pasta `output` dentro da pasta extraída antiga e depois pode apagar essa pasta.

</details>

<details open>
<summary><b>🍎 No macOS</b></summary>

1. Abra o **`.dmg`** baixado e **arraste o ícone do G-Labs Voice Studio para a pasta Aplicativos**.
2. Em **Aplicativos**, **clique com o botão direito** (ou Control-clique) em **G-Labs Voice Studio** → **Abrir** → clique em **Abrir** de novo na confirmação. *(O app não é notarizado pela Apple, então você o abre assim na **primeira vez**; depois ele abre normalmente.)*
3. Se o macOS disser que o app **"está danificado / não pode ser aberto"** ou não houver botão Abrir, abra o **Terminal**, cole isto e pressione Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"
   ```
   Depois abra o app de novo. Alternativa: **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e clique em **Abrir Mesmo Assim** ao lado da mensagem sobre o G-Labs Voice Studio bloqueado.

> ⏳ **A primeira abertura pode levar 30-60 segundos** enquanto o macOS verifica a segurança de todo o app. As próximas são mais rápidas.

</details>

> 🔄 **Atualizações:** a partir da versão 2.0.7, o app baixa novas versões em segundo plano e avisa quando estão prontas. Clique em **Fechar e abrir a nova versão**: no Windows, o app fecha, atualiza e abre de novo sozinho; no macOS, o novo `.dmg` é aberto e você arrasta o app para Applications para substituir o antigo. A versão da Microsoft Store é atualizada pela Store.

### Primeiros passos

1. **Abra o app e escolha o idioma da interface** na tela de boas-vindas (dá para mudar depois nas Configurações).
2. **Entre com o Google** - **Configurações** → **Conta e plano** → **Entrar com Google**.
3. **Baixe o modelo de voz** - abra a aba **Gerenciar Modelos** (ou siga o aviso do app) e baixe o modelo de voz de IA (vários GB, só uma vez). Os modelos de reconhecimento de fala são baixados separadamente na primeira vez que você os usa.
4. **Abra a aba Ler Texto**, escolha o **Idioma da leitura** e uma voz da biblioteca (30 vozes prontas).
5. Cole o texto → **Adicionar à tabela** → **Gerar**. Ouça cada linha e clique em **Exportar** para salvar o arquivo (com legenda `.srt` por padrão).

[Assista ao tutorial em vídeo](https://www.youtube.com/watch?v=QRePw0wIGKI)

---

## Recursos

- **Roda no seu computador** - depois de baixar os modelos, a geração de voz e a transcrição rodam localmente (GPU NVIDIA, Apple Metal ou CPU); seu áudio e texto não vão para um servidor. Só a aba de tradução envia o texto das legendas ao provedor de IA que você escolher.
- **Clonagem de voz** - a partir de uma amostra de 5-10 segundos, leia qualquer texto exatamente com aquela voz.
- **Voz aleatória** - descreva uma voz nova por gênero, idade e tom (mais o sotaque, no caso do inglês); sem arquivo de amostra, e as que você gostar vão para a biblioteca.
- **Saída multilíngue** - vietnamita, inglês, chinês, japonês, coreano, francês, alemão, espanhol e muitos outros.
- **Diálogo com várias vozes** - roteiros `<Nome>: fala`, cada personagem com sua voz e velocidade.
- **Trocar voz e dublagem** - carregue um vídeo, reconheça a fala ou traga legendas já traduzidas e regrave cada linha dentro do seu intervalo de tempo original; exporte o áudio ou um vídeo com a voz trocada, mantendo a música original.
- **Extração de legendas** - transcreve MP3, WAV, M4A, FLAC, MP4, MOV…; exporta SRT, VTT ou TXT com tempo por palavra.
- **Tradução de legendas com IA** *(plano pago)* - traduza ou revise `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt`; tempos e número de linhas ficam exatamente iguais.
- **Biblioteca de vozes** - página própria: 30 vozes prontas, salve as suas, ouça qualquer voz com uma frase que você digitar, fixe ⭐ favoritas, faça backup/restauração em arquivos `.vcp`.
- **Ajuste fino de áudio** - 6 modos de processamento, nivelamento de volume, 13 tags de expressão e um dicionário de pronúncia que lembra como ler `100%`, `25°C`, `m²`.
- **Exportação flexível** - WAV ou MP3, um arquivo único ou um por frase, com `.srt`; baixe uma linha só pelo botão ⬇.
- **Fila de renderização** *(plano pago)* - enfileire vários roteiros; o app executa um após o outro e salva os arquivos.
- **MCP & REST API** *(plano pago)* - conecte agentes de IA (Claude Code, Codex, Cursor, Claude Desktop...) colando uma única frase, ou chame a REST API local por cURL, Python, n8n ou Make.
- **Cuida do seu hardware** - placa de vídeo incompatível passa para CPU com aviso claro; a memória da GPU é liberada automaticamente quando ocioso.
- **9 idiomas de interface** - Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский. O app segue o tema claro ou escuro do sistema.

As páginas ficam na barra lateral esquerda: Ler Texto, Diálogo em Grupo, Trocar voz, Extrair Legendas, Tradução, Clonar Voz, Biblioteca de vozes, Gerenciar Modelos, MCP & REST API e Fila, com Configurações embaixo. As páginas de voz seguem o mesmo ritmo: escolha o **Idioma da leitura** na barra de ferramentas → cole o texto em **Texto original** ou use **Importar** para um `.txt` / `.srt` → **Adicionar à tabela** (o app divide as frases do jeito que você escolher, **Mesclagem inteligente** por padrão) → **Gerar** → ouça e corrija linhas individuais → **Exportar**.

### 🔊 Clonar Voz

<img alt="G-Labs Voice Studio: Clonar Voz" src="docs/screenshots/en/clone.webp" width="760">

Clique em **Selecionar...** para carregar um arquivo de áudio de amostra e arraste a caixa destacada na forma de onda para escolher um trecho de 3-30 segundos (ao soltar, as bordas se ajustam ao silêncio) ou clique em **Escolher o melhor trecho**.

- **A amostra define a qualidade:** o clone copia a voz e também qualquer ruído, eco e música da amostra. Use os 5-15 segundos mais limpos; se houver música atrás da voz, clique primeiro em **Remover música**.
- **A transcrição deve corresponder à amostra palavra por palavra** (pontuação e grafia incluídas). **Sugerir com IA** transcreve para você, mas ouça e acompanhe a leitura e corrija qualquer erro: uma transcrição errada gera uma voz errada.

Digite uma frase de teste, clique em **Iniciar**, ouça e então dê um nome à voz e clique em **Salvar na biblioteca** no painel da direita.

### 🎛️ Ler Texto

<img alt="G-Labs Voice Studio: Ler Texto" src="docs/screenshots/en/tts.webp" width="760">

Na aba **Voz**, à direita, escolha uma **Voz salva** da biblioteca ou **Voz aleatória** para criar uma nova por *gênero, idade e tom* (o sotaque do inglês fica em **Ajustes → Geral**). Gerar de novo uma única linha mantém a mesma voz; use **Salvar** para guardar na biblioteca as que você gostar.

Clique em uma linha para editar o texto, adicionar uma pausa antes dela (**Pausa antes**) ou gerar de novo só essa linha (**Gerar de novo**); a linha do tempo abaixo reproduz a peça inteira, e você arrasta o cursor de reprodução para saltar pelo áudio. **Pronúncia** ensina o app a ler coisas como `25°C` ou `100%` (fica salvo para todos os roteiros futuros); **Etiquetas de expressão** inserem `[laughter]`, `[sigh]`… no texto. A velocidade de leitura e os 6 estilos de som ficam na aba **Ajustes**.

<img alt="G-Labs Voice Studio: Ler Texto" src="docs/screenshots/en/tune.webp" width="760">

### 💬 Diálogo em Grupo

<img alt="G-Labs Voice Studio: Diálogo em Grupo" src="docs/screenshots/en/dialogue.webp" width="760">

Escreva um roteiro com vários personagens - ótimo para podcasts, audiodramas e entrevistas:

```
<Apresentador>: Bem-vindos a todos.
<Mai>: Oi, estou muito feliz de estar no programa.
<Minh>: Eu também - sobre o que vamos falar hoje?
```

Coloque o nome do personagem entre `< >` no início da linha (o `:` é opcional, nomes não diferenciam maiúsculas). Clique em **Diálogo de exemplo** para ver um exemplo e depois em **Analisar diálogo** - a aba **Voz**, à direita, mostra um cartão por personagem para escolher uma voz da biblioteca e a **Velocidade** própria (0.5× → 2×). A linha do tempo mostra uma faixa por voz; arraste uma fala para outra faixa para mudar quem a lê.

### 🔁 Trocar voz

<img alt="G-Labs Voice Studio: Trocar voz" src="docs/screenshots/en/voicechange.webp" width="760">

Carregue um vídeo ou arquivo de áudio e clique em **Reconhecer fala** - ou receba legendas de Extrair Legendas / Tradução com o botão **Para Trocar voz** (o vídeo de origem vai junto). Cada legenda vira uma linha presa ao tempo original; escolha a nova voz e o idioma da leitura e clique em **Gerar** - **Ajustar à legenda** mantém cada fala dentro do seu intervalo.

O monitor permite comparar **Original / Nova voz / Nova voz + fundo** (a música é separada da voz antiga com o Demucs, um download de cerca de 80 MB na primeira vez). Exporte de 6 formas: só a nova voz, nova voz + música original, nova voz + original baixinho - como áudio ou gravado direto no vídeo.

> **Dublar um vídeo em outro idioma:** Extrair Legendas → **Para Tradução** → traduza → **Para Trocar voz** → escolha uma voz + idioma da leitura → Gerar → exporte o vídeo.

### 📝 Extrair Legendas

<img alt="G-Labs Voice Studio: Extrair Legendas" src="docs/screenshots/en/asr.webp" width="760">

Escolha um arquivo de áudio/vídeo (MP3, WAV, M4A, FLAC, MP4, MOV…), o idioma falado e um modelo de reconhecimento (o padrão é um modelo ultraleve, roda na CPU e já vem incluído para 18 idiomas; ou Whisper Tiny → Large v3, cada um mostrando a VRAM necessária) e clique em **Transcrever**. As linhas de legenda são montadas a partir do tempo de cada palavra e quebram em pausas reais / fim de frase / limite de caracteres; altere os campos **Máximo por fala**, **Fala mais longa** e **Quebrar na pausa** e a tabela se atualiza na hora, sem transcrever de novo. Edite direto na tabela e exporte `.srt`, `.vtt` ou `.txt`.

### 🌐 Tradução *(plano pago)*

<img alt="G-Labs Voice Studio: Tradução" src="docs/screenshots/en/srt.webp" width="760">

Traduza legendas para outro idioma ou revise ortografia e quebras de linha - **só o texto muda; tempos e número de linhas ficam iguais**.

1. Configuração única em **Gerenciar Modelos → LLM de legendas**, escolha uma das três formas: uma **ferramenta de linha de comando** (Claude CLI, Antigravity CLI ou Codex CLI: clique em **Instalar automaticamente** e depois em **Entrar**), **9Router** (um gateway rodando na sua máquina, precisa do Node.js 20 ou mais recente: clique em **Instalar automaticamente**, **Iniciar** e conecte uma fonte de modelos em **Abrir painel**), ou **API direta** com a sua chave (DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi, Mistral: o botão **Guia** mostra como obter a chave). Se um modelo novo não aparecer, clique em **Atualizar lista**.
2. **Abrir arquivo**: `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` - ou **Das Legendas**. Um `.txt` não tem tempos, então o app atribui tempos provisórios e avisa.
3. Recomendado: **Ajustar linhas antes de traduzir** junta fragmentos cortados no meio da frase (comum em legendas exportadas de editores de vídeo), com prévia como *"120 linhas → 68 linhas"* antes de aplicar.
4. Escolha **Traduzir**, **Editar** ou **Traduzir + Editar**, o idioma de destino e o modelo, e clique no botão de execução (por exemplo **Traduzir · 120 linhas**).
5. A tabela **Consistência** fixa nomes, termos e formas de tratamento para o arquivo inteiro e é enviada com cada trecho; você pode editá-la e, opcionalmente, parar para revisá-la antes de traduzir.
6. Confira a coluna de resultado (linhas que a IA deixou de fora ficam marcadas com ⚠ e mantêm o texto original), escolha **SRT / VTT / TXT** e clique em **Exportar**.

### 🗂️ Biblioteca de vozes

<img alt="G-Labs Voice Studio: Biblioteca de vozes" src="docs/screenshots/en/library.webp" width="760">

Todas as suas vozes num só lugar: busque por nome / descrição / tags, filtre por **Todas / Minhas / Incluídas / Favoritas** e clique em ⭐ para fixar. Selecione uma voz para ver os detalhes, ouvir a amostra original (vozes prontas) ou digitar uma frase e clicar em **Gerar e ouvir**; **Usar em Texto para fala** leva ao Ler Texto com essa voz selecionada. Exporte / importe arquivos `.vcp` para fazer backup das vozes ou levá-las a outro computador.

### 📚 Gerenciar Modelos

<img alt="G-Labs Voice Studio: Gerenciar Modelos" src="docs/screenshots/en/model.webp" width="760">

Três seções: **Modelos de IA**, **LLM de legendas** e **Hardware** (escolha de GPU / CPU, liberar VRAM quando ocioso). Em Modelos de IA, uma linha por modelo com tamanho e status: o modelo de voz de IA e os tamanhos de reconhecimento (Tiny, Base, Small, Turbo, Large v3). Baixe só o que precisar e mude a **pasta dos modelos** (por exemplo para o disco D, poupando o C - copie a pasta antiga de modelos ou deixe o app baixar de novo). Aqui também ficam o provedor **LLM** da tradução e o temporizador **Liberar memória da GPU após**.

### 🗒 Fila de renderização *(plano pago)*

Em vez de gerar um roteiro e exportar à mão, clique em **Adicionar à fila** para salvar o roteiro + voz + configurações atuais como uma tarefa com **nome e pasta de saída próprios**. Clique em **Executar fila** e o app processa uma por uma, salvando os arquivos. Cada tarefa mostra `X/N frases` para você ver qual ficou faltando linhas por erro; **Recarregar** traz a tarefa de volta à aba para corrigir (linhas com falha marcadas com ❌). A fila sobrevive a fechar e reabrir o app.

<img alt="G-Labs Voice Studio: Fila de renderização" src="docs/screenshots/en/queue.webp" width="760">

### 🔗 MCP &amp; REST API *(plano pago)*

<img alt="G-Labs Voice Studio: MCP &amp; REST API" src="docs/screenshots/en/webhook.webp" width="760">

Conecte agentes de IA (Claude Code, Codex, Cursor, Claude Desktop...) por **MCP** colando uma única frase, ou chame a REST API.

- **MCP:** escolha o agente, clique em **Copiar** e cole a frase nele. O agente configura a conexão sozinho e depois pode listar suas vozes e gerar áudio para você. A frase contém sua chave de API, então cole-a apenas no seu próprio agente.
- **REST API:** exemplos prontos para **cURL**, **Python** e **n8n / Make**, além de uma frase para um agente de IA escrever o código por você.
- **Servidor:** roda por padrão em `127.0.0.1:8766` (só este computador), com chave de API, opção de início automático e registro de requisições. Se estiver desligado, clicar em **Copiar** no bloco MCP ou REST API o liga. Troque o IP para `0.0.0.0` / IP da rede local para outros dispositivos chamarem - a chave de API então trafega por HTTP sem criptografia.

Referência completa: [`docs/WEBHOOK_INTEGRATION.en.md`](docs/WEBHOOK_INTEGRATION.en.md).

### Dicas

<details>
<summary><b>Masterização de áudio - 6 modos de processamento</b></summary>

Na seção **Ajuste de áudio** das três abas de voz (mude em uma e as outras acompanham):

- 📻 **Radiodifusão** *(padrão)* - padrão rádio/podcast, quente, comprimido.
- 🎬 **Cinema** - reverberação ampla, compressão suave.
- 🎙️ **Podcast** - microfone próximo, compressão forte, sem reverberação.
- ☀️ **Quente** - médios-graves reforçados, aconchegante.
- ✨ **Brilhante** - agudos nítidos, arejado.
- 🔇 **Bruto** - a saída do modelo como está.

**Equalizar volume entre as falas** nivela pela intensidade percebida (RMS), acabando com linhas altas e baixas. Para a saída intocada do modelo, escolha **Bruto** e desmarque essa opção.

</details>

<details>
<summary><b>Etiquetas de expressão</b></summary>

Digite uma tag no texto (mantenha os colchetes; sozinha ou no meio da frase, ex.: `Que engraçado [laughter] não consigo parar.`) - a voz faz o som em vez de ler a palavra. Não precisa decorar: o botão **Etiquetas de expressão** permite consultar e inserir.

| Tag | Som |
|---|---|
| `[laughter]` | Risada |
| `[sigh]` | Suspiro |
| `[confirmation-en]` | Concordância - "mm-hmm" |
| `[question-en]` · `[question-ah]` · `[question-oh]` · `[question-ei]` · `[question-yi]` | Entonação de pergunta |
| `[surprise-ah]` · `[surprise-oh]` · `[surprise-wa]` · `[surprise-yo]` | Surpresa |
| `[dissatisfaction-hnn]` | Irritação - "hnn" |

A intensidade varia conforme o idioma e a voz - teste antes numa frase curta.

</details>

<details>
<summary><b>Dicionário de pronúncia</b></summary>

Texto com `%`, `$`, `°C`, `m²`, nomes de marcas…? Abra **Pronúncia** na barra de ferramentas a qualquer momento para ver o dicionário e adicionar palavras com **+ Adicionar palavra**. O app também pergunta antes de gerar quando encontra um símbolo ou palavra nova: você digita a leitura uma vez (ex.: `%` → `por cento`) e ele lembra por idioma de saída.

</details>

<details>
<summary><b>Velocidade e legendas na exportação</b></summary>

- **Velocidade da leitura** fica na aba **Ajustes** à direita, em *Configurações avançadas*; no Diálogo em Grupo, cada voz tem sua própria velocidade. O arquivo exportado mantém essa velocidade sem distorcer o tom.
- **Exportar legendas também** grava um `.srt` correspondente ao lado do áudio, com tempos tirados da duração real de cada frase após o ajuste de velocidade.
- **Ajustar a fala ao tempo das legendas**: quando o roteiro veio de um `.srt`, cada linha é acelerada (máx. 1.8×) para caber no seu intervalo - nunca desacelerada.

</details>

<details>
<summary><b>Liberação automática de memória</b></summary>

Deixe o app ocioso por um tempo (5 minutos por padrão) e o modelo de IA é descarregado da VRAM/RAM para aliviar o computador; ele recarrega na próxima ação. Altere o tempo ou desative em **Gerenciar Modelos → Hardware → Liberar memória da GPU após**.

</details>

---

## Planos

**Você precisa entrar com o Google** (**Configurações** → **Conta e plano** → **Entrar com Google**) para o app verificar sua licença. Uma conta roda em **um computador por vez** - entrar em outro dispositivo encerra a sessão no anterior.

| Plano | Inclui |
|---|---|
| **Avaliação** (grátis) | Linhas limitadas por geração (1 por padrão) - o bastante para checar se seu computador roda bem antes de comprar |
| **Plano pago** | Linhas ilimitadas, **Fila de renderização**, página **Tradução**, **MCP & REST API** |

- Os preços aparecem e são pagos dentro do app: **Configurações** → **Conta e plano** → **Assinar um plano**. Os planos são por período, não renovam automaticamente e são ativados na conta Google com que você entrou.
- O plano pago é só do Voice Studio e é **separado** do Plus/Max do G-Labs Studio.
- Reembolso disponível nas primeiras **24 horas** após o pagamento - veja a [Política de reembolso](https://duckspace.net/refunds.html#en). Rode a avaliação grátis antes para ter certeza de que seu computador dá conta.

---

## Requisitos e detalhes

| | |
|---|---|
| **Sistema operacional** | Windows 10/11 64 bits · macOS 12+ em Apple Silicon (Macs com Intel não são suportados) |
| **RAM e disco** | No mínimo 8 GB de RAM no Windows, 16 GB no Mac · recomendado: 16 GB de RAM ou mais e 20 GB livres em SSD |
| **GPU** | Windows: uma placa NVIDIA com CUDA, RTX 2060 ou mais nova (driver com CUDA 12.8); para um uso estável, recomenda-se uma RTX 3060 com 12 GB de VRAM ou superior. Mac: Apple Silicon M1 ou mais novo com 16 GB de RAM, usando Metal. Placas mais antigas, como a série GTX 10, passam para a CPU - cerca de 5-10× mais lento, só serve para experimentar o app. |
| **Modelos de IA** | Alguns GB para baixar na primeira abertura; depois disso, a geração de voz e a transcrição rodam no seu computador |
| **Rede e conta** | Internet e login com o Google são necessários para a verificação da licença. A aba Tradução também precisa de um provedor de LLM (9Router, Claude CLI, Antigravity ou Codex). |
| **Idiomas da interface** | 9: Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский |
| **Distribuição** | Windows: um instalador .exe assinado digitalmente · macOS: um .dmg. As novas versões são baixadas em segundo plano e instaladas quando você fecha o app. |
| **Instalação** | No Windows, o app é assinado digitalmente por DUCKMARTIANS (se o SmartScreen ainda aparecer em uma versão nova, clique em *Mais informações → Executar assim mesmo*); no macOS, clique com o botão direito → *Abrir* na primeira vez. |

---

## Requisitos do sistema

|   | Mínimo | Recomendado |
|---|---|---|
| **Sistema operacional** | Windows 10 (64 bits), macOS 12 em Apple Silicon | Windows 11, macOS 13 ou mais recente |
| **Windows** | Placa NVIDIA com CUDA, **RTX 2060** ou melhor; 8 GB de RAM | **RTX 3060 com 12 GB de VRAM** ou superior; 16 GB de RAM |
| **Mac** | Apple Silicon **M1** ou mais novo com **16 GB de RAM** | M2 / M3 / M4, mais RAM |
| **Disco** | 10 GB livres (modelos + cache) | 20 GB ou mais, SSD |
| **Rede** | Internet para login/verificação de licença e download dos modelos | |

- **Windows:** exige uma placa NVIDIA com CUDA, **RTX 2060** ou mais nova (compute capability ≥ 7.0), com driver compatível com CUDA 12.8; para um uso fluido e estável, use uma **RTX 3060 com 12 GB de VRAM** ou superior. Placas mais antigas, como a série GTX 10, são detectadas e passam para a CPU - cerca de 5-10× mais lenta, só serve para experimentar o app.
- **macOS:** **Apple Silicon M1 ou mais novo com 16 GB de RAM ou mais**, acelerado com Metal.

---

## Onde ficam seus dados

| O quê | Windows | macOS |
|---|---|---|
| Áudio exportado (padrão) | `Documents\G-Labs Voice Studio\output` | `~/Documents/G-Labs Voice Studio/output` |
| Configurações, sessão de login | `%APPDATA%\G-Labs Voice Studio` | `~/Library/Application Support/G-Labs Voice Studio` |
| Sua biblioteca de vozes | `%APPDATA%\G-Labs Voice Studio\voice_studio\voices` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/voices` |
| Modelos de IA | `%APPDATA%\G-Labs Voice Studio\voice_studio\model` (ou a pasta que você escolher) | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/model` (ou a pasta que você escolher) |
| Fila de renderização | `%APPDATA%\G-Labs Voice Studio\voice_studio\queue` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/queue` |

Para levar sua biblioteca de vozes a outro computador, use **backup/restauração `.vcp`** no painel da biblioteca de vozes.

---

## Solução de problemas

**A primeira abertura é muito lenta, a tela de abertura não se mexe** - o Windows/macOS está fazendo a primeira verificação de segurança; aguarde 30-60 segundos, não feche. As próximas são mais rápidas.

**O Windows mostra "O Windows protegeu o computador"** - o app é assinado digitalmente por DUCKMARTIANS, mas o SmartScreen ainda pode alertar sobre uma versão recém-lançada. Confira se o editor é DUCKMARTIANS e clique em **Mais informações → Executar assim mesmo**.

**O macOS diz que o app está danificado / não pode ser aberto** - ele não é notarizado pela Apple. Botão direito → **Abrir** na primeira vez, ou rode `xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"`.

**Aviso de que passou a rodar na CPU** - sua placa de vídeo não é compatível (ex.: série GTX 10). Tudo continua funcionando, só mais devagar; para velocidade você precisa de uma NVIDIA RTX série 20 ou mais nova, ou um Mac Apple Silicon.

**Só 1 linha é gerada por vez** - você está na avaliação. Compre o plano pago para linhas ilimitadas.

**Saiu da conta com aviso de login em outro dispositivo** - uma conta roda em um computador por vez; entre de novo no computador que quer usar.

**A voz clonada diz palavras erradas / desvia** - o *Texto da amostra* deve corresponder exatamente às palavras da amostra; escolha uma amostra clara, com pouco ruído.

**Caracteres especiais lidos errado (`100%`, `25°C`…)** - adicione a leitura em **Pronúncia**.

**O disco C está enchendo com os modelos** - mude a pasta dos modelos em **Gerenciar Modelos** e depois copie a pasta antiga ou deixe o app baixar de novo.

**Nenhum modelo para escolher na aba Tradução** - em **Gerenciar Modelos → LLM de legendas**, instale e faça login numa ferramenta de linha de comando (Claude CLI, Antigravity CLI, Codex CLI), configure o 9Router ou informe uma chave de API, e clique em **Atualizar lista**.

**Precisa de detalhes do erro** - abra **Configurações → Suporte → Registros → Abrir**.

---

📖 [Página do produto](https://duckspace.net/en/voice-studio/) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. Todos os direitos reservados.

---

## Perguntas frequentes

**Posso usar de graça?**<br>
Sim - a avaliação exige login com o Google e limita as linhas por geração (1 por padrão), o bastante para checar se o seu computador roda bem antes de comprar. O plano pago remove o limite e desbloqueia a Tradução e o MCP &amp; REST API.

**Funciona sem uma placa NVIDIA?**<br>
Sim - o app detecta uma GPU incompatível e passa a rodar na CPU com vários núcleos, cerca de 5-10× mais lento do que em uma GPU. No Mac, só há suporte para Apple Silicon (M1/M2/M3/M4…).

**Meu áudio é enviado para um servidor?**<br>
Não. Depois que os modelos são baixados, a geração de voz e a transcrição rodam no seu computador. Só a aba Tradução envia o texto das legendas ao provedor de LLM que você escolher. O servidor de licenças recebe apenas dados da conta e um ID do dispositivo - veja a [Política de Privacidade](https://duckspace.net/privacy.html#en).

**Quantos computadores por conta?**<br>
Um por vez - entrar em outro dispositivo encerra a sessão no anterior.

**Preciso do G-Labs Studio Plus/Max?**<br>
Não. O Voice Studio tem seu próprio plano, comprado e renovado separadamente na mesma conta Google.

**Onde os resultados são salvos?**<br>
Na sua pasta Documentos: `Documents/G-Labs Voice Studio`, tanto no Windows quanto no macOS; você pode mudar isso nas Configurações. As configurações e a biblioteca de vozes ficam na pasta de dados de aplicativos do sistema operacional.

**Por que a primeira abertura é lenta?**<br>
Na primeira abertura, o Windows/macOS faz uma verificação de segurança que pode levar 30-60 segundos; as próximas são mais rápidas.

**O macOS diz que o app está "danificado"?**<br>
O app não é assinado pela Apple. Clique com o botão direito → *Abrir*, ou rode `xattr -cr "/Applications/G-Labs Voice Studio.app"`.

**Posso conectar o n8n/Zapier?**<br>
Sim, pela REST API do plano pago (porta padrão 8766). Por padrão, só este computador pode chamá-la; se você a abrir para a sua rede local, a chave de API trafega por HTTP sem criptografia.

**Onde vejo os preços e faço o pagamento?**<br>
Veja os preços e compre dentro do app (Configurações → Conta e plano). O plano é ativado na conta Google com que você entra.

**Posso pedir reembolso?**<br>
Sim, nas primeiras 24 horas após o pagamento - use antes a avaliação para testar o seu computador. Detalhes na [Política de Reembolso](https://duckspace.net/refunds.html#en).

---

## Documentação

- [Guia detalhado (em inglês)](docs/GUIDE.md)
- [Histórico de versões (em vietnamita)](CHANGELOG.md)
- [Referência do MCP e da REST API (em inglês)](WEBHOOK_INTEGRATION.en.md)

---

## Mais ferramentas

- [G-Labs Voiceover](https://duckspace.net/en/voiceover/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [Ver todos os apps](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>O G-Labs Voice Studio é um software independente, sem afiliação nem endosso da NVIDIA, Apple, Google, Anthropic, OpenAI, n8n, Zapier ou Make. Os nomes de produtos são marcas registradas de seus respectivos proprietários. Você é responsável por ter os direitos sobre qualquer voz que clonar.</sub>
