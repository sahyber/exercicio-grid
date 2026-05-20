# DESCRIÇÃO DO EXERCÍCIO

O layout é composto pelos seguintes componentes: cabeçalho, menu lateral, conteúdo do meio e dois elementos ocupando o restante do espaço lateral.

O layout está em um grid 4x4 (4 colunas e 4 linhas). O cabeçalho deve ocupar todas as colunas da primeira linha. O menu lateral deve ocupar 3 linhas e 1 coluna. O conteúdo do meio deve ocupar 2 colunas e 3 linhas. O primeiro bloco restante deve ocupar 1 linha e 1 coluna e o segundo bloco restante deve ocupar 2 linhas e 1 coluna.

</br>

## TESTE

Para acessar a página, clique [aqui](https://osarahcabral.github.io/exercicio-grid/)

</br>

## CÓDIGO BASE

* HTML
~~~html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="grid.css">
</head>
<body class="corpo">
    <header class="cabecalho"></header>
    <nav class="lateral"></nav>
    <section class="meio"></section>
    <section class="direita-cima"></section>
    <section class="direita-baixo"></section>
</body>
</html>
~~~

* CSS

~~~css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.corpo {
    background-color: #444444;
    padding: 8px;
    width: 100vw;
    height: 100vh;
}

.cabecalho {
    background-color: #cc2a2a;
    border-radius: 10px;
    min-width: 50px;
    min-height: 50px;
    margin: 8px;
}

.lateral {
    background-color: #45cc2a;
    border-radius: 10px;
    min-width: 50px;
    min-height: 50px;
    margin: 8px;
}

.meio {
    background-color: #2aa6cc;
    border-radius: 10px;
    min-width: 50px;
    min-height: 50px;
    margin: 8px;
}

.direita-cima {
    background-color: #352acc;
    border-radius: 10px;
    min-width: 50px;
    min-height: 50px;
    margin: 8px;
}

.direita-baixo {
    background-color: #cc2a96;
    border-radius: 10px;
    min-width: 50px;
    min-height: 50px;
    margin: 8px;
}
~~~
