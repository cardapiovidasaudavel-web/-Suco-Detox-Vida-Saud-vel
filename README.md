# -Suco-Detox-Vida-Saud-vel
Suco Detox Vida Saudável
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Suco Detox Vida Saudável</title>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --olive: #556B2F;
            --beige: #F5F5DC;
            --terracota: #D2691E;
            --light-bg: #FDF6E3;
            --white: #FFFFFF;
            --shadow: 0 10px 30px rgba(85, 107, 47, 0.2);
            --shadow-hover: 0 15px 40px rgba(85, 107, 47, 0.3);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background: var(--light-bg);
            color: var(--olive);
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, var(--olive) 0%, #6B8E23 50%, var(--beige) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            color: var(--white);
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><radialGradient id="a" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="rgba(255,255,255,0.1)"/><stop offset="100%" stop-color="rgba(255,255,255,0)"/></radialGradient></defs><circle cx="20" cy="20" r="10" fill="url(%23a)"/><circle cx="80" cy="80" r="8" fill="url(%23a)"/><circle cx="40" cy="70" r="6" fill="url(%23a)"/></svg>') repeat;
            opacity: 0.5;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
        }

        .hero h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 700;
            margin-bottom: 1.5rem;
            text-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.5rem;
            font-weight: 400;
            margin-bottom: 3rem;
            opacity: 0.95;
        }

        .cta-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.75rem;
            background: var(--terracota);
            color: var(--white);
            padding: 1.25rem 2.5rem;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            box-shadow: var(--shadow);
        }

        .cta-btn:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
            background: #b8541a;
        }

        /* Benefits Section */
        .benefits {
            padding: 5rem 0;
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 4rem;
            color: var(--olive);
        }

        .benefit-columns {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            margin-top: 3rem;
        }

        .benefit-column {
            text-align: center;
            padding: 2rem;
        }

        .benefit-column i {
            font-size: 4rem;
            color: var(--terracota);
            margin-bottom: 1.5rem;
        }

        .benefit-column h3 {
            font-size: 2rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            color: var(--olive);
        }

        .benefit-list {
            list-style: none;
            text-align: left;
        }

        .benefit-list li {
            padding: 0.75rem 0;
            font-size: 1.1rem;
            position: relative;
            padding-left: 2rem;
        }

        .benefit-list li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--terracota);
            font-weight: bold;
            font-size: 1.2rem;
        }

        /* Pricing Section */
        .pricing {
            padding: 5rem 0;
            background: var(--beige);
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .price-card {
            background: var(--white);
            padding: 3rem 2rem;
            border-radius: 30px;
            text-align: center;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .price-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(90deg, var(--olive), var(--terracota));
        }

        .price-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .price-card h3 {
            font-size: 1.8rem;
            color: var(--olive);
            margin-bottom: 1rem;
        }

        .price {
            font-size: 3rem;
            font-weight: 700;
            color: var(--terracota);
            margin-bottom: 1.5rem;
        }

        .price-card ul {
            list-style: none;
            margin-bottom: 2rem;
        }

        .price-card ul li {
            padding: 0.5rem 0;
        }

        /* Chef Section */
        .chef {
            padding: 5rem 0;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .chef-image {
            border-radius: 30px;
            overflow: hidden;
            box-shadow: var(--shadow);
            height: 500px;
            background: linear-gradient(45deg, var(--olive), var(--terracota));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: var(--white);
        }

        .chef-content h2 {
            font-size: 2.5rem;
            color: var(--olive);
            margin-bottom: 1.5rem;
        }

        .chef-content p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        /* Footer CTA */
        .footer-cta {
            background: var(--olive);
            color: var(--white);
            text-align: center;
            padding: 4rem 0;
        }

        .footer-cta h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .container {
                padding: 0 1rem;
            }

            .benefit-columns,
            .chef {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.2rem;
            }

            .section-title {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>
    <!-- Hero -->
    <section class="hero">
        <div class="hero-content">
            <h1>Recupere sua leveza</h1>
            <p>Descubra o poder dos sucos detox e sopas naturais para desintoxicar o corpo e ganhar energia vital.</p>
            <a href="https://wa.me/5511999999999?text=Olá! Quero recuperar minha leveza com os sucos detox!" class="cta-btn" target="_blank">
                <i class="fab fa-whatsapp"></i>
                Peça seu Kit Agora
            </a>
        </div>
    </section>

    <!-- Benefits -->
    <section class="benefits">
        <div class="container">
            <h2 class="section-title">Benefícios dos Nossos Produtos</h2>
            <div class="benefit-columns">
                <div class="benefit-column">
                    <i class="fas fa-seedling"></i>
                    <h3>Sucos Detox</h3>
                    <ul class="benefit-list">
                        <li>Desintoxicação completa do organismo</li>
                        <li>Rico em vitaminas e antioxidantes</li>
                        <li>Aumenta a energia e disposição</li>
                        <li>Ajuda na perda de peso saudável</li>
                    </ul>
                </div>
                <div class="benefit-column">
                    <i class="fas fa-hotdog"></i>
                    <h3>Sopas Nutritivas</h3>
                    <ul class="benefit-list">
                        <li>Alto teor de fibras para saciedade</li>
                        <li>Baixas calorias, alto valor nutricional</li>
                        <li>Reforça o sistema imunológico</li>
                        <li>Perfeitas para o jantar leve</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing -->
    <section class="pricing">
        <div class="container">
            <h2 class="section-title">Escolha seu Kit</h2>
            <div class="pricing-grid">
                <div class="price-card">
                    <h3>Kit 5 Unidades</h3>
                    <div class="price">R$ 99,90</div>
                    <ul>
                        <li>5 Sucos Detox</li>
                        <li>Envio grátis</li>
                        <li>Receitas exclusivas</li>
                    </ul>
                    <a href="https://wa.me/5511999999999?text=Quero o Kit 5 por R$99,90!" class="cta-btn" target="_blank">Comprar Kit 5</a>
                </div>
                <div class="price-card">
                    <h3>Kit 10 Unidades</h3>
                    <div class="price">R$ 179,90</div>
                    <ul>
                        <li>10 Sucos + 5 Sopas</li>
                        <li>Envio grátis</li>
                        <li>Desconto de 10%</li>
                        <li>Suporte nutricional</li>
                    </ul>
                    <a href="https://wa.me/5511999999999?text=Quero o Kit 10 por R$179,90!" class="cta-btn" target="_blank">Comprar Kit 10</a>
                </div>
                <div class="price-card">
                    <h3>Kit 15 Unidades</h3>
                    <div class="price">R$ 249,90</div>
                    <ul>
                        <li>15 Sucos + 10 Sopas</li>
                        <li>Envio grátis</li>
                        <li>Desconto de 20%</li>
                        <li>1 Consulta grátis</li>
                    </ul>
                    <a href="https://wa.me/5511999999999?text=Quero o Kit 15 por R$249,90!" class="cta-btn" target="_blank">Comprar Kit 15</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Chef -->
    <section class="chef">
        <div class="container">
            <div class="chef-image">
                <i class="fas fa-user-chef"></i>
            </div>
            <div class="chef-content">
                <h2>Feito com Amor pela Chef</h2>
                <p>Chef Maria Silva, especialista em alimentação natural há 15 anos, cria cada receita com ingredientes orgânicos frescos. Sua paixão pela saúde é o coração da Vida Saudável.</p>
                <a href="https://wa.me/5511999999999?text=Olá Chef! Conte mais sobre as receitas!" class="cta-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    Fale com a Chef
                </a>
            </div>
        </div>
    </section>

    <!-- Footer CTA -->
    <section class="footer-cta">
        <div class="container">
            <h2>Pronto para Transformar sua Vida?</h2>
            <p>Comece hoje com nossos kits detox e sinta a diferença!</p>
            <a href="https://wa.me/5511999999999?text=Estou pronto para o detox! Qual kit?" class="cta-btn" target="_blank" style="background: var(--terracota);">
                <i class="fab fa-whatsapp"></i>
                Começar Agora
            </a>
        </div>
    </section>
</body>
</html>
