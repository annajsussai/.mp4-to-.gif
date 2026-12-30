<div align="center">
  <h1>Conversor de Vídeo para GIF</h1>
  <p><strong>Ferramenta desktop em Python para transformar vídeos MP4 em GIFs</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/linguagem-Python-blue" alt="Python">
  <img src="https://img.shields.io/badge/interface-Tkinter-yellow" alt="Tkinter">
  <img src="https://img.shields.io/badge/processamento-OpenCV-green" alt="OpenCV">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

## 🐱‍💻 Resumo

Ferramenta desktop intuitiva desenvolvida em Python para transformar clipes de vídeo (`.mp4`) em **GIFs leves, otimizados e prontos para loop**. Transforme vídeos em GIFs de forma simples: recorte trechos, ajuste FPS, redimensione e controle a velocidade com interface intuitiva e processamento em segundo plano.

## Motivação

O projeto foi criado para facilitar a inclusão de GIFs em arquivos README, sem precisar enviar os vídeos para sites de conversão de terceiros. Isso é vantajoso porque:

- **Privacidade:** a conversão é feita no próprio computador, e o vídeo não é enviado a servidores externos.
- **Praticidade:** recorte, FPS, largura e velocidade são ajustados em um só lugar, sem upload e download a cada tentativa.
- **Autonomia:** depois de instalado, funciona sem internet e não depende dos limites de tamanho ou das marcas d'água que alguns sites impõem.

## Demonstração

<div align="center">
  <img src="./images/mp4_to_gif.gif" width="500" alt="Demonstração do conversor de MP4 para GIF">
</div>

<p align="center"><em>Demonstração do conversor de MP4 para GIF.</em></p>

## 📃 Funcionalidades

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Funcionalidade</th><th width="70%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Pré-visualização</strong></td><td>Miniatura do vídeo, com resolução, duração e FPS originais.</td></tr>
      <tr><td><strong>Recorte de trecho</strong></td><td>Escolha do início e do fim do trecho a ser convertido.</td></tr>
      <tr><td><strong>Ajuste de FPS e largura</strong></td><td>De 3 a 30 quadros por segundo e de 120 a 720 px de largura, mantendo a proporção.</td></tr>
      <tr><td><strong>Velocidade</strong></td><td>Controle de 0,25x a 3x.</td></tr>
      <tr><td><strong>Loop</strong></td><td>Opção de repetir o GIF em loop infinito.</td></tr>
      <tr><td><strong>Processamento em segundo plano</strong></td><td>Uso de <em>threading</em> para não travar a interface.</td></tr>
      <tr><td><strong>Acompanhamento</strong></td><td>Barra de progresso e, ao final, a quantidade de quadros e o tamanho do arquivo.</td></tr>
      <tr><td><strong>Redimensionamento de qualidade</strong></td><td>Uso do filtro LANCZOS ao redimensionar os quadros.</td></tr>
    </tbody>
  </table>
</div>

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Tecnologia</th><th width="70%">Uso</th></tr>
    </thead>
    <tbody>
      <tr><td><code>Python</code></td><td>Linguagem do projeto</td></tr>
      <tr><td><code>Tkinter</code></td><td>Interface gráfica (GUI)</td></tr>
      <tr><td><code>OpenCV (cv2)</code></td><td>Processamento de vídeo</td></tr>
      <tr><td><code>Pillow (PIL)</code></td><td>Manipulação de imagem</td></tr>
    </tbody>
  </table>
</div>

## Como utilizar

**Instale as dependências:**

```bash
pip install opencv-python-headless pillow
```

---

<p align="center"><em>Ferramenta de uso geral, criada para facilitar a inclusão de GIFs em arquivos README, e reutilizável para qualquer projeto que precise transformar um vídeo curto em GIF.</em></p>
