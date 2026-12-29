# Super TV Retro — atualizações

Repositório público de atualizações do **Super TV Retro**, o app de Android TV
do Emanuel (emulador SNES com controle no iPhone pela rede local).

Ele existe para o app se atualizar sozinho, sem Downloader e sem código:
ao abrir, o Super TV Retro consulta o arquivo `update.json` deste repositório
e, se houver uma versão mais nova, mostra o cartão "Nova versão disponível",
baixa o APK direto da Release, confere o SHA-256 e abre o instalador do
Android. O único toque manual é o **Instalar** que o Android exige por
segurança para apps fora da loja.

Endereço que o app consulta (fixo no código):

```
https://raw.githubusercontent.com/emanuelmelo87/supertvretro-updates/main/update.json
```

## Como publicar uma nova versão

1. Compile e assine o APK novo **com a mesma chave** das versões anteriores
   (chave diferente = o Android recusa atualizar por cima e apaga a
   biblioteca ao desinstalar). Anote o `versionCode`, o `versionName` e o
   SHA-256 do arquivo final: `sha256sum SuperTVRetro-X.Y.apk`.
2. Crie uma **Release** neste repositório com a tag `vX.Y` e suba o APK como
   asset, com o nome exato `SuperTVRetro-X.Y.apk`. A URL do asset fica:
   `https://github.com/emanuelmelo87/supertvretro-updates/releases/download/vX.Y/SuperTVRetro-X.Y.apk`
3. **Por último**, atualize o `update.json` na raiz da branch `main` com a
   nova versão. Essa ordem importa: se o manifesto apontar para um APK que
   ainda não subiu, o app oferece uma atualização que falha ao baixar.
4. Abra o app na TV e confira se o cartão de nova versão aparece.

## Formato do manifesto (`update.json`)

```json
{
  "versionCode": 12,
  "versionName": "2.1",
  "apkUrl": "https://github.com/emanuelmelo87/supertvretro-updates/releases/download/v2.1/SuperTVRetro-2.1.apk",
  "sha256": "5f210ffd8ee2aed71b6101fea21036fc9005ec4ee8272bd731ad9fc62efb5aa3",
  "notes": "Blindagem contra sair para a tela inicial no meio do jogo: progresso salvo sozinho, continuar de onde parou e registro da última saída em Desempenho."
}
```

- `versionCode` — número inteiro, sempre maior que o da versão instalada
  (é ele que decide se há atualização; `versionName` é só o rótulo exibido).
- `versionName` — texto da versão, ex.: `"2.1"`.
- `apkUrl` — URL **https** direta do APK (asset da Release).
- `sha256` — SHA-256 do APK em hexadecimal minúsculo (64 caracteres). O app
  confere antes de instalar e cancela se divergir.
- `notes` — uma frase curta em pt-BR com o que mudou, mostrada no cartão.

Regras que o app aplica ao ler o manifesto: só https (inclusive nos
redirects), hash válido obrigatório, APK até 50 MB, e nada é instalado sem o
usuário tocar em atualizar e depois em Instalar.

## Versões publicadas

- **2.1** — blindagem contra sair para a tela inicial no meio do jogo
  (todos os jogos, intermitente): progresso salvo sozinho (SRAM 30 s,
  ponto automático 60 s, ao pausar/menu e em memória baixa), oferta de
  **continuar de onde parou** após fechamento inesperado, registro da
  **última saída** em ⚙ Desempenho (horário/jogo/motor/tempo/motivo),
  tela ligada durante o jogo, `configChanges` amplos (modo de
  exibição/HDMI não recriam a Activity), `largeHeap`, processo do
  WebView que morre não derruba mais o app, e correções de corrida
  entre threads ao salvar/descarregar o núcleo. Publicar: Release
  `v2.1` com o APK primeiro, `update.json` por último.

- **2.0** — pacote completo do controle no celular: vibração de verdade
  no iPhone (interruptor nativo invisível sobre cada botão — tick único
  do Taptic Engine, sem força ajustável, limite do iOS; no Android,
  `navigator.vibrate`), direcional que segue o polegar (nasce sob o dedo
  e recentra ao arrastar além da borda) e editor de layout
  (**Ajustar controle**: arrastar direcional, A/B/X/Y, L, R e
  Select/Start, tamanho e opacidade por grupo, salvo no celular, com
  restaurar padrão). Ajustes **Vibração** e **Clique** separados.
  Publicar: Release `v2.0` com o APK primeiro, `update.json` por último.

- **1.9** — controle no iPhone que dá para sentir: botões/direcional
  maiores (ajuste grandes/normais), área de toque ampliada com
  centro-mais-perto nos A/B/X/Y, botão apertado com anel/brilho, seta
  ativa acesa, clique sonoro por botão (desligável, salvo no celular;
  vibração onde o navegador permite — no iPhone o Safari não libera),
  tela sem apagar e reconexão automática. Publicar: Release `v1.9`
  com o APK primeiro, `update.json` por último.

- **1.8** — correção do motor nativo no Mi TV Stick: PPU em thread
  separada desligado (suspeito de travar o primeiro quadro no ARM32 e
  deixar tela preta), espera correta ao abrir o jogo, aviso na tela se
  nenhuma imagem aparecer em 6 s, configuração EGL explícita e áudio
  protegido. Publicar: Release `v1.8` com o APK primeiro, `update.json`
  por último.

- **1.7** — motor nativo Snes9x 2010 embutido (armeabi-v7a e arm64-v8a),
  padrão para sustentar 60 FPS no Mi TV Stick; motor do navegador virou
  reserva. Publicar: Release `v1.7` com o APK primeiro, `update.json` por
  último — o app baixa direto ao abrir, sem Downloader.
- **1.6** — atualização automática dentro do app; 720p60 automático durante
  o jogo; modo Desempenho para o Mi TV Stick; catálogo de jogos homebrew
  gratuitos; colar link do jogo e baixar direto; controle estilo SNES no
  iPhone.
