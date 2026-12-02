<div align="center">

<img src="docs/telas/icone.png" width="96" alt="Ícone do TFM – AQUECIMENTO DINÂMICO">

# TFM – AQUECIMENTO DINÂMICO

**Cronômetro guiado do aquecimento dinâmico do Treinamento Físico Militar, instalável no celular.**

</div>

<div align="justify">

## 1 O QUE É

O TFM – AQUECIMENTO DINÂMICO é um aplicativo web, publicado no GitHub Pages e instalável no celular, que conduz a sequência do aquecimento dinâmico do Treinamento Físico Militar (TFM) elaborada a partir do Memento TFM, 5ª edição, 2021.

O aplicativo destina-se a quem conduz ou executa o aquecimento: exibe a foto de cada exercício, cronometra o tempo, anuncia por voz o exercício seguinte e avança sozinho ou por toque, dispensando o uso de relógio e de material impresso durante a atividade.

## 2 O QUE FAZ

- **Sequência de nove exercícios**: corrida com circundução dos braços, adução e abdução dos braços, extensão alternada dos braços, polichinelo, corrida com torção do tronco, corrida lateral, corrida com extensão da perna, corrida com elevação dos calcanhares e corrida com elevação dos joelhos, cada um com foto de demonstração.
- **Modo automático e modo manual**: no automático, o cronômetro passa sozinho ao próximo exercício; no manual, o tempo para em zero e aguarda o toque em Próximo exercício.
- **Tempos ajustáveis**: corrida lenta inicial (de nenhuma a 5 minutos), duração de cada exercício (de 10 segundos a 1 minuto) e intervalo entre exercícios (no modo automático), com resumo do tempo total.
- **Avisos sonoros**: bipes e contagem dos três últimos segundos, com volume baixo, médio ou alto.
- **Anúncio por voz**: oito vozes naturais (quatro femininas e quatro masculinas), a voz do próprio aparelho ou nenhuma voz.
- **Progresso e navegação**: barra de progresso total, lista da sequência com marcação dos exercícios concluídos, cartão do próximo exercício e salto direto para qualquer exercício.
- **Uso em campo**: tela cheia, tela mantida acesa durante a sessão e cronômetro baseado no horário real, que não atrasa com o aplicativo em segundo plano.
- **Atalhos de teclado**: Espaço (iniciar ou pausar), → ou N (próximo), ← (anterior), A (trocar modo), R (reiniciar), F (tela cheia) e M (ligar ou desligar a voz).

## 3 TELAS

<p align="center"><b>Figura 1 – Tela inicial</b></p>
<p align="center"><img src="docs/telas/01-tela-inicial.png" width="900" alt="Tela inicial"></p>
<p align="center"><sub>Fonte: captura de tela do TFM – AQUECIMENTO DINÂMICO (2026).</sub></p>

## 4 COMO INSTALAR

O aplicativo não precisa de instalador. O endereço oficial é <https://regivaldsud.github.io/tfm-aquecimento/>, que sempre abre a versão mais recente publicada. Pelo SIGERALL, o cartão "TFM – Aquecimento Dinâmico" (aba APPS) abre esse mesmo endereço.

No celular, abra o endereço no navegador e use a opção "Adicionar à tela inicial" (ou "Instalar aplicativo") para usá-lo como aplicativo, inclusive sem internet.

## 5 COMO USAR

1. Abra o aplicativo e escolha o modo (Automático ou Manual).
2. Em Tempos e avisos, ajuste a corrida lenta inicial, o tempo de cada exercício, o intervalo, o volume e a voz.
3. Toque em Iniciar sessão e acompanhe a foto, o cronômetro e o anúncio do exercício.
4. No modo manual, toque em Próximo exercício quando o tempo acabar.
5. Ao final da sequência, toque em Nova sessão para recomeçar.

## 6 DADOS E SEGURANÇA

O aplicativo não coleta dados. As configurações (modo, tempos, volume e voz) ficam salvas apenas no armazenamento local do navegador do aparelho. Cada voz natural é baixada uma única vez, quando escolhida, e depois funciona sem internet.

O material foi elaborado a partir do Memento TFM, 5ª edição, 2021; os parâmetros devem ser conferidos com as orientações de instrução aplicáveis.

## 7 DESENVOLVIMENTO

Tecnologias: página única em HTML, CSS e JavaScript (`index.html`, com as fotos dos exercícios embutidas), manifesto (`manifest.webmanifest`) e Service Worker (`sw.js`) para instalação e funcionamento offline. As vozes naturais, geradas com o Kokoro, ficam em `vozes/<id>.json` e são carregadas sob demanda.

Para testar localmente, sirva a pasta com qualquer servidor HTTP estático (o Service Worker não é registrado quando a página é aberta como arquivo). A publicação é feita pelo GitHub Pages a partir da raiz do repositório.

</div>

---

<div align="center"><sub>Família SIGER — abre e atualiza pelo SIGERALL.</sub></div>
