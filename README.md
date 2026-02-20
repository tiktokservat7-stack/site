# site
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Mon Site Fun</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow: hidden;
            background-color: #e2d4d4;
        }

        /* Arrière-plan flouté */
        .bg-blur {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('noFilter.webp') center center / cover no-repeat;
            filter: blur(8px);
            transform: scale(1.1); /* Évite les bords blancs dus au flou */
            z-index: -1;
        }

        .container {
            text-align: center;
            z-index: 1;
        }

        /* Cadre de l'image centrale style "bulle" */
        .image-frame {
            width: 500px; /* Plus large pour l'effet cinéma */
            height: 280px;
            margin: 0 auto 40px;
            border-radius: 40px;
            overflow: hidden;
            border: 4px solid #ff0e06; /* Bordure bleue claire */
            box-shadow: 0 10px 30px rgba(236, 40, 40, 0.5);
        }

        .image-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Style des boutons */
        .btn {
            display: block;
            width: 320px;
            margin: 15px auto;
            padding: 14px 0;
            font-size: 18px;
            font-weight: bold;
            color: #fff;
            border: none;
            border-radius: 8px; /* Moins arrondi pour le style bouton plat */
            text-decoration: none;
            transition: transform 0.2s, filter 0.2s;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .btn:hover {
            transform: scale(1.05);
            filter: brightness(1.1);
        }

        .discord-btn {
            background-color: #2b59a2; /* Bleu Discord foncé */
        }

        .roblox-btn {
            background-color: #2e9640; /* Vert Roblox */
        }

        .tiktok-btn {
            background-color: #111; /* Noir TikTok */
        }

        .youtube-btn {
            background-color: #ff0000; /* Rouge YouTube */
        }
    </style>
</head>
<body>

    <div class="bg-blur"></div>

    <div class="container">
        <div class="image-frame">
            <img src="https://i.postimg.cc/T3s5znBZ/no-Filter.webp" alt="Image de fond">
        </div>

        <a class="btn discord-btn" target="_blank" href="https://discord.gg/KN6eQWnV">Rejoindre mon server Discord</a>
        <a class="btn roblox-btn" target="_blank" href="https://www.roblox.com/games/88594285496536/Steal-a-brainrot-in-the-Forest">Aller sur mon Jeux</a>
        <a class="btn tiktok-btn" target="_blank" href="https://www.tiktok.com/@servat7">Aller sur TikTok</a>
        <a class="btn youtube-btn" target="_blank" href="https://www.youtube.com/">Aller sur YouTube</a>
    </div>

</body>
</html>
