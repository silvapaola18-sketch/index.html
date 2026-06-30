<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Paola Viagens</title>

    <style>
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:Arial, Helvetica, sans-serif;
        }

        body{
            background:#f4f4f4;
            color:#333;
        }

        header{
            background:#0099cc;
            color:white;
            text-align:center;
            padding:40px;
        }

        nav{
            background:#006d91;
            padding:15px;
            text-align:center;
        }

        nav a{
            color:white;
            text-decoration:none;
            margin:0 15px;
            font-weight:bold;
        }

        main{
            max-width:1000px;
            margin:30px auto;
            padding:20px;
        }

        .card{
            background:white;
            padding:20px;
            margin-bottom:20px;
            border-radius:10px;
            box-shadow:0 2px 8px rgba(0,0,0,.1);
        }

        img{
            width:100%;
            border-radius:10px;
            margin-top:15px;
        }

        footer{
            background:#0099cc;
            color:white;
            text-align:center;
            padding:20px;
            margin-top:40px;
        }

        .botao{
            display:inline-block;
            margin-top:20px;
            background:#ff7b00;
            color:white;
            padding:12px 20px;
            border-radius:6px;
            text-decoration:none;
        }

        .botao:hover{
            background:#e46d00;
        }
    </style>
</head>
<body>

<header>
    <h1>Paola Viagens</h1>
    <p>Descubra destinos incríveis e planeje sua próxima aventura.</p>
</header>

<nav>
    <a href="#">Início</a>
    <a href="#">Destinos</a>
    <a href="#">Dicas</a>
    <a href="#">Contato</a>
</nav>

<main>

<div class="card">
    <h2>Bem-vindo ao Blog!</h2>
    <p>
        Meu nome é <strong>Paola</strong> e este blog foi criado para divulgar
        meu negócio de viagens. Aqui você encontrará dicas, roteiros,
        promoções e inspirações para conhecer lugares incríveis.
    </p>

    <a class="botao" href="#">Conheça nossos pacotes</a>
</div>

<div class="card">
    <h2>Destino em Destaque</h2>

    <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1200"
         alt="Praia">

    <p>
        Explore praias paradisíacas, cidades históricas e experiências
        inesquecíveis com nossos roteiros personalizados.
    </p>
</div>

</main>

<footer>
    © 2026 - Paola Viagens | Todos os direitos reservados.
</footer>

</body>
</html>
