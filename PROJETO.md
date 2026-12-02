# 📘 PROJETO — Tradutor instantâneo PT-BR → Chinês simplificado

> Arquivo de referência para revisar sempre que voltar ao projeto.

## Objetivo
Traduzir texto em **português do Brasil** para **chinês simplificado (简体中文)** em tempo real, enquanto a pessoa digita ou fala, mostrando o **pinyin** e permitindo **ouvir a pronúncia**.

## Status
- [x] Versão 1.0 funcional (02/12/2026)
- [x] Repositório no GitHub (público): https://github.com/esmeraldorg-alt/tradutor-pt-zh
- [x] Publicado online: https://esmeraldorg-alt.github.io/tradutor-pt-zh/

## Como usar
**Online:** https://esmeraldorg-alt.github.io/tradutor-pt-zh/ (abre também no celular)

1. Abra o arquivo `index.html` no navegador (Chrome ou Edge recomendados).
2. Digite em português: a tradução aparece sozinha cerca de 0,35 s depois que você para de digitar.
3. Precisa de internet, porque a tradução é feita por serviços on-line.

## Funcionalidades
| Recurso | Detalhe |
|---|---|
| Tradução instantânea | Espera 350 ms após a digitação (debounce) e cancela pedidos antigos (AbortController) |
| Pinyin | Aparece sobre cada ideograma (`<ruby>`), com a biblioteca `pinyin-pro@3.26.0`; dá para ligar e desligar |
| Ouvir | Voz do navegador (`speechSynthesis`) em zh-CN e pt-BR, com modo 🐢 lento para o chinês |
| Falar | Ditado em português (`SpeechRecognition`), que funciona no Chrome e no Edge |
| Copiar | Botão ou atalho Ctrl+Shift+C |
| Histórico | Botão ☆ Salvar guarda até 30 traduções no `localStorage` do navegador |
| Frases rápidas | Atalhos para frases comuns de viagem |
| Cache | Textos repetidos não geram nova chamada à API |
| Textos longos | Até 5000 caracteres, divididos em pedaços nas quebras de frase |
| Tema | Claro ou escuro automático, com botão para alternar |
| Responsivo | Funciona no celular |

## Atalhos de teclado
- **Ctrl + Enter**: traduz imediatamente
- **Esc**: limpa o texto
- **Ctrl + Shift + C**: copia a tradução

## Arquitetura
- **Um único arquivo**: `index.html` (HTML, CSS e JS juntos), sem build e sem dependências instaladas.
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
- [ ] Tradução inversa (中文 → PT)
- [ ] Usar a API do Claude ou uma API oficial (Google Cloud, DeepL) com chave própria
- [ ] Modo conversa (duas pessoas, alternando idiomas)
- [ ] Exportar o histórico (CSV)
- [ ] PWA instalável no celular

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

## Git
- Repositório: https://github.com/esmeraldorg-alt/tradutor-pt-zh (público)
- Branch de trabalho: `main`
- Branch do site: `gh-pages`, atualizada **automaticamente** pela Action `.github/workflows/publicar-site.yml` a cada push na `main`. Não edite a `gh-pages` diretamente.
- Site: https://esmeraldorg-alt.github.io/tradutor-pt-zh/
- ⚠️ **Lembrete:** depois de cada alteração, faça `git add . && git commit -m "..." && git push`.
