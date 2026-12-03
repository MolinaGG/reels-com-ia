# Como fiz um Reel com IA e uma Ferrari em 3D

Se você chegou pelo Instagram, aqui está o bastidor de **O carro que nunca saiu do lugar**. Gravei a narração e usei o Codex para desenvolver uma cena vertical em que uma Ferrari sai do ponto inicial e volta de ré até parar sobre o mesmo X. O vídeo começa com a montagem do computador, entra na cena pelo monitor e termina quando a tela e o PC desligam.

## Por onde começar

1. Leia o [processo criativo](processocriativo.md) para ver as decisões de roteiro, câmera, animação e som do Reel de 28,9 segundos.
2. Use o [padrão de produção](padrao-reels.md) para organizar seu próprio vídeo vertical da gravação à revisão no celular.
3. Copie o [prompt reutilizável](prompt-reel.md) e preencha com uma ideia, uma gravação sua e um desfecho que dê para mostrar em imagem.

## Ferramentas que usei

- **Codex** para trabalhar no roteiro, implementar ajustes na composição, preparar o áudio e fazer verificações locais com os arquivos e as ferramentas do projeto. [Guia oficial do Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- **Three.js** para construir as cenas 3D, animar a câmera, o carro, o personagem e os objetos do escritório. [Three.js r180](https://github.com/mrdoob/three.js/tree/r180)
- **HyperFrames Desktop** para abrir e revisar a composição. O HyperFrames também organizou a sequência e renderizou o vídeo criado em HTML. [HyperFrames](https://github.com/heygen-com/hyperframes)
- **WhisperX e FFmpeg** para alinhar a minha fala por palavra, preparar áudio e verificar os arquivos gerados. [WhisperX](https://github.com/m-bain/whisperX), [FFmpeg](https://ffmpeg.org/)
- **DaVinci Resolve** para conferir a montagem vertical com imagem, voz, efeitos e música em trilhas editáveis. [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve)

Experimente com o Codex ou com o assistente que você já usa. Se ele tiver acesso à sua pasta e às ferramentas instaladas, peça uma prévia curta da virada principal. Caso trabalhe apenas em chat, use o roteiro e o mapa de cenas para montar a prévia no seu editor.

Este repositório reúne documentação e modelos em Markdown. Os créditos dos materiais utilizados estão no [processo criativo](processocriativo.md#créditos-e-fontes).
