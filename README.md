<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Silva Light</title>

<style>
    :root {
        --cor-primaria: #000;
        --cor-secundaria: #FFD700;
        --cor-destaque: #FFA500;
    }

    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: 'Arial', sans-serif;
        background: #ffffff;
        color: #000;
        overflow-x: hidden;
        min-height: 100vh;
    }

    /* Tela de abertura */
    #splash {
        position: fixed;
        top: 0; left: 0;
        width: 100%; height: 100%;
        background: #000;
        display: flex;
        justify-content: center;
        align-items: center;
        flex-direction: column;
        z-index: 1000;
        animation: fadeOut 2s ease 3s forwards;
    }

    #splash h1 {
        color: var(--cor-secundaria);
        font-size: 70px;
        letter-spacing: 8px;
        text-transform: uppercase;
        text-shadow: 0 0 20px rgba(255, 215, 0, 0.7);
        animation: brilho 2s infinite alternate;
    }

    @keyframes brilho {
        from { text-shadow: 0 0 10px rgba(255, 215, 0, 0.5); }
        to { text-shadow: 0 0 30px rgba(255, 215, 0, 1); }
    }

    @keyframes fadeOut {
        100% { opacity: 0; visibility: hidden; }
    }

    /* Header com título animado */
    .header-titulo {
        position: relative;
        background: linear-gradient(135deg, #1a1a1a 0%, #000 100%);
        padding: 30px 20px;
        text-align: center;
        overflow: hidden;
        min-height: 180px;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
    }

    .container-lampadas {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        display: flex;
        justify-content: space-around;
        align-items: center;
        padding: 0 20px;
    }

    .lampada {
        width: 40px;
        height: 60px;
        position: relative;
        opacity: 0.3;
        transition: all 0.5s ease;
    }

    .lampada.apagada {
        opacity: 0.1;
    }

    .lampada.acesa {
        opacity: 1;
        animation: piscar 1.5s infinite alternate;
    }

    .lampada .base {
        width: 15px;
        height: 10px;
        background: #666;
        border-radius: 3px;
        margin: 0 auto;
    }

    .lampada .bulbo {
        width: 25px;
        height: 35px;
        background: #f0f0f0;
        border-radius: 50% 50% 40% 40%;
        margin: 0 auto;
        position: relative;
        overflow: hidden;
    }

    .lampada.acesa .bulbo {
        background: #FFD700;
        box-shadow: 0 0 30px rgba(255, 215, 0, 0.8);
    }

    .lampada .brilho {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 80%;
        height: 80%;
        background: radial-gradient(circle, rgba(255,255,255,0.8) 0%, rgba(255,255,255,0) 70%);
        border-radius: 50%;
        opacity: 0;
    }

    .lampada.acesa .brilho {
        opacity: 0.7;
        animation: pulsar 1s infinite alternate;
    }

    @keyframes piscar {
        0%, 100% { transform: translateY(0) scale(1); }
        50% { transform: translateY(-5px) scale(1.05); }
    }

    @keyframes pulsar {
        0% { transform: translate(-50%, -50%) scale(0.8); opacity: 0.5; }
        100% { transform: translate(-50%, -50%) scale(1.2); opacity: 0.9; }
    }

    /* Título animado */
    .titulo-container {
        position: relative;
        z-index: 2;
        background: rgba(0, 0, 0, 0.7);
        padding: 20px 40px;
        border-radius: 15px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        margin-top: 10px;
    }

    .titulo-animado {
        font-size: 48px;
        color: #fff;
        text-transform: uppercase;
        letter-spacing: 4px;
        font-weight: 700;
        display: inline-block;
    }

    .letra {
        display: inline-block;
        transition: all 0.3s ease;
        position: relative;
    }

    .letra.piscando {
        animation: piscarLetra 1s infinite;
        color: var(--cor-secundaria);
        text-shadow: 0 0 15px rgba(255, 215, 0, 0.8);
    }

    @keyframes piscarLetra {
        0%, 100% { 
            opacity: 1;
            transform: scale(1);
            color: var(--cor-secundaria);
        }
        50% { 
            opacity: 0.7;
            transform: scale(1.1);
            color: #fff;
        }
    }

    .subtitulo {
        color: #ccc;
        font-size: 18px;
        margin-top: 10px;
        letter-spacing: 2px;
        animation: fadeIn 2s ease;
    }

    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    /* Área de detalhes do produto */
    #detalhes-produto {
        background: linear-gradient(135deg, #f8f8f8 0%, #e8e8e8 100%);
        padding: 25px;
        margin: 20px auto 30px;
        border-radius: 15px;
        max-width: 900px;
        border: 2px solid var(--cor-destaque);
        box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        display: none;
        transition: all 0.5s ease;
        position: relative;
        overflow: hidden;
    }

    #detalhes-produto.ativo {
        display: block;
        animation: slideDown 0.5s ease;
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    #detalhes-produto::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 5px;
        background: linear-gradient(90deg, var(--cor-destaque), var(--cor-secundaria), var(--cor-destaque));
        animation: brilhoBorda 3s infinite linear;
    }

    @keyframes brilhoBorda {
        0% { background-position: -100% 0; }
        100% { background-position: 200% 0; }
    }

    .detalhes-conteudo {
        display: flex;
        align-items: center;
        gap: 30px;
    }

    .detalhes-imagem {
        flex: 0 0 150px;
    }

    .detalhes-imagem img {
        width: 100%;
        height: auto;
        border-radius: 10px;
        box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    .detalhes-texto {
        flex: 1;
        text-align: left;
    }

    #produto-titulo {
        color: var(--cor-primaria);
        font-size: 28px;
        margin-bottom: 10px;
        text-transform: uppercase;
        letter-spacing: 1px;
    }

    #produto-descricao {
        color: #555;
        font-size: 16px;
        margin-bottom: 15px;
        line-height: 1.5;
    }

    #produto-preco {
        color: #e74c3c;
        font-size: 24px;
        font-weight: bold;
        margin-bottom: 5px;
    }

    #produto-promocao {
        color: #27ae60;
        font-size: 20px;
        font-weight: bold;
    }

    /* Container de produtos */
    .container-produtos {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 30px;
        margin: 40px auto;
        max-width: 1200px;
        padding: 0 20px;
    }

    /* Cards de produtos */
    .produto-card {
        width: 300px;
        border: 1px solid #ddd;
        border-radius: 15px;
        padding: 20px;
        background: white;
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        cursor: pointer;
        display: flex;
        flex-direction: column;
        align-items: center;
        position: relative;
        overflow: hidden;
    }

    .produto-card::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 5px;
        background: linear-gradient(90deg, var(--cor-destaque), var(--cor-secundaria));
    }

    .produto-card:hover {
        transform: translateY(-15px) scale(1.02);
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        border-color: var(--cor-destaque);
    }

    .produto-card:hover .luz-card {
        opacity: 0.3;
    }

    .luz-card {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: radial-gradient(circle at center, rgba(255, 215, 0, 0.1) 0%, rgba(255, 215, 0, 0) 70%);
        opacity: 0;
        transition: opacity 0.5s ease;
        pointer-events: none;
    }

    .produto-card h3 {
        margin: 15px 0 10px 0;
        font-size: 20px;
        color: #000;
        text-align: center;
        z-index: 1;
    }

    .produto-card .preco {
        color: #333;
        font-weight: bold;
        font-size: 18px;
        margin: 5px 0;
        z-index: 1;
    }

    .produto-card .preco-promocao {
        color: #27ae60;
        font-weight: bold;
        font-size: 16px;
        z-index: 1;
    }

    .produto-card img {
        width: 100%;
        height: 200px;
        object-fit: contain;
        border-radius: 10px;
        margin-bottom: 10px;
        transition: transform 0.5s ease;
        z-index: 1;
    }

    .produto-card:hover img {
        transform: scale(1.08);
    }

    /* Botão de compra principal */
    .botao-compra-principal {
        text-align: center;
        margin: 50px auto;
        padding: 0 20px;
    }

    .botao-compra-principal h2 {
        color: var(--cor-primaria);
        margin-bottom: 30px;
        font-size: 32px;
        text-transform: uppercase;
        letter-spacing: 2px;
    }

    .botao-whatsapp {
        background: linear-gradient(135deg, #25D366, #128C7E);
        color: white;
        border: none;
        padding: 20px 50px;
        font-size: 24px;
        border-radius: 12px;
        cursor: pointer;
        margin: 10px;
        transition: all 0.3s ease;
        font-weight: 700;
        letter-spacing: 1px;
        position: relative;
        overflow: hidden;
        display: inline-flex;
        align-items: center;
        gap: 15px;
        box-shadow: 0 10px 30px rgba(37, 211, 102, 0.3);
    }

    .botao-whatsapp::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
        transition: left 0.5s;
    }

    .botao-whatsapp:hover::before {
        left: 100%;
    }

    .botao-whatsapp:hover {
        transform: translateY(-5px) scale(1.05);
        box-shadow: 0 15px 40px rgba(37, 211, 102, 0.4);
        background: linear-gradient(135deg, #128C7E, #25D366);
    }

    .botao-whatsapp:active {
        transform: translateY(-2px);
    }

    .whatsapp-icon {
        font-size: 28px;
        animation: pulse 2s infinite;
    }

    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.1); }
    }

    /* Galeria */
    .galeria {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 30px;
        margin: 50px auto;
        max-width: 1200px;
        padding: 0 20px;
    }

    .item-galeria {
        width: 220px;
        text-align: center;
        transition: all 0.3s ease;
    }

    .item-galeria:hover {
        transform: translateY(-10px);
    }

    .item-galeria img {
        width: 100%;
        height: 180px;
        object-fit: contain;
        border-radius: 10px;
        border: 2px solid #eee;
        transition: all 0.3s ease;
        padding: 10px;
        background: white;
    }

    .item-galeria:hover img {
        border-color: var(--cor-destaque);
        box-shadow: 0 10px 20px rgba(0,0,0,0.1);
    }

    .item-galeria h3 {
        margin: 15px 0 5px 0;
        font-size: 16px;
        color: #333;
    }

    .item-galeria p {
        color: #e74c3c;
        font-weight: bold;
        font-size: 18px;
    }

    /* Informações de contato */
    .info-contato {
        background: linear-gradient(135deg, #f5f5f5 0%, #e8e8e8 100%);
        padding: 40px 20px;
        border-radius: 15px;
        margin: 40px auto;
        max-width: 800px;
        text-align: center;
        border: 2px solid var(--cor-destaque);
    }

    .info-contato h2 {
        color: var(--cor-primaria);
        margin-bottom: 20px;
        font-size: 28px;
    }

    .info-contato p {
        font-size: 18px;
        margin: 10px 0;
        color: #555;
    }

    /* Responsividade */
    @media (max-width: 992px) {
        .titulo-animado {
            font-size: 36px;
        }
        
        .container-lampadas {
            display: none;
        }
        
        .detalhes-conteudo {
            flex-direction: column;
            text-align: center;
        }
        
        .detalhes-imagem {
            flex: 0 0 auto;
            width: 150px;
        }
    }

    @media (max-width: 768px) {
        .titulo-animado {
            font-size: 28px;
        }
        
        .container-produtos {
            gap: 20px;
        }
        
        .produto-card {
            width: 100%;
            max-width: 350px;
        }
        
        .galeria {
            gap: 20px;
        }
        
        .item-galeria {
            width: 180px;
        }
        
        .botao-whatsapp {
            padding: 18px 30px;
            font-size: 20px;
        }
    }

    @media (max-width: 480px) {
        .titulo-animado {
            font-size: 22px;
            letter-spacing: 2px;
        }
        
        .subtitulo {
            font-size: 14px;
        }
        
        .botao-whatsapp {
            padding: 15px 20px;
            font-size: 18px;
        }
        
        .info-contato h2 {
            font-size: 24px;
        }
    }
</style>
</head>
<body>

<!-- Tela de abertura -->
<div id="splash">
    <h1>SILVA LIGHT</h1>
    <p style="color: #ccc; margin-top: 20px; animation: fadeIn 2s ease;">Iluminação Inteligente</p>
</div>

<!-- Header com título animado e lâmpadas -->
<header class="header-titulo">
    <div class="container-lampadas" id="lampadas-container">
        <!-- Lâmpadas serão geradas dinamicamente via JavaScript -->
    </div>
    
    <div class="titulo-container">
        <div class="titulo-animado" id="titulo-animado">
            SILVA LIGHT
        </div>
        <div class="subtitulo">Iluminação de Qualidade • Economia de Energia • 100% Original</div>
    </div>
</header>

<!-- Área de detalhes do produto -->
<section>
    <div id="detalhes-produto">
        <div class="detalhes-conteudo">
            <div class="detalhes-imagem">
                <img id="produto-imagem" src="" alt="Produto">
            </div>
            <div class="detalhes-texto">
                <h3 id="produto-titulo"></h3>
                <p id="produto-descricao"></p>
                <p id="produto-preco"></p>
                <p id="produto-promocao"></p>
            </div>
        </div>
    </div>
</section>

<!-- Seção de Produtos -->
<section id="secao-produtos">
    <h2 style="text-align: center; margin-bottom: 40px; font-size: 32px; color: #000; text-transform: uppercase; letter-spacing: 2px;">Nossos Produtos</h2>
    
    <div class="container-produtos">
        <!-- Produto 1 -->
        <div class="produto-card" onclick="mostrarDetalhes(
            'Lâmpada LED Bulbo 9W',
            'Economize até 80% de energia com nossa lâmpada LED Bulbo 9W. Vida útil de 25.000 horas. Ideal para residências e comércios.',
            'R$ 30,00 a unidade',
            'R$ 25,00 acima de 15 unidades',
            'https://m.media-amazon.com/images/I/61ecpdV9QpL._AC_UF894,1000_QL80_.jpg'
        )">
            <div class="luz-card"></div>
            <img src="https://m.media-amazon.com/images/I/61ecpdV9QpL._AC_UF894,1000_QL80_.jpg" alt="Lâmpada LED Bulbo">
            <h3>Lâmpada LED Bulbo 9W</h3>
            <p class="preco">R$ 30,00 a unidade</p>
            <p class="preco-promocao">R$ 25,00 acima de 15 unidades</p>
        </div>
        
        <!-- Produto 2 -->
        <div class="produto-card" onclick="mostrarDetalhes(
            'Kit Lâmpadas LED 50W',
            'Kit com 5 lâmpadas LED 50W - Ideal para iluminação residencial. Equivalente a lâmpadas incandescentes de 400W.',
            'R$ 30,00 a unidade',
            'R$ 25,00 acima de 15 unidades',
            'https://http2.mlstatic.com/D_NQ_NP_792693-MLB79817500174_102024-O.webp'
        )">
            <div class="luz-card"></div>
            <img src="https://http2.mlstatic.com/D_NQ_NP_792693-MLB79817500174_102024-O.webp" alt="Kit Lâmpadas LED">
            <h3>Kit Lâmpadas LED 50W</h3>
            <p class="preco">R$ 30,00 a unidade</p>
            <p class="preco-promocao">R$ 25,00 acima de 15 unidades</p>
        </div>
        
        <!-- Produto 3 -->
        <div class="produto-card" onclick="mostrarDetalhes(
            'Lâmpada LED Refletora',
            'Lâmpada LED Refletora 15W - Alta eficiência luminosa. Perfeita para iluminação de jardins, fachadas e áreas externas.',
            'R$ 30,00 a unidade',
            'R$ 25,00 acima de 15 unidades',
            'https://cdn.awsli.com.br/600x700/1079/1079314/produto/56262368/hb3-xwyuzd8t71.jpg'
        )">
            <div class="luz-card"></div>
            <img src="https://cdn.awsli.com.br/600x700/1079/1079314/produto/56262368/hb3-xwyuzd8t71.jpg" alt="Lâmpada LED Refletora">
            <h3>Lâmpada LED Refletora</h3>
            <p class="preco">R$ 30,00 a unidade</p>
            <p class="preco-promocao">R$ 25,00 acima de 15 unidades</p>
        </div>
    </div>
</section>

<!-- Botão de compra principal -->
<section class="botao-compra-principal">
    <h2>Faça Seu Pedido Agora!</h2>
    <button class="botao-whatsapp" onclick="comprar()">
        <span class="whatsapp-icon">💬</span>
        Comprar via WhatsApp
    </button>
</section>

<!-- Seção de Garantia -->
<section>
    <div style="text-align: center; padding: 60px 20px; background: linear-gradient(135deg, #1a1a1a, #000); color: white; border-radius: 15px; max-width: 1000px; margin: 0 auto;">
        <h2 style="color: var(--cor-secundaria); font-size: 36px; margin-bottom: 20px; text-transform: uppercase;">100% Originais</h2>
        <p style="font-size: 18px; max-width: 800px; margin: 0 auto; line-height: 1.6;">
            Nossos produtos são certificados, autênticos e garantem máxima durabilidade e economia de energia. 
            Garantia de 2 anos contra defeitos de fabricação.
        </p>
    </div>
</section>

<!-- Galeria -->
<section>
    <h2 style="text-align: center; margin: 60px 0 40px; font-size: 32px; color: #000; text-transform: uppercase; letter-spacing: 2px;">Galeria de Produtos</h2>
    
    <div class="galeria">
        <div class="item-galeria">
            <img src="https://m.media-amazon.com/images/I/61ecpdV9QpL._AC_UF894,1000_QL80_.jpg" alt="Lâmpada LED">
            <h3>Lâmpada LED Bulbo 9W</h3>
            <p>R$ 30,00</p>
        </div>
        
        <div class="item-galeria">
            <img src="https://http2.mlstatic.com/D_NQ_NP_792693-MLB79817500174_102024-O.webp" alt="Kit Lâmpadas">
            <h3>Kit 5 Lâmpadas LED</h3>
            <p>R$ 30,00</p>
        </div>
        
        <div class="item-galeria">
            <img src="https://cdn.awsli.com.br/600x700/1079/1079314/produto/56262368/hb3-xwyuzd8t71.jpg" alt="Lâmpada Refletora">
            <h3>Lâmpada Refletora 15W</h3>
            <p>R$ 30,00</p>
        </div>
    </div>
</section>

<!-- Informações de contato -->
<section class="info-contato">
    <h2>Entre em Contato</h2>
    <p><strong>Silva Light - Iluminação Inteligente</strong></p>
    <p>Atendimento via WhatsApp: (11) 99999-9999</p>
    <p>Horário de atendimento: Segunda a Sexta, 8h às 18h</p>
    <p style="margin-top: 20px; font-size: 16px; color: #777;">
        Aceitamos todas as formas de pagamento: PIX, cartão de crédito, débito e boleto bancário.
    </p>
</section>

<script>
// Animação das lâmpadas no título
function criarLampadas() {
    const container = document.getElementById('lampadas-container');
    const numLampadas = Math.floor(window.innerWidth / 60); // Ajusta quantidade conforme tela
    
    for (let i = 0; i < numLampadas; i++) {
        const lampada = document.createElement('div');
        lampada.className = 'lampada apagada';
        lampada.innerHTML = `
            <div class="base"></div>
            <div class="bulbo">
                <div class="brilho"></div>
            </div>
        `;
        container.appendChild(lampada);
    }
    
    // Animar lâmpadas
    setInterval(() => {
        const lampadas = document.querySelectorAll('.lampada');
        const randomIndex = Math.floor(Math.random() * lampadas.length);
        
        // Apaga todas as lâmpadas
        lampadas.forEach(l => {
            l.classList.remove('acesa');
            l.classList.add('apagada');
        });
        
        // Acende algumas aleatoriamente
        for (let i = 0; i < 3; i++) {
            const idx = (randomIndex + i) % lampadas.length;
            lampadas[idx].classList.remove('apagada');
            lampadas[idx].classList.add('acesa');
        }
    }, 800);
}

// Animação das letras piscando
function animarTitulo() {
    const titulo = document.getElementById('titulo-animado');
    const texto = titulo.textContent;
    titulo.innerHTML = '';
    
    for (let i = 0; i < texto.length; i++) {
        const letra = document.createElement('span');
        letra.className = 'letra';
        letra.textContent = texto[i];
        titulo.appendChild(letra);
        
        // Adiciona espaço se não for o último caractere
        if (texto[i] === ' ' && i < texto.length - 1) {
            const espaco = document.createElement('span');
            espaco.textContent = ' ';
            titulo.appendChild(espaco);
        }
    }
    
    // Faz letras piscarem aleatoriamente
    setInterval(() => {
        const letras = document.querySelectorAll('.letra');
        letras.forEach(l => l.classList.remove('piscando'));
        
        // Escolhe 2-3 letras para piscar
        const numPiscando = 2 + Math.floor(Math.random() * 2);
        for (let i = 0; i < numPiscando; i++) {
            const randomIndex = Math.floor(Math.random() * letras.length);
            letras[randomIndex].classList.add('piscando');
        }
    }, 1000);
}

// Mostrar detalhes do produto
function mostrarDetalhes(titulo, descricao, preco, promocao, imagem) {
    const detalhesDiv = document.getElementById('detalhes-produto');
    const produtoTitulo = document.getElementById('produto-titulo');
    const produtoDescricao = document.getElementById('produto-descricao');
    const produtoPreco = document.getElementById('produto-preco');
    const produtoPromocao = document.getElementById('produto-promocao');
    const produtoImagem = document.getElementById('produto-imagem');
    
    // Atualiza os detalhes
    produtoTitulo.textContent = titulo;
    produtoDescricao.textContent = descricao;
    produtoPreco.textContent = preco;
    produtoPromocao.textContent = promocao;
    produtoImagem.src = imagem;
    
    // Mostra a área de detalhes com animação
    detalhesDiv.classList.add('ativo');
    
    // Rola para o topo para mostrar os detalhes
    window.scrollTo({
        top: 0,
        behavior: 'smooth'
    });
}

// Comprar via WhatsApp
function comprar() {
    const telefone = "5511996983189";
    const mensagem = "Olá! Gostaria de comprar produtos Silva Light. Poderia me ajudar?";
    window.open(`https://wa.me/${telefone}?text=${encodeURIComponent(mensagem)}`, '_blank');
}

// Inicializar quando a página carregar
document.addEventListener('DOMContentLoaded', function() {
    criarLampadas();
    animarTitulo();
    
    // Remove a tela de splash após o tempo determinado
    setTimeout(function() {
        const splash = document.getElementById('splash');
        splash.style.display = 'none';
    }, 4000);
    
    // Fecha os detalhes se clicar fora
    document.addEventListener('click', function(event) {
        const detalhesDiv = document.getElementById('detalhes-produto');
        if (!event.target.closest('.produto-card') && 
            !event.target.closest('#detalhes-produto') &&
            !event.target.closest('button')) {
            detalhesDiv.classList.remove('ativo');
        }
    });
    
    // Animação de entrada dos produtos
    setTimeout(() => {
        const cards = document.querySelectorAll('.produto-card');
        cards.forEach((card, index) => {
            setTimeout(() => {
                card.style.opacity = '0';
                card.style.transform = 'translateY(30px)';
                card.style.display = 'flex';
                
                setTimeout(() => {
                    card.style.transition = 'opacity 0.8s ease, transform 0.8s ease';
                    card.style.opacity = '1';
                    card.style.transform = 'translateY(0)';
                }, 100);
            }, index * 200);
        });
    }, 500);
});

// Ajustar lâmpadas ao redimensionar a janela
window.addEventListener('resize', criarLampadas);
</script>

</body>
</html>
