# automata-ig

Instaladores do automata-ig e dos motores de navegador que ele usa. O app instalado confere este repositório para se atualizar sozinho. Só aceita instaladores assinados com a chave do automata-ig.

## Versões do app

As versões `vX.Y.Z` trazem o instalador do Windows (`automata-ig_X.Y.Z_x64-setup.exe`) e o `latest-v2.json` que o app lê.

## Licenças e código-fonte

O automata-ig é uma versão modificada do [AliasMode](https://github.com/aliasmode/aliasmode), © 2026 Xreacher, distribuído sob a licença Apache-2.0. Os avisos de autoria do projeto original continuam no NOTICE do app.

Os motores de navegador são programas separados. O app baixa cada um no primeiro uso e confere o SHA-256. Cada motor mantém a própria licença, e o código-fonte fica publicado junto dele:

| Motor | Licença | Binários e código-fonte |
|---|---|---|
| AliasMode Chromium 159.0.8154.34 (baseado no Chromium e no Apostate) | GPL-3.0 | [engine-chromium-159.0.8154.34-aliasmode.1](https://github.com/aarothjv/automata-ig-releases/releases/tag/engine-chromium-159.0.8154.34-aliasmode.1) |
| AliasMode Firefox 159.0-beta.43 (baseado no Firefox e no Camoufox) | MPL-2.0 | [engine-firefox-159.0-beta.43-r1](https://github.com/aarothjv/automata-ig-releases/releases/tag/engine-firefox-159.0-beta.43-r1) |

Os binários são cópias idênticas das versões publicadas em [aliasmode/aliasmode-chromium](https://github.com/aliasmode/aliasmode-chromium) e [aliasmode/aliasmode-firefox](https://github.com/aliasmode/aliasmode-firefox).

Para pedir uma cópia completa do código-fonte correspondente de um motor, abra uma issue neste repositório.

O CloakBrowser é um componente de terceiros com licença própria. O automata-ig não o distribui e não o oferece para perfis novos.
