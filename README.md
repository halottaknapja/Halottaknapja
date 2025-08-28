 <!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Halottak napi koszorúk és tálak - Békéscsaba</title>
    <style>
        /* Alap stílusok */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }

        header {
            background-color: #444;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        header h1 {
            margin: 0;
        }

        nav {
            background-color: #666;
            display: flex;
            justify-content: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            padding: 15px 20px;
            display: block;
        }

        nav a:hover {
            background-color: #555;
        }

        section {
            padding: 40px 20px;
            max-width: 1000px;
            margin: auto;
        }

        h2 {
            text-align: center;
            margin-bottom: 30px;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .product {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
            text-align: center;
        }

        .product img {
            max-width: 100%;
            border-radius: 6px;
        }

        .product h3 {
            margin: 15px 0 10px;
        }

        .product p {
            margin: 0 0 10px;
        }

        footer {
            background-color: #444;
            color: white;
            text-align: center;
            padding: 20px 10px;
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border-radius: 4px;
            border: 1px solid #ccc;
        }

        .contact-form button {
            padding: 10px 20px;
            border: none;
            background-color: #444;
            color: white;
            border-radius: 4px;
            cursor: pointer;
        }

        .contact-form button:hover {
            background-color: #333;
        }

        @media (max-width: 600px) {
            nav {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

<header>
    <h1>Halottak napi koszorúk és tálak</h1>
    <p>Békéscsabai piac – szeretettel készített díszek szeretteinknek</p>
</header>

<nav>
    <a href="#products">Termékek</a>
    <a href="#about">Rólunk</a>
    <a href="#contact">Kapcsolat</a>
</nav>

<section id="about">
    <h2>Rólunk</h2>
    <p>Üdvözöljük! Halottak Napjára kínálunk szépen, szeretettel készített koszorúkat és népszerű Halottaknapi tálakat. Termékeink stabilak, időtállóak, és megfizethető árúak, hogy szeretteink emlékét méltó módon ápolhassuk. Kicsi tál: 1500 Ft, nagy tál: 2500 Ft. Többféle koszorú közül választhat, mindet gondosan készítjük.</p>
</section>

<section id="products">
    <h2>Termékeink</h2>
    <div class="products">
        <div class="product">
            <img src="https://via.placeholder.com/250x150.png?text=Koszorú+1" alt="Koszorú 1">
            <h3>Koszorú 1</h3>
            <p>Elegáns, klasszikus koszorú piros és fehér virágokkal.</p>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/250x150.png?text=Koszorú+2" alt="Koszorú 2">
            <h3>Koszorú 2</h3>
            <p>Tömött zöld alapon színes virágokkal, tartós kivitel.</p>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/250x150.png?text=Halottaknapi+Tál" alt="Halottaknapi Tál">
            <h3>Halottaknapi Tál</h3>
            <p>Nehéz gipsz alap, szélnek ellenálló. Kicsi: 1500 Ft, nagy: 2500 Ft.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Kapcsolat / Rendelés</h2>
    <p>Keressen minket a békéscsabai piacon, vagy írjon üzenetet az alábbi űrlapon keresztül:</p>
    <form class="contact-form">
        <input type="text" name="name" placeholder="Név" required>
        <input type="email" name="email" placeholder="E-mail" required>
        <textarea name="message" rows="5" placeholder="Üzenet / Rendelés részletei" required></textarea>
        <button type="submit">Küldés</button>
    </form>
</section>

<footer>
    <p>&copy; 2025 Halottak napi koszorúk és tálak – Békéscsaba</p>
</footer>

</body>
</html>
