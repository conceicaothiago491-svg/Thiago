# Guia: meu primeiro site no GitHub Pages

Passo a passo para Thiago publicar e personalizar um site usando apenas o navegador, sem precisar do terminal.

## 1. Criar o arquivo index.html

1. Abra o repositório: https://github.com/conceicaothiago491-svg/Thiago
2. Clique em **Add file → Create new file**.
3. No nome do arquivo, escreva `index.html`.
4. Cole o código abaixo na área grande:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Thiago</title>
</head>
<body>
  <h1>Olá, eu sou o Thiago!</h1>
  <p>Estou aprendendo administração e programação.</p>
</body>
</html>
```

5. Clique em **Commit changes...** e confirme com **Commit changes** de novo.

## 2. Ativar o GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)**, e clique em **Save**.
4. Espere de 1 a 2 minutos e abra o site:

```
https://conceicaothiago491-svg.github.io/Thiago/
```

## 3. Mudar a aparência com CSS

1. No repositório, clique no arquivo `index.html` e depois no ícone de lápis (**Edit**).
2. Logo antes da linha `</head>`, cole este bloco:

```html
<style>
  body {
    font-family: Arial, sans-serif;
    background-color: #f4f6f8;
    color: #222;
    max-width: 700px;
    margin: 60px auto;
    padding: 0 20px;
  }
  h1 {
    color: #1a56db;
  }
</style>
```

3. Clique em **Commit changes**, espere cerca de 1 minuto e recarregue o site com `Ctrl + Shift + R`.

## 4. Experimentos para aprender

- Troque as cores `#1a56db` e `#f4f6f8` e veja o que muda.
- Altere o valor de `max-width` para deixar a página mais estreita ou mais larga.
- Mude os textos do título e do parágrafo.
- A cada mudança, salve com **Commit changes** e recarregue o site.

## 5. Plano de estudos

- **Semanas 1 e 2:** HTML (títulos, parágrafos, links, imagens, listas).
- **Semanas 3 e 4:** CSS (cores, fontes, espaçamentos, layout).
- **Depois:** JavaScript (botões e interações) e, só então, voltar ao terminal e ao Python.

## 6. Se algo der errado

- **Página 404:** confirme que o arquivo se chama exatamente `index.html` e que o Pages está ativado na branch **main**, pasta **/ (root)**.
- **Mudança não aparece:** espere 1 a 2 minutos e recarregue com `Ctrl + Shift + R`.
- **Terminal do Chromebook não abre:** atualize o ChromeOS, reinicie o aparelho e tente de novo. Enquanto isso, tudo acima funciona só pelo navegador.
