# BíbliaFlix

Protótipo interativo de um app de histórias bíblicas com visual estilo Netflix.

## Como organizar os arquivos (importante)

Se você subiu os arquivos de mídia (imagens, vídeos e áudios) na raiz do repositório:

1. Vá na aba **Actions** do repositório.
2. Selecione o workflow **Organize Media Files**.
3. Clique em **Run workflow** → **Run workflow**.

O GitHub Actions vai mover automaticamente:
- Arquivos `.jpg`, `.jpeg`, `.png` → pasta `images/`
- Arquivos `.mp4` → pasta `videos/`
- Arquivos `.mp3` → pasta `audio/`

Depois disso o site funciona corretamente.

## Como usar o site

1. Clone o repositório:
   ```bash
   git clone https://github.com/andermuchael-glitch/Bibliaflix-animada.git
   cd Bibliaflix-animada
   ```

2. Sirva localmente:
   ```bash
   python3 -m http.server 8000
   ```
   Acesse `http://localhost:8000`

3. Ou use GitHub Pages (se ativado) para hospedar.

## Estrutura esperada

```
.
├── index.html
├── manifest.json
├── sw.js
├── images/     ← thumbnails e ícones
├── videos/     ← animações .mp4
└── audio/      ← narrações .mp3
```

## Histórias incluídas

Criação, Arca de Noé, Davi e Golias, Jonas, Daniel, Mar Vermelho, Torre de Babel, José, Bebê Moisés, Sarça Ardente, Sansão, Natividade, Jesus sobre as águas, Multiplicação dos Pães, Filho Pródigo, Ressurreição, Caim e Abel, Dez Mandamentos, Queda de Jericó, Última Ceia, Crucificação, Conversão de Paulo, Jardim do Éden, Rute e Noemi, Rainha Ester.
