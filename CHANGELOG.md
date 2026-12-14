# Changelog — BeatForge

Todas as mudanças notáveis deste projeto são registradas aqui, em pt-BR.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

> Registro retrospectivo da versão atual a partir do `README.md`: nem o README
> nem o `index.html` declaram um número de versão ou data de lançamento, por
> isso nenhum dos dois é inventado aqui.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible` com contorno de 3px),
  para deixar claro qual controle está selecionado sem usar o mouse.

## [Versão atual]

### Adicionado

- Step sequencer de 16 passos × 8 faixas (Kick, Snare, Clap, Hi-Hat fechado,
  Hi-Hat aberto, Tom, Baixo 808 e Shaker), com os passos 1, 5, 9 e 13 como
  tempos do compasso.
- Sons 100% sintetizados via WebAudio (osciladores e ruído filtrado), sem
  nenhum sample.
- BPM de 60 a 180 e swing de 0 a 50%.
- Volume, mudo e solo por faixa, com compressor master.
- 6 padrões prontos (Funk, Forró, Samba, Rock, Trap e House), além de
  Aleatório e Limpar.
- Salvar padrões com nome no navegador, com a grade atual salva sozinha a
  cada mudança.
- Compartilhar por link carregando a batida inteira (grade + BPM + swing).
- Exportar WAV (2 compassos, 44,1 kHz, estéreo) e exportar/importar JSON.
- Tocar ao vivo pelas teclas `A S D F G H J K`, com `Espaço` para tocar/parar.

### Verificação registrada no README

- Playwright + headless Chromium: 25/25 verificações, zero erros de JS.
