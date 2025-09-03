<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Login - To Dentro</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
        #login-screen {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-color: #f2f2f2;
        }
        #login-screen input {
            margin: 10px;
            padding: 10px;
            width: 250px;
            font-size: 16px;
        }
        #login-screen button {
            padding: 10px 20px;
            font-size: 16px;
            background-color: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
        }
        #main-content {
            display: none;
        }
    </style>
</head>
<body>
    <div id="login-screen">
        <h2>Bem-vindo ao To Dentro</h2>
        <input type="email" placeholder="E-mail">
        <input type="password" placeholder="Senha">
        <button onclick="entrar()">Entrar</button>
    </div>
    <div id="main-content">
        <!-- Conteúdo original do site começa aqui -->
        <h1>To Dentro - O rolê certo com a galera certa</h1>
        <nav>
            <a href="#hero">Início</a>
            <a href="#features">Funcionalidades</a>
            <a href="#testimonials">Depoimentos</a>
            <a href="#download">Download</a>
        </nav>
        <section id="hero">
            <h2>Seu Rolê Começa Aqui.</h2>
            <p>Conectamos você aos lugares e pessoas que combinam com seu estilo. Encontre eventos, bares, shows e muito mais, tudo em um só lugar!</p>
            <a href="#download">Baixe o App Agora!</a>
        </section>
        <section id="features">
            <h3>Funcionalidades Incríveis</h3>
            <h4>Encontre seu Rolê</h4>
            <p>Descubra eventos e lugares baseados nos seus interesses e na sua localização.</p>
            <h4>Conecte-se</h4>
            <p>Convide amigos ou conheça novas pessoas com gostos parecidos em tempo real.</p>
            <h4>Eventos ao seu Gosto</h4>
            <p>Notificações sobre shows, festas, e eventos exclusivos na sua região.</p>
        </section>
        <section id="testimonials">
            <h3>O Que o Pessoal Está Dizendo</h3>
            <blockquote>
                "O To Dentro mudou minha vida social! Descobri uma banda incrível na minha cidade e fiz novos amigos. O app é super intuitivo e divertido!"
                <footer>João S. ★★★★★</footer>
            </blockquote>
            <blockquote>
                "Nunca pensei que seria tão fácil achar pessoas com o mesmo gosto musical que o meu. O app me conectou a um grupo de fãs e agora vamos aos shows juntos!"
                <footer>Maria P. ★★★★★</footer>
            </blockquote>
            <blockquote>
                "O design do app é maravilhoso! As cores, a fluidez, tudo é pensado para o usuário. Recomendo muito para quem quer sair da rotina."
                <footer>Pedro A. ★★★★☆</footer>
            </blockquote>
        </section>
        <section id="download">
            <h3>Pronto para o seu próximo Rolê?</h3>
            <p>Junte-se a milhares de pessoas e encontre sua tribo hoje mesmo!</p>
            <a href="#">App Store</a>
            <a href="#">Google Play</a>
        </section>
        <footer>
            <p>© 2025 To Dentro. Todos os direitos reservados.</p>
            <a href="#">Política de Privacidade</a>
            <a href="#">Termos de Uso</a>
        </footer>
        <!-- Conteúdo original do site termina aqui -->
    </div>
    <script>
        function entrar() {
            document.getElementById('login-screen').style.display = 'none';
            document.getElementById('main-content').style.display = 'block';
        }
    </script>
</body>
</html>
