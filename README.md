# BíbliaFlix

Protótipo interativo de um app de histórias bíblicas com visual estilo Netflix.

## Características

- Interface escura e imersiva (fundo #141414, acento vermelho #E50914)
- Carrosséis horizontais de histórias
- Thumbnails cinematográficos
- Vídeos animados curtos para algumas histórias
- Narração em áudio em português
- Progressive Web App (PWA) — pode ser instalado no celular
- Modal com vídeo + áudio + sinopse

## Como usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/andermuchael-glitch/Bibliaflix-animada.git
   cd Bibliaflix-animada
   ```

2. Abra o `index.html` no navegador (ou sirva com um servidor local):
   ```bash
   python3 -m http.server 8000
   ```
   Depois acesse `http://localhost:8000`

3. No celular (Chrome/Edge): abra o site e use “Adicionar à tela inicial” ou o botão “Instalar App”.

## Estrutura

```
bibliaflix/
├── index.html          # App principal
├── manifest.json       # PWA manifest
├── sw.js               # Service Worker
├── images/             # Thumbnails e ícones
├── videos/             # Animações curtas
└── audio/              # Narrações em português
```

## Histórias incluídas

- A Criação
- Arca de Noé
- Davi e Golias
- Jonas e a Baleia
- Daniel na Cova dos Leões
- Travessia do Mar Vermelho
- Torre de Babel
- José e a Túnica Colorida
- Bebê Moisés
- Sarça Ardente
- Sansão e Dalila
- Nascimento de Jesus
- Jesus andando sobre as águas
- Multiplicação dos Pães
- Filho Pródigo
- Ressurreição
- Caim e Abel
- Os Dez Mandamentos
- Queda de Jericó
- Última Ceia
- Crucificação
- Conversão de Paulo
- Jardim do Éden
- Rute e Noemi
- Rainha Ester

## Licença

Este é um protótipo educacional. As imagens e vídeos foram gerados por IA.
