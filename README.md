<p align="center">
  <img src="docs/imagens/01-capa.jpeg" alt="Comfy Studio Pro" width="100%">
</p>

<h1 align="center">Comfy Studio Pro</h1>

<p align="center">
  <b>Estúdio de criação com IA em português: imagens, edição de fotos, vídeos com som e modelos 3D, no seu computador ou no Comfy Cloud.</b>
</p>

<p align="center">
  <img alt="versão" src="https://img.shields.io/badge/vers%C3%A3o-1.1-8A5CF6">
  <img alt="plataforma" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8DB">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-servidor-DEA584">
  <img alt="ComfyUI" src="https://img.shields.io/badge/ComfyUI-motor-F2B544">
  <img alt="licença" src="https://img.shields.io/badge/licen%C3%A7a-todos%20os%20direitos%20reservados-lightgrey">
</p>

<p align="center">
  <a href="instalador/Comfy-Studio-Pro_1.1.0_x64-setup.rar"><img alt="Baixar o instalador" src="https://img.shields.io/badge/%E2%AC%87%20Baixar%20o%20instalador-v1.1%20para%20Windows-F2B544?style=for-the-badge"></a>
</p>

<p align="center">
  Clique em <b>Baixar o instalador</b>, extraia o arquivo (WinRAR ou 7-Zip) e execute o <code>.exe</code>.<br>
  O arquivo também está na pasta <a href="instalador"><code>instalador/</code></a> e nas <a href="../../releases">Releases</a>.
</p>

---

## Sumário

- [O que é](#o-que-é)
- [Em imagens](#em-imagens)
- [Recursos](#recursos)
  - [Criar imagens](#criar-imagens)
  - [Editar imagens](#editar-imagens)
  - [Criar vídeos](#criar-vídeos)
  - [3D](#3d)
  - [Biblioteca, fila e rotina de trabalho](#biblioteca-fila-e-rotina-de-trabalho)
  - [Workflows e assistente](#workflows-e-assistente)
  - [Cuidado com os seus dados](#cuidado-com-os-seus-dados)
- [Modelos de IA usados](#modelos-de-ia-usados)
- [Requisitos e o que o seu computador aguenta](#requisitos-e-o-que-o-seu-computador-aguenta)
- [Download e instalação](#download-e-instalação)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Privacidade e segurança](#privacidade-e-segurança)
- [Licenças e uso responsável](#licenças-e-uso-responsável)
- [Estado do projeto](#estado-do-projeto)
- [Autor](#autor)

---

## O que é

O **Comfy Studio Pro** é um aplicativo de Windows que reúne, numa única janela, tudo o que normalmente exige vários programas e sites de IA: criar imagens, editar fotos, gerar vídeos com som e fala, e transformar imagens em modelos 3D.

Por baixo ele usa o **[ComfyUI](https://www.comfy.org/)**, o motor de código aberto mais completo para IA generativa, mas esconde a complexidade dos *nós* e dos *workflows*: o usuário escreve em português, escolhe o que quer fazer e o Studio monta e envia o trabalho para o ComfyUI.

**Por que existe**

- **Tudo num só lugar.** Imagem, edição, vídeo, 3D, videoclipe e biblioteca na mesma interface.
- **Roda no seu computador.** Os arquivos ficam no disco do usuário, sem fila de servidor, sem custo por geração e sem enviar nada para fora. Quem não tem placa de vídeo forte pode usar o **Comfy Cloud** (pago por uso).
- **Em português.** Interface, mensagens de erro, ajuda e assistente.
- **Sem montar nós.** Quem quer ir além ainda pode rodar qualquer workflow do ComfyUI pela aba *Workflows*.

---

## Em imagens

### Tela inicial

Atalhos para cada área, projetos recentes, estilos prontos e o estado do computador (placa de vídeo, memória de vídeo e RAM) em tempo real.

<p align="center">
  <img src="docs/imagens/02-inicio.jpeg" alt="Tela inicial do Comfy Studio Pro" width="100%">
</p>

### Criar imagens

Escolha o modelo, um estilo pronto (Retrato, Cinema, Produto, Paisagem, Moda, Comida, Espontânea, Anime, Ilustração, 3D), escreva o pedido e gere. Várias imagens por vez, com os ajustes de cada resultado registrados para reutilizar. Atalhos para *Melhorar prompt*, *Prompt da imagem*, *Predefinições*, *Lote* e *Grade* de comparação.

<p align="center">
  <img src="docs/imagens/03-imagens.jpeg" alt="Tela de criação de imagens" width="100%">
</p>

### Detalhes de cada imagem

Ao abrir uma imagem, o Studio mostra o prompt completo, o modelo, o tamanho, os passos, o *sampler*, o CFG, o *shift* e a semente, e oferece, no mesmo lugar: **Ampliar**, **Criar variações**, **Prompt desta imagem**, **Corrigir pelo resultado**, **Baixar**, **Usar como referência**, **Editar esta imagem**, **Animar em vídeo**, **Foto em movimento** e **Reusar ajustes e semente**.

<p align="center">
  <img src="docs/imagens/04-detalhe-estudio.jpeg" alt="Detalhe de uma imagem: retrato de estúdio" width="32%">
  <img src="docs/imagens/05-detalhe-ficcao.jpeg" alt="Detalhe de uma imagem: ficção científica" width="32%">
  <img src="docs/imagens/06-detalhe-retrato.jpeg" alt="Detalhe de uma imagem: retrato ao ar livre" width="32%">
</p>

### Criar vídeos

Texto ou foto viram vídeo **com som e fala**. Oito modos de trabalho, qualidade do rascunho ao acabamento de cinema, e ferramentas de finalização em cada vídeo (*Refazer em 720p*, *Refazer em Cinema*, *Acabamento*, *Usar quadro*, *Ferramentas*).

<p align="center">
  <img src="docs/imagens/07-video.jpeg" alt="Tela de criação de vídeos" width="100%">
</p>

---

## Recursos

### Criar imagens

- Criação por texto com **vários modelos** (Z-Image Turbo, Flux 2 Klein, Krea e os checkpoints que o usuário colocar na pasta de modelos).
- **Estilos prontos**, modo **Foto real** e blocos de prompt (looks, câmera, luz, pele e corpo, roupa, pose, detalhe).
- **Referências com nome** (até três imagens) e composição por áreas, para manter personagem, objeto ou cenário.
- **Melhorar prompt** e **Prompt da imagem** (descreve uma imagem em texto) por assistente de IA.
- **Lote** (vários prompts de uma vez), **Predefinições**, **trechos aleatórios** no prompt (`{vermelho|azul|verde}`) e **Grade de comparação** (o mesmo pedido com passos ou ajustes diferentes lado a lado).
- **Ampliação** com recriação de detalhes e **variações** a partir de qualquer resultado.

### Editar imagens

Mais de 20 ferramentas de edição, todas por pedido em português e/ou pintando a área a mudar:

| Grupo | Ferramentas |
|---|---|
| **Mudar** | Editar por instrução, Recriar área, Montagem com duas fotos, Combinar cores |
| **Montagem** | Trocar rosto, trocar cabeça, trocar roupa, levar a pessoa para outro cenário, adicionar objeto na foto, pedido livre |
| **Limpar** | Remover objeto, Corrigir, Restaurar foto antiga, Esconder (rostos, placas…), Ampliar fiel (SeedVR2) |
| **Recorte** | Remover fundo, Separar em camadas, Cortar e girar, Expandir a imagem, Ajustes de cor, Compor |
| **Câmera** | Mudar ângulo (vistas novas do mesmo assunto) |
| **3D** | Transformar em 3D |

A **edição precisa** em fotos grandes recorta em volta da área pintada, trabalha no tamanho original (até 4096 px de lado) e cola o resultado de volta, sem reduzir o resto da foto.

### Criar vídeos

**Oito modos**

| Modo | O que faz |
|---|---|
| **Criar vídeo** | Texto, uma foto ou até três imagens viram vídeo com som e fala |
| **Foto em movimento** | Anima uma imagem com movimentos de câmera |
| **Estender vídeo** | Continua um vídeo a partir do último quadro |
| **Trocar personagem** | Troca a pessoa ou a roupa de um vídeo |
| **Editar vídeo** | Muda elementos de um vídeo existente por instrução |
| **Storyboard** | A IA divide a história em cenas, gera cada uma e junta; há uma **linha do tempo** para reordenar e tirar cenas |
| **Videoclipe** | A partir de uma música, analisa batidas e letra e monta o clipe no ritmo |
| **Montar vídeo** | Junta e organiza vídeos |

**Qualidades:** Relâmpago (turbo de 4 passos), Rápida, Completa e Cinema (sem turbo, 24 passos, acabamento de película).

**Acabamento (sem IA, com ffmpeg):** legendas automáticas (o Whisper ouve as falas, o usuário confere o texto, escolhe estilo e posição), looks de película e arquivos LUT `.cube`, cartão de marca com logo e chamada final, apagar região (cobre logo ou data parados), câmera lenta, suavizar (mais quadros por segundo) e ampliar.

### 3D

- **Imagem para 3D** com Hunyuan3D 2.1, com opção de malha leve e textura (UltraTex).
- **Criar vistas** automáticas e **folha de personagem** para 3D (Pixal3D multivista).
- Exportação em **STL** e **OBJ** e visualizador 3D na própria janela.
- **Câmera 3D** para guiar o movimento de câmera de um vídeo.

### Biblioteca, fila e rotina de trabalho

- **Biblioteca de mídia** com filtros por tipo (imagens, vídeos, edições, favoritos), busca, **pastas**, **seleção múltipla** (mover, favoritar, exportar, excluir) e indicador de espaço em disco.
- **Fila** com o que está gerando e o que espera, **passar um trabalho à frente**, e a placa de vídeo à vista (uso, temperatura e memória, com aviso de calor).
- **Aviso ao terminar**: som, título da janela e piscar na barra de tarefas.
- **Tela inicial** com estado do sistema, ações rápidas (*Gerenciar modelos*, *Abrir pasta de saída*, *Liberar memória da placa*) e projetos recentes.
- **Liberar memória** da placa a qualquer momento e **automaticamente ao fechar** o Studio.

### Workflows e assistente

- **Workflows:** roda qualquer workflow do ComfyUI: um arquivo, um salvo no ComfyUI ou um modelo oficial.
- **Pedir à IA:** o usuário diz em português o que quer fazer e o assistente escolhe a ferramenta e preenche os campos.
- **MCP (Model Context Protocol):** o Studio expõe ferramentas (`generate_image`, `edit_image`, `generate_video`, `get_job`, `list_recent`, `list_models`, `view_image`, `cancel_job`, `get_status`) para agentes de IA externos gerarem e editarem pelo Studio.

### Cuidado com os seus dados

- **Primeira execução guiada:** uma janela mostra a placa de vídeo, a memória e o espaço em disco, diz se o computador **aguenta a criação local**, lista o que falta instalar (ComfyUI, ffmpeg, modelos) com botão para baixar e, quando a máquina não atende, **sugere o Comfy Cloud**.
- **Janela Modelos:** confere os modelos e os programas, mostra o tamanho e a licença de cada um e baixa o que falta, com progresso.
- **Cópia diária automática** do histórico (guarda as últimas 14); se o arquivo estragar, o Studio abre a cópia mais recente.
- **Exportar tudo e Importar:** leva o histórico e os arquivos para outra pasta ou outro computador.
- **Copiar diagnóstico:** versões, programas e últimos erros para pedir ajuda, sem prompts e sem chaves.
- **Marcação de IA opcional** nos arquivos baixados e opção de baixar uma cópia limpa, sem metadados.

---

## Modelos de IA usados

O Studio **não distribui modelos**: ele baixa, a pedido do usuário, das fontes oficiais, e mostra a licença de cada um no cartão da janela *Modelos*.

| Função | Modelo |
|---|---|
| Criar imagens | Z-Image Turbo (e os checkpoints do usuário); opcionais: FLUX.2 Klein, FLUX.1 Krea, Krea 2 Turbo |
| Editar imagens | Qwen Image 2.1 |
| Assistente de texto | Qwen3-VL 8B |
| Remover fundo | BiRefNet |
| Selecionar por clique e nome | SAM 3.1 |
| Ampliar com nitidez | SeedVR2 |
| Separar em camadas | Qwen-Image-Layered |
| Mudar ângulo | LoRA Multiple Angles |
| Vídeo com som | MiniMax H3 (opcional: turbo de 4 passos, modelo de referência para estender e trocar personagem) |
| Câmera 3D no vídeo | H3 Fun ControlNet Union |
| Câmera lenta e suavizar | FILM |
| Transcrição de fala | Whisper large-v3-turbo |
| Imagem para 3D | Hunyuan3D 2.1, UltraTex, Pixal3D |
| Compor por áreas | MOSS-Image |

---

## Requisitos e o que o seu computador aguenta

**Sistema:** Windows 10 ou 11 (64 bits). O instalador baixa o WebView2 se faltar.

**Programas:** [Comfy Desktop](https://www.comfy.org/download) (o ComfyUI oficial) para o modo local, e **ffmpeg** para legendas, juntar vídeos e acabamento. A primeira execução confere e orienta.

**Criação local**, estimativa por placa **NVIDIA** (o Studio mede o computador e avisa):

| Memória de vídeo | Criar imagens | Editar | Vídeo com som | 3D |
|---|---|---|---|---|
| **16 GB ou mais** | ✓ | ✓ | ✓ (24 GB: 720p com folga) | ✓ |
| **12 GB** | ✓ | ✓, mais devagar | no limite: prefira o Comfy Cloud | malha leve |
| **8 GB** | ✓ (modelos turbo) | lento | não recomendado | malha leve |
| **menos de 8 GB, ou sem NVIDIA** | use o **Comfy Cloud** | | | |

RAM abaixo de 16 GB também indica o Comfy Cloud. Quem tem 8 GB de vídeo deve ter 32 GB de RAM para a divisão com a memória do sistema funcionar bem.

> Estes limites são **estimativas** pelo tamanho dos modelos. As medidas de tempo foram feitas numa placa de 24 GB (RTX 5090 Laptop): imagem em 10 a 60 s, vídeo de 5 s em 720p em cerca de 3 min no modo Relâmpago e cerca de 13 min no Cinema.

**Comfy Cloud:** alternativa para quem não tem placa forte; processa na nuvem, pago por uso, com a chave de API do próprio usuário (informada nas Configurações).

---

## Download e instalação

O Studio é distribuído como **instalador para Windows**.

1. Baixe **[Comfy-Studio-Pro_1.1.0_x64-setup.rar](instalador/Comfy-Studio-Pro_1.1.0_x64-setup.rar)** (também em **[Releases](../../releases)**, versão **v1.1**) e extraia-o (o WinRAR ou o 7-Zip abrem). Dentro está o `Comfy Studio Pro_1.1.0_x64-setup.exe`.
2. Execute o instalador. A pasta padrão é `C:\KarnoX\ComfyStudioPro` e é criado o atalho **Comfy Studio Pro** na área de trabalho. Não precisa de permissão de administrador.
3. Abra o Studio. Na primeira vez, a janela de verificação mostra o seu computador e o que falta instalar.
4. Instale o **Comfy Desktop** (botão na janela), abra-o uma vez, e baixe os modelos pela janela *Modelos*.

> O instalador não é assinado digitalmente; o Windows SmartScreen pode mostrar "editor desconhecido". Para conferir o arquivo, compare o SHA-256 do `.exe` com o publicado nas notas da Release.

---

## Como funciona por dentro

```
┌──────────────────────────── Comfy Studio Pro ─────────────────────────────┐
│  Janela (Tauri 2 + WebView2)                                              │
│     └── Página em JavaScript puro (public/): sem framework, sem build     │
│            │  HTTP + eventos ao vivo                                      │
│  Servidor em Rust (server/)                                               │
│     ├── monta os workflows e envia para o ComfyUI                         │
│     ├── fila, histórico, biblioteca, cópias de segurança                  │
│     ├── ferramentas de vídeo com ffmpeg (legendas, looks, cartão…)        │
│     └── servidor MCP para agentes de IA                                   │
└────────────┬───────────────────────────────────────────────┬──────────────┘
             │ local                                         │ nuvem
        ComfyUI no computador                            Comfy Cloud
        (modelos em disco, GPU NVIDIA)                   (chave de API do usuário)
```

- **Janela**: Tauri 2. Abre uma tela de abertura, inicia o servidor, acompanha o ComfyUI e mostra a página. Pergunta antes de sair, avisa ao terminar um trabalho (barra de tarefas) e libera a memória da placa ao fechar.
- **Servidor**: escrito em Rust. Monta os workflows, cuida da fila, do histórico, da biblioteca e das cópias de segurança, roda as ferramentas de vídeo com ffmpeg e expõe o servidor MCP.
- **Página**: JavaScript puro, sem framework, com autoteste da interface (*Sobre › Conferir a interface*).
- **Scripts auxiliares**: Python, executado no ambiente do ComfyUI, para transcrição (Whisper) e análise de batidas.
- **Porta:** o Studio usa a `3210` e, se o Windows a reservar (Hyper-V, WSL, Docker), escolhe automaticamente uma porta de reserva.

---

## Privacidade e segurança

- **Local primeiro.** No modo local, a criação de imagens, edições, vídeos e 3D acontece no ComfyUI do próprio computador (`127.0.0.1`); prompts, imagens e vídeos não saem dele.
- **O que pode sair do computador, e só se o usuário quiser:**
  - o **Comfy Cloud**, ao escolher esse modo;
  - o **assistente de texto** (*Melhorar prompt*, *Pedir à IA*), se o usuário configurar um provedor externo (Anthropic, OpenAI, Google Gemini, Groq, DeepSeek, MiniMax…) com a chave dele. Também funciona com modelos locais (Ollama, LM Studio) ou com o modelo Qwen3-VL que roda no ComfyUI;
  - o **download dos modelos** (Hugging Face) e de programas (páginas oficiais do ComfyUI e do ffmpeg), quando o usuário pede.
- **Chaves de API** (Comfy Cloud e provedores do assistente): guardadas **cifradas pelo Windows** (DPAPI), fora da pasta do programa, e nunca incluídas em exportações, cópias de segurança ou no diagnóstico.
- **Sem telemetria.** O Studio não envia estatísticas de uso nem relatórios de erro.
- **Servidor só local:** a página e o MCP escutam apenas em `127.0.0.1` e recusam pedidos de outros endereços.
- **Links externos** abrem só de uma lista permitida.
- **O que não é versionado:** histórico, chaves, configurações, registros e arquivos gerados ficam em `%APPDATA%\com.comfystudio.desktop` e na pasta de saída do ComfyUI, e não fazem parte do instalador.
- O instalador é conferido antes de cada distribuição: nenhum arquivo de configurações, nenhum texto com formato de chave ou token e nenhum caminho com o nome do usuário do Windows.

---

## Licenças e uso responsável

**Este software:** © 2026 Eurico Júnior. **Todos os direitos reservados.** O código fonte não está disponível; o programa é distribuído apenas como instalador. Nenhuma licença de cópia, modificação ou redistribuição é concedida sem autorização do autor.

**Modelos de IA:** cada modelo tem a **sua própria licença**, mostrada no cartão dele na janela *Modelos*. Alguns não permitem uso comercial (por exemplo, o FLUX.1 Krea dev) e o MiniMax H3 tem licença própria. Confira antes de usar um resultado comercialmente.

**Uso responsável:** o conteúdo gerado é de responsabilidade de quem o cria. Use fotos de pessoas só com autorização, não crie conteúdo que engane ou prejudique terceiros e respeite as leis do seu país. As ferramentas de troca de rosto, cabeça e roupa existem para montagens criativas com fotos próprias ou autorizadas. O Studio oferece **marcação de IA opcional** nos arquivos.

**Terceiros:** ComfyUI, Tauri, ffmpeg, Whisper e os modelos listados acima pertencem aos respectivos autores. "Comfy" e "ComfyUI" são marcas dos seus titulares; este projeto é independente e não é afiliado nem endossado por eles.

---

## Estado do projeto

**Versão 1.1.** O servidor tem **61 testes automáticos**.

**Testado de verdade** (placa de 24 GB, ComfyUI local): imagens, edição (incluindo edição precisa em foto de 4000×3000), criação de vídeo, acabamento com ffmpeg, biblioteca, fila, cópias de segurança, exportar e importar, instalador, primeira execução e liberar memória ao fechar.

**Ainda não testado**
- Vídeo e edição no **Comfy Cloud** (só imagens foram testadas lá).
- Assistente de texto com provedores externos, em condições reais de uso.
- Placas de **8 a 12 GB**: os limites da tabela são estimativas.
- Computador **sem o ComfyUI** instalado, de ponta a ponta (a janela de primeira execução foi testada, mas o download e a instalação reais do Comfy Desktop não).
- O aviso na barra de tarefas com a janela em segundo plano.

---

## Autor

**Eurico Júnior** · [github.com/euricotecnologia](https://github.com/euricotecnologia)
