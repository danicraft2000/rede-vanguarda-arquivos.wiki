<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rede Vanguarda Arquivos</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js" defer></script>
</head>
<body>
    <header>
        <h1>Rede Vanguarda Arquivos</h1>
        <nav id="main-menu">
            <ul>
                <li><a href="#home">Início</a></li>
                <li><a href="#recent">Vídeos Recentes</a></li>
                <li><a href="#post">Postar Raridade</a></li>
                <li><a id="login-button" href="#login">Criar Conta</a></li>
            </ul>
        </nav>
    </header>

    <section id="home">
        <h2>Bem-vindo ao Rede Vanguarda Arquivos</h2>
        <p>Aqui você encontra raridades e vídeos históricos da Rede Vanguarda!</p>
    </section>

    <section id="recent">
        <h2>Vídeos Recentes</h2>
        <div class="video-grid">
            <!-- Adicione os vídeos mais recentes aqui -->
            <div class="video">
                <iframe width="560" height="315" src="https://youtu.be/OAF0r7eT6yE?feature=shared" title="YouTube video" frameborder="0" allowfullscreen></iframe>
                <p>Descrição do vídeo</p>
            </div>
        </div>
    </section>

    <section id="post">
        <h2>Postar Raridade</h2>
        <form id="post-form">
            <label for="title">Título:</label>
            <input type="text" id="title" name="title" required>

            <label for="description">Descrição:</label>
            <textarea id="description" name="description" required></textarea>

            <label for="video-url">Link do vídeo (YouTube):</label>
            <input type="url" id="video-url" name="video-url" required>

            <button type="submit">Postar Raridade</button>
        </form>
    </section>

    <section id="raridades"></section>
        <h2>Raridades Postadas</h2>
        <div id="raridades-container">
            <!-- As raridades postadas pelos usuários aparecerão aqui -->
        </div>
    </section>

    <section id="login">
        <h2>Criar Conta</h2>
        <form id="login-form">
            <label for="username">Nome de usuário:</label>
            <input type="text" id="username" name="username" required>

            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>

            <label for="password">Senha:</label>
            <input type="password" id="password" name="password" required>

            <button type="submit">Criar Conta</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2024 Rede Vanguarda Arquivos</p>
    </footer>
</body>
</html>

