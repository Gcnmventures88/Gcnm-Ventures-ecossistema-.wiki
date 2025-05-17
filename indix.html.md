Welcome to the Gcnm-Ventures-ecossistema- wiki!
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>GCNM Ventures</title>
  <meta name="description" content="GCNM Ventures é um ecossistema digital internacional focado em música, tecnologia, IA, carteira digital e inclusão africana global.">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body { font-family: 'Segoe UI', sans-serif; scroll-behavior: smooth; }
    header, section { padding: 60px 20px; }
    header { background-color: #000; color: #fff; text-align: center; }
    nav { background-color: #fff; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    .nav-link { margin-right: 15px; }
    .lang-icons img { width: 25px; cursor: pointer; margin-left: 10px; }
    footer { background-color: #111; color: #ccc; text-align: center; padding: 20px; }
    #whatsapp { position: fixed; bottom: 20px; right: 20px; z-index: 999; }
  </style>
</head>
<body>

<!-- NAV -->
<nav class="navbar navbar-expand-lg navbar-light sticky-top">
  <div class="container">
    <a class="navbar-brand" href="#">GCNM Ventures</a>
    <div class="ms-auto lang-icons">
      <img src="https://flagcdn.com/w40/ao.png" onclick="switchLang('pt')" alt="Português">
      <img src="https://flagcdn.com/w40/gb.png" onclick="switchLang('en')" alt="English">
      <img src="https://flagcdn.com/w40/fr.png" onclick="switchLang('fr')" alt="Français">
    </div>
  </div>
</nav>

<!-- HEADER -->
<header>
  <h1 id="mainTitle">Bem-vindo ao Ecossistema GCNM</h1>
  <p id="mainDesc">Transformando a música africana e a inclusão digital com tecnologia, IA e inovação.</p>
</header>

<!-- SEÇÕES -->
<section id="sobre">
  <div class="container">
    <h2 id="sobreTitle">Sobre o Ecossistema</h2>
    <p id="sobreText">GCNM Ventures é um ecossistema digital internacional voltado à música africana, tecnologia, inteligência artificial, carteira digital (Makubungo) e oportunidades inclusivas para artistas e usuários.</p>
  </div>
</section>

<section id="music" style="background:#f8f9fa;">
  <div class="container">
    <h2 id="musicTitle">GCNM MUSIC</h2>
    <p id="musicText">Streaming, rankings, downloads e recompensas com pontos. Disponível para Android com acesso Premium, IA e upload de vídeos para artistas.</p>
    <a href="https://www.appcreator24.com/app3584413-kh3jme" class="btn btn-success">Instalar o App</a>
  </div>
</section>

<section id="wallet">
  <div class="container">
    <h2 id="walletTitle">GCNM Wallet</h2>
    <p id="walletText">Uma carteira digital integrada, multilíngue e internacional, usando a moeda Makubungo. Suporta saques, depósitos e integração com outros serviços digitais.</p>
  </div>
</section>

<section id="artistas" style="background:#f8f9fa;">
  <div class="container">
    <h2 id="artistTitle">Artistas</h2>
    <p id="artistText">Oferecemos estrutura, monetização e visibilidade para talentos africanos. A IA avalia e destaca novos talentos automaticamente.</p>
  </div>
</section>

<section id="parceiros">
  <div class="container">
    <h2 id="partnerTitle">Parcerias e Investimentos</h2>
    <p id="partnerText">Buscamos parcerias estratégicas com empresas, instituições culturais, startups e investidores com visão de impacto social e tecnológico.</p>
  </div>
</section>

<section id="contato" style="background:#f8f9fa;">
  <div class="container">
    <h2 id="contactTitle">Contato</h2>
    <p>Email: <strong>gcnm@musica.africa</strong></p>
    <p>Instagram: <strong>@gcnm.music</strong></p>
  </div>
</section>

<footer>
  <p>&copy; 2025 GCNM Ventures. Todos os direitos reservados.</p>
</footer>

<!-- WHATSAPP -->
<a href="https://wa.me/244938248388?text=Olá!%20Gostaria%20de%20saber%20mais%20sobre%20a%20GCNM%20Ventures" target="_blank" id="whatsapp">
  <img src="https://cdn-icons-png.flaticon.com/512/220/220236.png" width="60" alt="WhatsApp">
</a>

<!-- SCRIPT DE IDIOMAS -->
<script>
  function switchLang(lang) {
    const pt = {
      mainTitle: "Bem-vindo ao Ecossistema GCNM",
      mainDesc: "Transformando a música africana e a inclusão digital com tecnologia, IA e inovação.",
      sobreTitle: "Sobre o Ecossistema",
      sobreText: "GCNM Ventures é um ecossistema digital internacional voltado à música africana, tecnologia, inteligência artificial, carteira digital (Makubungo) e oportunidades inclusivas para artistas e usuários.",
      musicTitle: "GCNM MUSIC",
      musicText: "Streaming, rankings, downloads e recompensas com pontos. Disponível para Android com acesso Premium, IA e upload de vídeos para artistas.",
      walletTitle: "GCNM Wallet",
      walletText: "Uma carteira digital integrada, multilíngue e internacional, usando a moeda Makubungo. Suporta saques, depósitos e integração com outros serviços digitais.",
      artistTitle: "Artistas",
      artistText: "Oferecemos estrutura, monetização e visibilidade para talentos africanos. A IA avalia e destaca novos talentos automaticamente.",
      partnerTitle: "Parcerias e Investimentos",
      partnerText: "Buscamos parcerias estratégicas com empresas, instituições culturais, startups e investidores com visão de impacto social e tecnológico.",
      contactTitle: "Contato"
    };

    const en = {
      mainTitle: "Welcome to the GCNM Ecosystem",
      mainDesc: "Transforming African music and digital inclusion through technology, AI, and innovation.",
      sobreTitle: "About the Ecosystem",
      sobreText: "GCNM Ventures is a global digital ecosystem focused on African music, AI, digital wallet (Makubungo), and inclusive opportunities for artists and users.",
      musicTitle: "GCNM MUSIC",
      musicText: "Streaming, rankings, downloads, and point-based rewards. Available for Android with Premium access, AI, and video uploads for artists.",
      walletTitle: "GCNM Wallet",
      walletText: "An integrated, multilingual, and international digital wallet using the Makubungo currency. Supports deposits, withdrawals, and integration with services.",
      artistTitle: "Artists",
      artistText: "We offer structure, monetization, and exposure for African talents. AI identifies and promotes new talents automatically.",
      partnerTitle: "Partners & Investments",
      partnerText: "We seek partnerships with companies, cultural institutions, startups, and investors focused on social and technological impact.",
      contactTitle: "Contact"
    };

    const fr = {
      mainTitle: "Bienvenue dans l'écosystème GCNM",
      mainDesc: "Transformer la musique africaine et l'inclusion numérique avec technologie, IA et innovation.",
      sobreTitle: "À propos de l'écosystème",
      sobreText: "GCNM Ventures est un écosystème numérique international dédié à la musique africaine, l'IA, portefeuille numérique (Makubungo) et opportunités inclusives.",
      musicTitle: "GCNM MUSIC",
      musicText: "Streaming, classements, téléchargements et récompenses par points. Disponible sur Android avec accès Premium et IA.",
      walletTitle: "GCNM Wallet",
      walletText: "Portefeuille numérique multilingue et international utilisant la monnaie Makubungo. Prend en charge les dépôts, retraits et intégrations.",
      artistTitle: "Artistes",
      artistText: "Nous offrons structure, monétisation et visibilité aux talents africains. L’IA identifie et met en avant les nouveaux talents.",
      partnerTitle: "Partenaires & Investissements",
      partnerText: "Nous recherchons des partenaires, institutions culturelles, startups et investisseurs axés sur l'impact social et technologique.",
      contactTitle: "Contact"
    };

    const langMap = { pt, en, fr };

    for (let key in langMap[lang]) {
      const el = document.getElementById(key);
      if (el) el.innerText = langMap[lang][key];
    }
  }
</script>

</body>
</html>