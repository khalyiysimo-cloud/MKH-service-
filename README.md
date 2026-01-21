# MKH-service-
digital service
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Digital Marketing Agency</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background: #f5f7fa;
            color: #333;
        }
        header {
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }
        header h1 {
            margin-bottom: 10px;
            font-size: 40px;
        }
        header p {
            font-size: 18px;
            opacity: 0.9;
        }
        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 12px 30px;
            background: #ff9800;
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
        }
        section {
            padding: 60px 20px;
            max-width: 1100px;
            margin: auto;
        }
        .services, .portfolio {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .box {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
            text-align: center;
        }
        .box h3 {
            margin-bottom: 10px;
            color: #2c5364;
        }
        .about {
            text-align: center;
        }
        .contact {
            background: #203a43;
            color: white;
            border-radius: 15px;
        }
        form input, form textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            border: none;
            border-radius: 5px;
        }
        form button {
            width: 100%;
            padding: 12px;
            background: #ff9800;
            border: none;
            color: white;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: #0f2027;
            color: white;
            font-size: 14px;
        }
    </style>
</head>
<body>

<header>
    <h1>Digital Marketing Agency</h1>
    <p>Boostez votre business avec le marketing digital</p>
    <a href="#contact" class="btn">Contactez-nous</a>
</header>

<section>
    <h2 style="text-align:center;">Nos Services</h2>
    <div class="services">
        <div class="box">
            <h3>SEO</h3>
            <p>Optimisation pour moteurs de recherche et trafic organique.</p>
        </div>
        <div class="box">
            <h3>Social Media</h3>
            <p>Gestion et publicité sur Facebook, Instagram et TikTok.</p>
        </div>
        <div class="box">
            <h3>Publicité Ads</h3>
            <p>Google Ads & Facebook Ads pour plus de ventes.</p>
        </div>
    </div>
</section>

<section>
    <h2 style="text-align:center;">Portfolio</h2>
    <div class="portfolio">
        <div class="box">
            <h3>Projet E-commerce</h3>
            <p>+300% de ventes en 3 mois.</p>
        </div>
        <div class="box">
            <h3>Business Local</h3>
            <p>Top 1 Google Maps.</p>
        </div>
        <div class="box">
            <h3>Brand Personnel</h3>
            <p>+50K abonnés Instagram.</p>
        </div>
    </div>
</section>

<section class="about">
    <h2>À propos de nous</h2>
    <p>
        Nous sommes une agence spécialisée en marketing digital,
        aidant les entreprises à grandir en ligne avec des stratégies efficaces.
    </p>
</section>

<section id="contact" class="contact">
    <h2 style="text-align:center;">Contact</h2>
    <form>
        <input type="text" placeholder="Votre nom" required>
        <input type="email" placeholder="Email" required>
        <textarea rows="5" placeholder="Votre message"></textarea>
        <button type="submit">Envoyer</button>
    </form>
</section>

<footer>
    © 2026 Digital Marketing Agency – Tous droits réservés
</footer>

</body>
</html>
