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
  "versionCode": 7,
  "versionName": "1.6",
  "apkUrl": "https://github.com/emanuelmelo87/supertvretro-updates/releases/download/v1.6/SuperTVRetro-1.6.apk",
  "sha256": "298b06e3953ce2599ede5bc997d736532f69a8e994d3e8a2181efdb23ff4f4f8",
  "notes": "Atualização automática dentro do app e 720p60 sozinho durante o jogo, sem ajuste manual."
}
```

- `versionCode` — número inteiro, sempre maior que o da versão instalada
  (é ele que decide se há atualização; `versionName` é só o rótulo exibido).
- `versionName` — texto da versão, ex.: `"1.7"`.
- `apkUrl` — URL **https** direta do APK (asset da Release).
- `sha256` — SHA-256 do APK em hexadecimal minúsculo (64 caracteres). O app
  confere antes de instalar e cancela se divergir.
- `notes` — uma frase curta em pt-BR com o que mudou, mostrada no cartão.

Regras que o app aplica ao ler o manifesto: só https (inclusive nos
redirects), hash válido obrigatório, APK até 50 MB, e nada é instalado sem o
usuário tocar em atualizar e depois em Instalar.

## Versões publicadas

- **1.6** — atualização automática dentro do app; 720p60 automático durante
  o jogo; modo Desempenho para o Mi TV Stick; catálogo de jogos homebrew
  gratuitos; colar link do jogo e baixar direto; controle estilo SNES no
  iPhone.
