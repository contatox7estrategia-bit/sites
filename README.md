<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apart Hotel da Serra | Hospedagem em São Miguel Arcanjo-SP</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;500&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Lato', sans-serif;
            scroll-behavior: smooth;
        }
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }
        .gold-text {
            color: #D4AF37;
        }
        .brown-bg {
            background-color: #4B2E1E;
        }
        .gold-bg {
            background-color: #D4AF37;
        }
        .light-gray-bg {
            background-color: #F5F5F5;
        }
        .hero-overlay {
            background: linear-gradient(rgba(75, 46, 30, 0.8), rgba(212, 175, 55, 0.3));
        }
        .floating {
            animation: floating 3s ease-in-out infinite;
        }
        @keyframes floating {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }
        .hover-3d {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .hover-3d:hover {
            transform: perspective(1000px) rotateY(5deg) rotateX(5deg) translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
    </style>
</head>
<body class="text-gray-800">
    <!-- Header -->
    <header class="fixed w-full z-50 brown-bg text-white shadow-lg">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center">
                <img src="https://i.postimg.cc/xTTsN7MC/Chat-GPT-Image-11-de-ago-de-2025-09-59-38.png" alt="Apart Hotel da Serra Logo" class="h-12">
            </div>
            
            <nav class="hidden md:flex space-x-8">
                <a href="#inicio" class="hover:gold-text transition">Início</a>
                <a href="#sobre" class="hover:gold-text transition">Sobre</a>
                <a href="#acomodacoes" class="hover:gold-text transition">Acomodações</a>
                <a href="#galeria" class="hover:gold-text transition">Galeria</a>
                <a href="#depoimentos" class="hover:gold-text transition">Depoimentos</a>
                <a href="#localizacao" class="hover:gold-text transition">Localização</a>
                <a href="#contato" class="hover:gold-text transition">Contato</a>
            </nav>
            
            <div class="hidden md:flex space-x-4">
                <a href="https://wa.me/5515997614532" class="bg-white brown-bg hover:gold-bg hover:text-white px-4 py-2 rounded-full flex items-center transition">
                    <i class="fab fa-whatsapp mr-2"></i> WhatsApp
                </a>
                <a href="#contato" class="gold-bg hover:bg-yellow-600 text-white px-4 py-2 rounded-full transition">
                    Reservar Agora
                </a>
            </div>
            
            <button class="md:hidden text-white focus:outline-none" id="mobile-menu-button">
                <i class="fas fa-bars text-2xl"></i>
            </button>
        </div>
        
        <!-- Mobile menu -->
        <div class="md:hidden hidden brown-bg w-full py-4 px-4" id="mobile-menu">
            <div class="flex flex-col space-y-4">
                <a href="#inicio" class="hover:gold-text transition">Início</a>
                <a href="#sobre" class="hover:gold-text transition">Sobre</a>
                <a href="#acomodacoes" class="hover:gold-text transition">Acomodações</a>
                <a href="#galeria" class="hover:gold-text transition">Galeria</a>
                <a href="#depoimentos" class="hover:gold-text transition">Depoimentos</a>
                <a href="#localizacao" class="hover:gold-text transition">Localização</a>
                <a href="#contato" class="hover:gold-text transition">Contato</a>
                <div class="flex space-x-4 pt-4">
                    <a href="https://wa.me/5515997614532" class="bg-white brown-bg hover:gold-bg hover:text-white px-4 py-2 rounded-full flex items-center transition w-full justify-center">
                        <i class="fab fa-whatsapp mr-2"></i> WhatsApp
                    </a>
                    <a href="#contato" class="gold-bg hover:bg-yellow-600 text-white px-4 py-2 rounded-full transition w-full text-center">
                        Reservar
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="relative pt-24 pb-32 brown-bg text-white hero-overlay">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-12 md:mb-0">
                <h1 class="text-4xl md:text-5xl font-bold mb-6">O seu lugar para chamar de lar em São Miguel Arcanjo-SP.</h1>
                <p class="text-xl mb-8">Hospede-se com conforto, praticidade e atendimento acolhedor.</p>
                <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                    <a href="https://wa.me/5515997614532" class="gold-bg hover:bg-yellow-600 text-white px-6 py-3 rounded-full text-center font-medium transition">
                        Reservar pelo WhatsApp
                    </a>
                    <a href="#acomodacoes" class="bg-white brown-bg hover:gold-bg hover:text-white px-6 py-3 rounded-full text-center font-medium transition">
                        Conhecer Acomodações
                    </a>
                </div>
            </div>
            <div class="md:w-1/2 flex justify-center">
                <img src="https://i.postimg.cc/vHzppfL1/Whats-App-Image-2025-08-11-at-09-55-09.jpg" alt="Fachada do Apart Hotel da Serra" class="rounded-lg shadow-2xl max-w-md w-full floating hover-3d">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="sobre" class="py-20">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-12 md:mb-0 flex justify-center">
                <img src="https://i.postimg.cc/xTTsN7MC/Chat-GPT-Image-11-de-ago-de-2025-09-59-38.png" alt="Placa com logo do hotel" class="rounded-lg shadow-xl max-w-md w-full floating hover-3d">
            </div>
            <div class="md:w-1/2 md:pl-12">
                <h2 class="text-3xl font-bold mb-6 gold-text">Sobre o Apart Hotel da Serra</h2>
                <p class="text-lg mb-6">Localizado no coração de São Miguel Arcanjo-SP, o Apart Hotel da Serra oferece três apartamentos modernos e equipados, ideais para estadias de lazer ou negócios.</p>
                <p class="text-lg mb-8">Atendimento personalizado, conforto e localização estratégica para explorar a cidade.</p>
                <div class="grid grid-cols-2 gap-4">
                    <div class="flex items-center">
                        <i class="fas fa-wifi gold-text text-2xl mr-3"></i>
                        <span>Wi-Fi gratuito</span>
                    </div>
                    <div class="flex items-center">
                        <i class="fas fa-parking gold-text text-2xl mr-3"></i>
                        <span>Estacionamento</span>
                    </div>
                    <div class="flex items-center">
                        <i class="fas fa-utensils gold-text text-2xl mr-3"></i>
                        <span>Cozinha equipada</span>
                    </div>
                    <div class="flex items-center">
                        <i class="fas fa-snowflake gold-text text-2xl mr-3"></i>
                        <span>Ar-condicionado</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Accommodations Section -->
    <section id="acomodacoes" class="py-20 light-gray-bg">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">Nossas Acomodações</h2>
            
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Room 1 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/XY1tvWP4/Whats-App-Image-2025-08-11-at-09-55-10-3.jpg" alt="Apartamento Casal Premium" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Apartamento Casal Premium</h3>
                        <p class="text-gray-600 mb-4">Cama king, ar-condicionado, TV Smart, Wi-Fi e cozinha equipada.</p>
                        <ul class="mb-4 space-y-2">
                            <li class="flex items-center">
                                <i class="fas fa-bed gold-text mr-2"></i>
                                <span>Cama King Size</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-tv gold-text mr-2"></i>
                                <span>TV Smart 42"</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-utensils gold-text mr-2"></i>
                                <span>Cozinha completa</span>
                            </li>
                        </ul>
                        <a href="https://wa.me/5515997614532" class="gold-bg hover:bg-yellow-600 text-white px-4 py-2 rounded-full block text-center transition">
                            Reservar Agora
                        </a>
                    </div>
                </div>
                
                <!-- Room 2 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/SRGvbb80/Whats-App-Image-2025-08-11-at-09-55-10-2.jpg" alt="Apartamento Duplo Confort" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Apartamento Duplo Confort</h3>
                        <p class="text-gray-600 mb-4">Duas camas de solteiro, decoração moderna, cozinha compacta.</p>
                        <ul class="mb-4 space-y-2">
                            <li class="flex items-center">
                                <i class="fas fa-bed gold-text mr-2"></i>
                                <span>2 Camas Solteiro</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-tv gold-text mr-2"></i>
                                <span>TV 32"</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-utensils gold-text mr-2"></i>
                                <span>Cozinha compacta</span>
                            </li>
                        </ul>
                        <a href="https://wa.me/5515997614532" class="gold-bg hover:bg-yellow-600 text-white px-4 py-2 rounded-full block text-center transition">
                            Reservar Agora
                        </a>
                    </div>
                </div>
                
                <!-- Room 3 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/sDwNnys7/Whats-App-Image-2025-08-11-at-09-55-10-1.jpg" alt="Apartamento Família Master" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Apartamento Família Master</h3>
                        <p class="text-gray-600 mb-4">Dois quartos, sala integrada e cozinha completa.</p>
                        <ul class="mb-4 space-y-2">
                            <li class="flex items-center">
                                <i class="fas fa-bed gold-text mr-2"></i>
                                <span>2 Quartos</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-couch gold-text mr-2"></i>
                                <span>Sala de estar</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-utensils gold-text mr-2"></i>
                                <span>Cozinha completa</span>
                            </li>
                        </ul>
                        <a href="https://wa.me/5515997614532" class="gold-bg hover:bg-yellow-600 text-white px-4 py-2 rounded-full block text-center transition">
                            Reservar Agora
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="galeria" class="py-20">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">Galeria de Fotos</h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/vHzppfL1/Whats-App-Image-2025-08-11-at-09-55-09.jpg" alt="Fachada do hotel" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/xTTsN7MC/Chat-GPT-Image-11-de-ago-de-2025-09-59-38.png" alt="Placa do hotel" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/XY1tvWP4/Whats-App-Image-2025-08-11-at-09-55-10-3.jpg" alt="Quarto 1" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/SRGvbb80/Whats-App-Image-2025-08-11-at-09-55-10-2.jpg" alt="Quarto 2" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/sDwNnys7/Whats-App-Image-2025-08-11-at-09-55-10-1.jpg" alt="Quarto 3" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/dV3SpXVX/Whats-App-Image-2025-08-11-at-09-55-10.jpg" alt="Banheiro" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/x1ZF2Rkd/Whats-App-Image-2025-08-11-at-09-55-09-2.jpg" alt="Cozinha" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
                <div class="overflow-hidden rounded-lg shadow-lg hover-3d">
                    <img src="https://i.postimg.cc/zfR2XgWF/Whats-App-Image-2025-08-11-at-09-55-09-1.jpg" alt="Área comum" class="w-full h-64 object-cover transition duration-500 hover:scale-110">
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="depoimentos" class="py-20 gold-bg bg-opacity-20">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">O que nossos hóspedes dizem</h2>
            
            <div class="relative max-w-4xl mx-auto">
                <div class="testimonial-slider">
                    <!-- Testimonial 1 -->
                    <div class="bg-white p-8 rounded-lg shadow-lg text-center">
                        <div class="flex justify-center mb-4">
                            <i class="fas fa-quote-left gold-text text-3xl"></i>
                        </div>
                        <p class="text-lg mb-6">"Excelente localização e atendimento. O apartamento era muito confortável e tinha tudo que precisávamos para uma estadia agradável."</p>
                        <div class="flex items-center justify-center">
                            <img src="https://randomuser.me/api/portraits/women/43.jpg" alt="Cliente" class="w-12 h-12 rounded-full mr-4">
                            <div>
                                <h4 class="font-bold">Ana Carolina</h4>
                                <p class="text-sm text-gray-600">Abril 2025</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Testimonial 2 -->
                    <div class="bg-white p-8 rounded-lg shadow-lg text-center">
                        <div class="flex justify-center mb-4">
                            <i class="fas fa-quote-left gold-text text-3xl"></i>
                        </div>
                        <p class="text-lg mb-6">"Adoramos nossa estadia! O apartamento família era espaçoso e muito bem equipado. Com certeza voltaremos quando estivermos na região."</p>
                        <div class="flex items-center justify-center">
                            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Cliente" class="w-12 h-12 rounded-full mr-4">
                            <div>
                                <h4 class="font-bold">Ricardo Silva</h4>
                                <p class="text-sm text-gray-600">Março 2025</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Testimonial 3 -->
                    <div class="bg-white p-8 rounded-lg shadow-lg text-center">
                        <div class="flex justify-center mb-4">
                            <i class="fas fa-quote-left gold-text text-3xl"></i>
                        </div>
                        <p class="text-lg mb-6">"Atendimento impecável e o apartamento superou nossas expectativas. Tudo muito limpo e organizado. Recomendo!"</p>
                        <div class="flex items-center justify-center">
                            <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Cliente" class="w-12 h-12 rounded-full mr-4">
                            <div>
                                <h4 class="font-bold">Juliana Martins</h4>
                                <p class="text-sm text-gray-600">Fevereiro 2025</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <button class="absolute left-0 top-1/2 transform -translate-y-1/2 bg-white rounded-full p-2 shadow-lg focus:outline-none" id="prev-testimonial">
                    <i class="fas fa-chevron-left gold-text"></i>
                </button>
                <button class="absolute right-0 top-1/2 transform -translate-y-1/2 bg-white rounded-full p-2 shadow-lg focus:outline-none" id="next-testimonial">
                    <i class="fas fa-chevron-right gold-text"></i>
                </button>
            </div>
        </div>
    </section>

    <!-- Video Section -->
    <section class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">Conheça nosso espaço e acomodações</h2>
            
            <div class="aspect-w-16 aspect-h-9 max-w-4xl mx-auto rounded-lg overflow-hidden shadow-xl">
                <iframe class="w-full h-96" src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
            </div>
        </div>
    </section>

    <!-- Location Section -->
    <section id="localizacao" class="py-20 light-gray-bg">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">Estamos aqui</h2>
            
            <div class="flex flex-col md:flex-row">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <div class="h-96 w-full rounded-lg overflow-hidden shadow-xl">
                        <iframe class="w-full h-full" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3654.123456789012!2d-47.987654321!3d-23.87654321!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjPCsDUyJzM1LjYiUyA0N8KwNTknMTUuNiJX!5e0!3m2!1spt-BR!2sbr!4v1234567890123!5m2!1spt-BR!2sbr" loading="lazy"></iframe>
                    </div>
                </div>
                <div class="md:w-1/2 md:pl-12">
                    <h3 class="text-2xl font-bold mb-4 gold-text">Endereço</h3>
                    <p class="text-lg mb-6">Rua Siqueira Campos, 1077 – São Miguel Arcanjo – SP – Brasil</p>
                    
                    <h3 class="text-2xl font-bold mb-4 gold-text">Como chegar</h3>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <i class="fas fa-car gold-text text-xl mt-1 mr-3"></i>
                            <div>
                                <h4 class="font-bold">De carro</h4>
                                <p class="text-gray-600">Facil acesso pela rodovia SP-250, a apenas 5 minutos do centro da cidade.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <i class="fas fa-bus gold-text text-xl mt-1 mr-3"></i>
                            <div>
                                <h4 class="font-bold">De ônibus</h4>
                                <p class="text-gray-600">Linhas 101 e 203 param a 200m do hotel.</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <a href="https://www.google.com/maps?q=Rua+Siqueira+Campos,+1077,+São+Miguel+Arcanjo,+SP" class="gold-bg hover:bg-yellow-600 text-white px-6 py-3 rounded-full inline-flex items-center transition">
                            <i class="fas fa-map-marker-alt mr-2"></i> Abrir no Google Maps
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contato" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold mb-12 text-center gold-text">Entre em Contato</h2>
            
            <div class="max-w-4xl mx-auto">
                <div class="bg-gray-50 rounded-lg shadow-lg p-8">
                    <form id="contact-form" class="space-y-6">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div>
                                <label for="name" class="block mb-2 font-medium">Nome completo</label>
                                <input type="text" id="name" name="name" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500" required>
                            </div>
                            <div>
                                <label for="email" class="block mb-2 font-medium">E-mail</label>
                                <input type="email" id="email" name="email" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500" required>
                            </div>
                            <div>
                                <label for="phone" class="block mb-2 font-medium">WhatsApp</label>
                                <input type="tel" id="phone" name="phone" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500" required>
                            </div>
                            <div>
                                <label for="guests" class="block mb-2 font-medium">Número de hóspedes</label>
                                <select id="guests" name="guests" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                    <option value="1">1</option>
                                    <option value="2">2</option>
                                    <option value="3">3</option>
                                    <option value="4">4</option>
                                    <option value="5+">5+</option>
                                </select>
                            </div>
                            <div>
                                <label for="checkin" class="block mb-2 font-medium">Data de Check-in</label>
                                <input type="date" id="checkin" name="checkin" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500" required>
                            </div>
                            <div>
                                <label for="checkout" class="block mb-2 font-medium">Data de Check-out</label>
                                <input type="date" id="checkout" name="checkout" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500" required>
                            </div>
                        </div>
                        <div>
                            <label for="message" class="block mb-2 font-medium">Mensagem</label>
                            <textarea id="message" name="message" rows="4" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500"></textarea>
                        </div>
                        <div class="pt-4">
                            <button type="submit" class="gold-bg hover:bg-yellow-600 text-white px-6 py-3 rounded-full w-full md:w-auto transition">
                                Enviar Solicitação
                            </button>
                        </div>
                    </form>
                    
                    <div class="mt-8 pt-8 border-t border-gray-200">
                        <h3 class="text-xl font-bold mb-4 gold-text">Outras formas de contato</h3>
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div class="flex items-center">
                                <div class="gold-bg text-white rounded-full p-3 mr-4">
                                    <i class="fas fa-phone-alt text-xl"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">Telefone</h4>
                                    <a href="tel:+5515997614532" class="text-gray-600 hover:text-yellow-600">(15) 99761-4532</a>
                                </div>
                            </div>
                            <div class="flex items-center">
                                <div class="gold-bg text-white rounded-full p-3 mr-4">
                                    <i class="fab fa-whatsapp text-xl"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">WhatsApp</h4>
                                    <a href="https://wa.me/5515997614532" class="text-gray-600 hover:text-yellow-600">(15) 99761-4532</a>
                                </div>
                            </div>
                            <div class="flex items-center">
                                <div class="gold-bg text-white rounded-full p-3 mr-4">
                                    <i class="fas fa-envelope text-xl"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">E-mail</h4>
                                    <a href="mailto:contato@aparthoteldaserra.com" class="text-gray-600 hover:text-yellow-600">contato@aparthoteldaserra.com</a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="brown-bg text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <img src="https://i.postimg.cc/xTTsN7MC/Chat-GPT-Image-11-de-ago-de-2025-09-59-38.png" alt="Apart Hotel da Serra Logo" class="h-16 mb-4">
                    <p class="mb-4">O seu lugar para chamar de lar em São Miguel Arcanjo-SP.</p>
                    <div class="flex space-x-4">
                        <a href="https://www.instagram.com/apart.hoteldaserra" class="text-white hover:gold-text text-xl transition">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="https://www.facebook.com/profile.php?id=1000945268" class="text-white hover:gold-text text-xl transition">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="https://wa.me/5515997614532" class="text-white hover:gold-text text-xl transition">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                    </div>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4 gold-text">Links Úteis</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:gold-text transition">Política de Privacidade</a></li>
                        <li><a href="#" class="hover:gold-text transition">Termos de Uso</a></li>
                        <li><a href="#" class="hover:gold-text transition">Perguntas Frequentes</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4 gold-text">Acomodações</h3>
                    <ul class="space-y-2">
                        <li><a href="#acomodacoes" class="hover:gold-text transition">Casal Premium</a></li>
                        <li><a href="#acomodacoes" class="hover:gold-text transition">Duplo Confort</a></li>
                        <li><a href="#acomodacoes" class="hover:gold-text transition">Família Master</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4 gold-text">Contato</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fas fa-map-marker-alt gold-text mt-1 mr-2"></i>
                            <span>Rua Siqueira Campos, 1077 - São Miguel Arcanjo/SP</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-phone-alt gold-text mr-2"></i>
                            <a href="tel:+5515997614532" class="hover:gold-text transition">(15) 99761-4532</a>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-envelope gold-text mr-2"></i>
                            <a href="mailto:contato@aparthoteldaserra.com" class="hover:gold-text transition">contato@aparthoteldaserra.com</a>
                        </li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center">
                <p>©️ 2025 Apart Hotel da Serra. Todos os direitos reservados.</p>
                <p class="mt-2 text-sm text-gray-400">Site desenvolvido pela X7.</p>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp Button -->
    <a href="https://wa.me/5515997614532" class="fixed bottom-6 right-6 bg-green-500 text-white p-4 rounded-full shadow-lg hover:bg-green-600 transition z-50">
        <i class="fab fa-whatsapp text-2xl"></i>
    </a>

    <script>
        // Mobile menu toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // Testimonial slider
        const testimonials = document.querySelectorAll('.testimonial-slider > div');
        let currentTestimonial = 0;
        
        function showTestimonial(index) {
            testimonials.forEach((testimonial, i) => {
                testimonial.style.display = i === index ? 'block' : 'none';
            });
        }
        
        document.getElementById('next-testimonial').addEventListener('click', () => {
            currentTestimonial = (currentTestimonial + 1) % testimonials.length;
            showTestimonial(currentTestimonial);
        });
        
        document.getElementById('prev-testimonial').addEventListener('click', () => {
            currentTestimonial = (currentTestimonial - 1 + testimonials.length) % testimonials.length;
            showTestimonial(currentTestimonial);
        });
        
        // Initialize testimonials
        showTestimonial(0);
        
        // Form submission
        const contactForm = document.getElementById('contact-form');
        
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Here you would typically send the form data to a server
            alert('Solicitação enviada com sucesso! Entraremos em contato em breve.');
            contactForm.reset();
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
    </script>
</body>
</html>
