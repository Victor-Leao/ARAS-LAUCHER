# Aras Launcher

> Sua TV, sua identidade.

**Aras Launcher** é um launcher personalizado para Android TV e Google TV, criado por Victor Lucas Marques Leão. O projeto combina uma interface de inspiração gamer com navegação pelo controle remoto, fundos animados e recursos de entretenimento.

## Funcionalidades

- **Temas diurno e noturno:** wallpapers animados com transição automática, destaques em verde e violeta e HUD com barras de vida e energia.
- **Catálogo inteligente:** recomendações de filmes, séries e animes via TMDB e Watchmode, com indicação de onde assistir e abertura em serviços compatíveis.
- **Spotify:** widget Tocando agora com capa, faixa, artista e controles de reprodução. A atualização da faixa acompanha os eventos da sessão de mídia.
- **Widgets:** previsão do tempo, cotação do Bitcoin e agenda integrada ao aplicativo complementar Agenda TV.
- **Personalização:** prateleira de favoritos, grade de aplicativos, entradas HDMI e atalhos.
- **Modo descanso:** imagens de títulos em tela cheia, nome do conteúdo e relógio.
- **Desempenho:** interface leve, cache de imagens limitado e wallpapers com origem em 60 FPS, sujeitos ao desempenho do dispositivo.

## Versão 5.1

A distribuição desta versão usa o arquivo `ArasLauncher-v5.1.apk` (build Android 51). A atualização melhora a troca de faixa no Spotify, sem o intervalo de três segundos da versão anterior.

## Compatibilidade

- Desenvolvido para Android TV e Google TV (Android 8.0/API 26 ou superior).
- Testado em uma Philips com Android 11.
- Os recursos disponíveis variam de acordo com o sistema, as permissões e os aplicativos instalados.
- Não é compatível diretamente com Tizen, webOS ou VIDAA.

## Instalação

1. Baixe o arquivo `ArasLauncher-v5.1.apk` na área **Releases** do repositório, quando estiver disponível.
2. Transfira o APK para uma Android TV compatível e instale-o usando o instalador do sistema.
3. Abra o Aras Launcher. Se desejar usá-lo como tela inicial, selecione-o nas opções de launcher do dispositivo.

Para instalação via ADB, com a depuração já autorizada na TV:

```bash
adb install -r ArasLauncher-v5.1.apk
```

Mantenha uma forma de restaurar o launcher original antes de alterar a tela inicial.

## Configuração

- Informe suas próprias chaves de TMDB e Watchmode nas configurações do launcher.
- Autorize o acesso à sessão de mídia para exibir informações do Spotify.
- Use o Agenda TV para sincronizar os calendários selecionados.

O launcher não fornece assinaturas de streaming. A disponibilidade e o funcionamento dos links dependem dos serviços. Letras de músicas dependem de uma fonte autorizada; a abertura de videoclipes pode recorrer à busca no YouTube.

## Tecnologias

Java, Android SDK, Android MediaSession, TMDB, Watchmode, Open-Meteo e CoinGecko.

## Créditos e avisos

Projeto independente e não oficial. Nomes, marcas e elementos visuais de terceiros pertencem aos seus respectivos titulares. Os dados do catálogo e as disponibilidades são fornecidos por TMDB, Watchmode e JustWatch (via TMDB); este projeto não é endossado por essas empresas. A distribuição de recursos de terceiros deve observar suas respectivas licenças.

**Autor:** Victor Lucas Marques Leão.
