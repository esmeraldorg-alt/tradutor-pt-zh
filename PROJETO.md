# 📘 PROJETO — Tradutor instantâneo PT-BR ⇄ Chinês simplificado

> Arquivo de referência para revisar sempre que voltar ao projeto.

## Objetivo
Traduzir em tempo real entre **português do Brasil** e **chinês simplificado (简体中文)**, **nos dois sentidos**, enquanto a pessoa digita ou fala, mostrando o **pinyin** e permitindo **ouvir a pronúncia**. Também serve para conversar: a pessoa toca em "🎤 Ouvir chinês", o chinês falado vira português na tela (e em voz alta).

## Status
- [x] Versão 1.0 funcional (02/12/2026)
- [x] Repositório no GitHub (público): https://github.com/esmeraldorg-alt/tradutor-pt-zh
- [x] Publicado online: https://esmeraldorg-alt.github.io/tradutor-pt-zh/
- [x] App Android (APK) **v1.1** (bidirecional) gerado e entregue (02/12/2026)
  - Download direto: https://esmeraldorg-alt.github.io/tradutor-pt-zh/downloads/tradutor-pt-zh.apk (arquivo `downloads/tradutor-pt-zh.apk`)
- [ ] Geração automática do APK no GitHub: falta configurar 2 Secrets (veja "App Android")

## Como usar
**Online:** https://esmeraldorg-alt.github.io/tradutor-pt-zh/ (abre também no celular)

1. Abra o arquivo `index.html` no navegador (Chrome ou Edge recomendados).
2. Digite em português: a tradução aparece sozinha cerca de 0,35 s depois que você para de digitar.
3. Precisa de internet, porque a tradução é feita por serviços on-line.

## App Android (APK)
- **Instalar:** abra o arquivo `.apk` no celular e permita "instalar apps de fontes desconhecidas" quando o Android pedir.
- **Como funciona:** app nativo (Java) com uma WebView que abre o `index.html` embutido no APK. A página detecta `window.AndroidBridge` e usa recursos nativos do Android:
  - 🔊 leitura em voz alta: `TextToSpeech` (se faltar a voz em chinês, instale em Configurações → Texto para fala)
  - 🎤 ditado: `RecognizerIntent` (a tela de voz do Google), em pt-BR ou zh-CN conforme o botão
  - ⧉ copiar: `ClipboardManager`
- **Pacote:** `com.tradutorptzh.app` · minSdk 24 (Android 7) · targetSdk 35 (Android 15)
- **Compilar localmente:** `cd android && ./gradlew assembleRelease`, o que exige o Android SDK (`ANDROID_HOME` ou `local.properties`). O APK sai em `android/app/build/outputs/apk/release/app-release.apk`.

### 🔑 Chave de assinatura (IMPORTANTE)
- O APK é assinado com a chave `tradutor.keystore`. **Ela NÃO está no Git** (o `.gitignore` a bloqueia), porque o repositório é público.
- Sem essa mesma chave, não dá para lançar atualizações que instalem por cima do app: seria preciso desinstalar e instalar de novo.
- A chave e a senha (`keystore.properties`) foram entregues ao dono do projeto. **Guarde as duas num lugar seguro** (Google Drive pessoal, gerenciador de senhas).
- Para compilar localmente, coloque `tradutor.keystore` e `keystore.properties` dentro da pasta `android/`.
- Impressão digital SHA-256 do certificado: `86:9B:D2:CC:77:E0:8B:84:FD:A2:F6:68:4D:CE:E0:90:C0:B0:90:9D:3C:3B:B3:02:BA:DB:94:5A:68:CE:35:81`

### Geração automática no GitHub (opcional)
A Action `.github/workflows/gerar-apk.yml` compila e publica um Release a cada push que altere `index.html` ou `android/`. Para ligar:
1. Em GitHub → Settings → Secrets and variables → Actions → **New repository secret**, crie:
   - `KEYSTORE_BASE64`: o conteúdo do arquivo `tradutor.keystore.base64.txt`
   - `KEYSTORE_PASSWORD`: a senha que está em `keystore.properties` (linha `storePassword`)
2. Rode a Action "Gerar APK" (aba Actions → Run workflow).
3. O link fixo passa a funcionar: https://github.com/esmeraldorg-alt/tradutor-pt-zh/releases/latest/download/tradutor-pt-zh.apk
4. Depois disso, dá para recolocar o link "Baixar app Android" no site.

Sem os Secrets, a Action só mostra um aviso e não falha.

## Funcionalidades
| Recurso | Detalhe |
|---|---|
| Tradução instantânea | Espera 350 ms após a digitação (debounce) e cancela pedidos antigos (AbortController) |
| **Dois sentidos** | PT → 中文 e 中文 → PT. O sentido é **detectado sozinho** pelo texto (mais ideogramas que letras = chinês). O botão ⇄ inverte e usa a tradução como novo texto |
| **🎤 Falar português / 🎤 Ouvir chinês** | Dois botões de microfone: cada um ouve um idioma e já ajusta o sentido |
| **Ler em voz alta** | Depois de usar o microfone, lê a tradução automaticamente (bom para conversar); dá para desligar |
| Pinyin da entrada | Quando o texto digitado é chinês, o pinyin aparece embaixo dele |
| Pinyin | Aparece sobre cada ideograma (`<ruby>`), com a biblioteca `pinyin-pro@3.26.0`; dá para ligar e desligar |
| Ouvir | Voz do navegador (`speechSynthesis`) em zh-CN e pt-BR, com modo 🐢 lento para o chinês |
| Falar | Ditado em português (`SpeechRecognition`), que funciona no Chrome e no Edge |
| Copiar | Botão ou atalho Ctrl+Shift+C |
| Histórico | Botão ☆ Salvar guarda até 30 traduções no `localStorage`, com etiqueta PT→中 ou 中→PT (o histórico antigo continua funcionando) |
| Frases rápidas | Frases comuns de viagem; mudam conforme o sentido (em português ou em chinês) |
| Cache | Textos repetidos não geram nova chamada à API |
| Textos longos | Até 5000 caracteres, divididos em pedaços nas quebras de frase |
| Tema | Claro ou escuro automático, com botão para alternar |
| Responsivo | Funciona no celular |

## Atalhos de teclado
- **Ctrl + Enter**: traduz imediatamente
- **Esc**: limpa o texto
- **Ctrl + Shift + C**: copia a tradução

## Arquitetura
- **Web**: um único arquivo, `index.html` (HTML, CSS e JS juntos), sem build e sem dependências instaladas.
- **Android**: pasta `android/` (projeto Gradle). O `index.html` é copiado para dentro do APK durante a compilação, ou seja, existe uma única fonte do tradutor.
- **Motores de tradução** (array `engines` no script, usados em ordem):
  1. **Google Translate** (endpoint público `translate.googleapis.com/translate_a/single?client=gtx`), com pedaços de até 1800 caracteres
  2. **MyMemory** (`api.mymemory.translated.net`), usado se o Google falhar, com pedaços de até 450 caracteres
- **Pinyin**: `https://cdn.jsdelivr.net/npm/pinyin-pro@3.26.0/dist/index.js`. Se o CDN falhar, a tradução continua funcionando, só sem pinyin.

## Limitações conhecidas
- Os endpoints de tradução são gratuitos e não oficiais: podem limitar o número de pedidos ou mudar sem aviso.
- O ditado por voz não funciona no Firefox.
- A qualidade da voz chinesa depende das vozes instaladas no sistema.
- Não funciona offline.

## Ideias para próximas versões
- [x] ~~Tradução inversa (中文 → PT)~~ (feito na v1.1)
- [ ] Usar a API do Claude ou uma API oficial (Google Cloud, DeepL) com chave própria
- [ ] Modo conversa contínuo (microfone fica ligado e alterna idiomas sozinho)
- [ ] Exportar o histórico (CSV)
- [ ] Publicar na Play Store (exige conta de desenvolvedor)

## Testes realizados
Teste automatizado com Playwright (APIs simuladas):
- Digitar uma frase gera **1 única** chamada à API (debounce funcionando)
- O pinyin aparece em `<ruby>` e some ao desmarcar a opção
- O fallback para MyMemory funciona quando o Google retorna erro 429
- O cache evita chamadas repetidas
- O histórico salva e carrega
- Esc limpa tudo
- No celular (390 px) não há rolagem horizontal
- Nenhum erro de JavaScript no console

## Histórico de alterações
- **02/12/2026, v1.0**: versão inicial.
- **02/12/2026**: repositório publicado no GitHub.
- **02/12/2026**: site no ar via GitHub Pages (branch `gh-pages`, sincronizada pela Action `publicar-site.yml`).
- **02/12/2026, app v1.0.1**: app Android (APK) com voz nativa e a Action `gerar-apk.yml`.
- **02/12/2026, v1.1**: tradução nos **dois sentidos** (中文 → PT), botões "🎤 Falar português" e "🎤 Ouvir chinês", detecção automática do idioma, botão ⇄, leitura automática da tradução, pinyin da entrada, frases rápidas em chinês e histórico com sentido. APK v1.1 (versionCode 2).

## Git
- Repositório: https://github.com/esmeraldorg-alt/tradutor-pt-zh (público)
- Branch de trabalho: `main`
- Branch do site: `gh-pages`, atualizada **automaticamente** pela Action `.github/workflows/publicar-site.yml` a cada push na `main`. Não edite a `gh-pages` diretamente.
- Site: https://esmeraldorg-alt.github.io/tradutor-pt-zh/
- ⚠️ **Lembrete:** depois de cada alteração, faça `git add . && git commit -m "..." && git push`.
