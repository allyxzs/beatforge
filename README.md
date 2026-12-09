# BeatForge — Beat Maker no Navegador 🥁

![HTML CSS JS](https://img.shields.io/badge/HTML_CSS_JS-arquivo_%C3%BAnico-ff2a85?style=for-the-badge)
![dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-00f59b?style=for-the-badge)
![idioma](https://img.shields.io/badge/idioma-pt_BR-9b5de5?style=for-the-badge)
![áudio](https://img.shields.io/badge/WebAudio-sintetizado-00f0ff?style=for-the-badge)

**BeatForge** é um beat maker que roda inteiro no navegador: monte batidas numa grade de 16 passos, com 8 faixas de sons sintetizados na hora via WebAudio — nenhum sample, nenhum download, nenhum cadastro.

**[▶ Abrir o BeatForge](https://allyxzs.github.io/beatforge/)**

![BeatForge tocando](assets/demo.gif)

## O que dá pra fazer

- **Step sequencer 16 passos × 8 faixas:** Kick, Snare, Clap, Hi-Hat fechado, Hi-Hat aberto, Tom, Baixo 808 e Shaker. Clique nos quadradinhos para ligar e desligar cada som em cada passo. Os passos 1, 5, 9 e 13 são os tempos do compasso.
- **Sons 100% sintetizados:** cada som é gerado por osciladores e ruído filtrado na WebAudio — kick com queda de pitch, snare com corpo + ruído, clap em 3 rajadas, hats com filtro passa-alta, baixo 808 com sustain longo.
- **BPM de 60 a 180** e **swing de 0 a 50%** — o swing atrasa os passos ímpares e dá o balanço do funk e do trap.
- **Volume, mudo e solo por faixa**, com compressor master para a batida não estourar.
- **6 padrões prontos:** Funk, Forró, Samba, Rock, Trap e House. Um clique carrega, e dá pra mexer em cima. Tem também **Aleatório** (com densidades pensadas por faixa, sempre com kick no passo 1) e **Limpar**.
- **Salvar padrões** com nome no navegador — e a grade atual é salva sozinha a cada mudança.
- **Compartilhar por link:** o link carrega a batida inteira (grade + BPM + swing). Quem abrir ouve a mesma batida.
- **Exportar WAV** (2 compassos, 44,1 kHz, estéreo) e **exportar/importar JSON** do padrão.
- **Tocar ao vivo:** teclas `A S D F G H J K` disparam os 8 sons, e `Espaço` toca/para. Clicar no nome da faixa também toca o som.

## Como usar

1. Abra o [BeatForge](https://allyxzs.github.io/beatforge/).
2. Clique num padrão pronto (o **Funk** já vem carregado) ou monte a sua grade.
3. Aperte **▶ TOCAR** e ajuste o BPM e o swing até a batida ficar do seu jeito.
4. Salve com um nome, copie o link para mandar pra alguém ou exporte o WAV.

![Editor com o padrão Funk](assets/print-editor.png)

![Tocando, com o passo atual destacado](assets/print-playing.png)

## Atalhos

| Tecla | Ação |
|---|---|
| `Espaço` | Tocar / parar |
| `A S D F G H J K` | Tocar os 8 sons ao vivo |
| Clique no nome da faixa | Ouvir o som da faixa |

## Tecnologia

- **Arquivo único** `index.html` (~117 KB), **zero dependências** — sem build, sem servidor, sem CDN.
- WebAudio API: `AudioContext` + `OfflineAudioContext` (para o export WAV), agendador com lookahead de 120 ms (sem atraso acumulado).
- A mascote **Lia** (com a corujinha) acompanha no cabeçalho e no rodapé.
- Padrões salvos em `localStorage` (`beatforge_saved_v1`); grade atual em `beatforge_current_v1`; link de compartilhar em `#p=` (base64 do JSON).

## Verificação

Testado com Playwright + headless Chromium, **25/25 verificações, zero erros de JS**:

- grade 8×16 completa; ligar/desligar pads; presets Funk e Trap carregando a grade certa;
- play avança o passo destacado; parar volta a TOCAR;
- BPM e swing atualizam o rótulo; salvar + recarregar restaura a grade (autosave);
- link compartilhado abre a mesma batida numa aba limpa;
- **WAV exportado é um RIFF válido** (811 KB, 44,1 kHz estéreo, pico em 89,6% das amostras não-silenciosas — áudio real, não silêncio);
- JSON exportado contém grade + BPM; tecla `A` toca sem erro; aleatório e limpar funcionam.

Prints e GIF acima são capturas reais do app rodando.

## Limites honestos

- Os sons são **sintetizados**, não samples de bateria real — o timbre é de drum machine, não de kit acústico.
- O export WAV renderiza **2 compassos** da batida atual, sempre no BPM e swing do momento.
- Padrões salvos e autosave vivem **só nesse navegador** (localStorage) — trocar de navegador ou limpar os dados apaga tudo. Use o link ou o JSON para guardar.
- O link de compartilhar tem o tamanho limite de uma URL — batidas normais cabem, mas não é feito para guardar dezenas de padrões.
- O navegador exige um clique antes de liberar o áudio (política de autoplay): o primeiro som só sai depois de interagir com a página.
- No celular, o áudio pode pausar ao trocar de aba ou bloquear a tela.

---

Feito com ♥ e WebAudio · BeatForge 1.0.0
