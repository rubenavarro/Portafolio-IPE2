
# Reto 0

**Fecha de entrega:** 25/09/2026

## Materiales

- Dossier del reto (PDF).
- Diseño de GuIA (HTML).
- Modelo 3D (HTML).
- Prototipo de aplicación (HTML).
  
[ruta-bacalao-app (1).html](https://github.com/user-attachments/files/35547015/ruta-bacalao-app.1.html)
[Dossier_Reto0.pdf](https://github.com/user-attachments/files/35547016/Dossier_Reto0.pdf)
[Ruta del Bocalao — Modelo 3D realista.html](https://github.com/user-attachments/files/35547014/Ruta.del.Bocalao.Modelo.3D.realista.html)
[guia-diseno.html](https://github.com/user-attachments/files/35547020/guia-diseno.html)

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>GuIA — Diseño de la aplicación</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Work+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#12213D; --bg-alt:#0D1830; --surface:#1C2E52; --surface-2:#233863;
    --accent:#E8A33D; --accent-2:#6FA89A; --text:#F3EFE6; --text-dim:#A6B2CC;
    --sand:#C9BFAE; --line: rgba(243,239,230,0.14);
    box-sizing:border-box;
    padding-top: env(safe-area-inset-top,0px); padding-bottom: env(safe-area-inset-bottom,0px);
  }
  *{box-sizing:border-box;}
  html{scroll-padding-top:env(safe-area-inset-top,0px);}
  body{margin:0;background:var(--bg);color:var(--text);font-family:'Work Sans',sans-serif;line-height:1.55;}
  h1,h2,h3{font-family:'Space Grotesk',sans-serif;font-weight:600;margin:0;letter-spacing:-0.02em;}
  .wrap{max-width:1080px;margin:0 auto;padding:0 28px;}
  header.top{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:rgba(13,24,48,0.88);backdrop-filter:blur(6px);border-bottom:1px solid var(--line);}
  header.top .wrap{display:flex;align-items:center;justify-content:space-between;padding:16px 28px;}
  .logo{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:22px;color:var(--text);}
  .logo span{color:var(--accent);}
  nav.top a{color:var(--text-dim);text-decoration:none;font-size:14px;margin-left:26px;}
  nav.top{display:none;}
  @media(min-width:720px){nav.top{display:block;}}

  .hero{padding:76px 0 60px;}
  .hero .grid{display:grid;grid-template-columns:1.1fr 0.9fr;gap:48px;align-items:center;}
  @media(max-width:820px){.hero .grid{grid-template-columns:1fr;}}
  .eyebrow{color:var(--accent-2);font-size:14px;margin-bottom:14px;}
  h1.headline{font-size:clamp(34px,5vw,56px);max-width:11ch;}
  .hero p.sub{color:var(--text-dim);max-width:46ch;font-size:17px;margin-top:18px;}
  .hero-notes{display:flex;gap:22px;margin-top:30px;flex-wrap:wrap;}
  .hero-notes div{font-size:13px;color:var(--text-dim);border-left:2px solid var(--accent);padding-left:10px;}
  .hero-notes strong{display:block;color:var(--text);font-family:'Fraunces',serif;font-size:20px;font-weight:500;}

  section.feature{padding:64px 0;border-top:1px solid var(--line);}
  .feature .grid{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;}
  @media(max-width:820px){.feature .grid{grid-template-columns:1fr;}}
  .feature.reverse .grid{direction:rtl;}
  .feature.reverse .grid > *{direction:ltr;}
  .feature h2{font-size:clamp(24px,3vw,32px);max-width:14ch;}
  .feature p{color:var(--text-dim);margin-top:14px;max-width:42ch;font-size:15.5px;}
  .tag{display:inline-block;font-size:12.5px;color:var(--accent);background:rgba(232,163,61,0.1);border:1px solid rgba(232,163,61,0.35);padding:3px 10px;border-radius:20px;margin-bottom:14px;}

  /* phone mock */
  .phone-stage{display:flex;justify-content:center;}
  .phone{width:250px;background:var(--surface);border-radius:34px;padding:10px;box-shadow:0 30px 60px -20px rgba(0,0,0,0.55);}
  .screen{background:var(--bg-alt);border-radius:24px;aspect-ratio:9/18.5;overflow:hidden;position:relative;padding:16px 14px;display:flex;flex-direction:column;gap:10px;}
  .notch{position:absolute;top:8px;left:50%;transform:translateX(-50%);width:60px;height:6px;border-radius:4px;background:rgba(243,239,230,0.18);}
  .row{display:flex;align-items:center;gap:8px;}
  .bar{height:9px;border-radius:5px;background:rgba(243,239,230,0.16);}
  .bar.short{width:40%;}
  .bar.mid{width:65%;}
  .bar.full{width:100%;}
  .chip{font-size:10px;color:var(--bg);background:var(--accent);padding:3px 8px;border-radius:20px;font-weight:600;}
  .chip.alt{background:var(--accent-2);}
  .card{background:var(--surface-2);border-radius:14px;padding:10px;margin-top:auto;}
  .pin{width:14px;height:14px;border-radius:50% 50% 50% 0;background:var(--accent);transform:rotate(-45deg);}
  .mapbox{flex:1;border-radius:14px;background:linear-gradient(160deg,#233c66,#16264a);position:relative;overflow:hidden;}
  .route{position:absolute;inset:0;}
  .route svg{width:100%;height:100%;}
  .waveform{display:flex;align-items:flex-end;gap:3px;height:40px;}
  .waveform span{width:4px;background:var(--accent-2);border-radius:2px;}
  .cube-stage{flex:1;display:flex;align-items:center;justify-content:center;position:relative;}
  .layer{position:absolute;border:1.5px solid var(--accent-2);border-radius:6px;opacity:0.85;}
  .avatar{width:26px;height:26px;border-radius:50%;background:var(--accent);flex:none;}
  .feed-card{background:var(--surface-2);border-radius:12px;padding:8px;display:flex;gap:8px;align-items:flex-start;}

  section.pricing{padding:70px 0;border-top:1px solid var(--line);background:var(--bg-alt);}
  .pricing h2{font-size:clamp(24px,3vw,32px);max-width:16ch;}
  .pricing > .wrap > p{color:var(--text-dim);max-width:48ch;margin-top:12px;}
  .plans{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:38px;}
  @media(max-width:820px){.plans{grid-template-columns:1fr;}}
  .plan{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:26px 22px;}
  .plan.highlight{border-color:var(--accent);background:var(--surface-2);}
  .plan .price{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:32px;margin:10px 0 4px;}
  .plan .price small{font-size:13px;color:var(--text-dim);font-family:'Work Sans',sans-serif;}
  .plan ul{list-style:none;padding:0;margin:18px 0 0;color:var(--text-dim);font-size:14px;}
  .plan li{padding:6px 0;border-top:1px solid var(--line);}
  .plan li:first-child{border-top:none;}

  footer{padding:40px 0 50px;color:var(--text-dim);font-size:13.5px;}
  footer .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;border-top:1px solid var(--line);padding-top:24px;}

  @media(prefers-color-scheme:light){
    :root:not([data-theme="dark"]){--bg:#12213D;--bg-alt:#0D1830;--text:#F3EFE6;}
  }
</style>
</head>
<body>

<header class="top">
  <div class="wrap">
    <div class="logo">Gu<span>IA</span></div>
    <nav class="top">
      <a href="#disponible">Disponible siempre</a>
      <a href="#audioguia">Audioguía</a>
      <a href="#rutas">Rutas</a>
      <a href="#3d">3D</a>
      <a href="#comunidad">Comunidad</a>
      <a href="#precios">Precios</a>
    </nav>
  </div>
</header>

<section class="hero">
  <div class="wrap grid">
    <div>
      <div class="eyebrow">Guía turístico con IA</div>
      <h1 class="headline">Un guía que nunca cierra</h1>
      <p class="sub">GuIA acompaña tu visita en tiempo real, según dónde estés — sin reservar horario ni esperar a un grupo. Escucha, mira y recorre cada lugar a tu ritmo.</p>
      <div class="hero-notes">
        <div><strong>24/7</strong>disponible en cualquier horario</div>
        <div><strong>GPS</strong>se adapta a tu ubicación exacta</div>
        <div><strong>3D</strong>reconstrucciones del lugar</div>
      </div>
    </div>
    <div class="phone-stage">
      <div class="phone">
        <div class="screen">
          <div class="notch"></div>
          <div class="row" style="margin-top:14px;"><span class="chip">Abierto ahora</span></div>
          <h3 style="font-size:17px;margin-top:4px;">Estás en Plaza Mayor</h3>
          <div class="bar mid"></div>
          <div class="bar short"></div>
          <div class="mapbox" style="flex:1;margin-top:6px;">
            <div style="position:absolute;left:45%;top:40%;" class="pin"></div>
          </div>
          <div class="card">
            <div class="row"><div class="pin" style="transform:none;border-radius:50%;width:8px;height:8px;"></div>
              <div style="font-size:12px;">3 lugares cerca esperan tu visita</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="feature" id="disponible">
  <div class="wrap grid">
    <div>
      <span class="tag">Ubicación en tiempo real</span>
      <h2>Se activa según dónde estés, a cualquier hora</h2>
      <p>Sin depender de horarios de guías humanos. GuIA detecta tu posición y te ofrece contenido del lugar exacto donde te encuentras, de día o de noche, entre semana o festivo.</p>
    </div>
    <div class="phone-stage">
      <div class="phone"><div class="screen">
        <div class="notch"></div>
        <div class="row" style="margin-top:14px;justify-content:space-between;">
          <span class="chip alt">Ubicación activa</span>
          <div class="bar short" style="width:20%;"></div>
        </div>
        <div class="mapbox" style="flex:1;">
          <div style="position:absolute;left:30%;top:55%;" class="pin"></div>
          <div style="position:absolute;left:60%;top:30%;width:10px;height:10px;border-radius:50%;background:var(--accent-2);"></div>
          <div style="position:absolute;left:70%;top:65%;width:10px;height:10px;border-radius:50%;background:var(--accent-2);"></div>
        </div>
        <div class="card"><div class="bar mid"></div><div class="bar short" style="margin-top:6px;"></div></div>
      </div></div>
    </div>
  </div>
</section>

<section class="feature reverse" id="audioguia">
  <div class="wrap grid">
    <div class="phone-stage">
      <div class="phone"><div class="screen">
        <div class="notch"></div>
        <div class="row" style="margin-top:14px;"><span class="chip">Reproduciendo</span></div>
        <h3 style="font-size:16px;">La fuente de los Leones</h3>
        <div class="waveform">
          <span style="height:14px;"></span><span style="height:26px;"></span><span style="height:18px;"></span>
          <span style="height:34px;"></span><span style="height:20px;"></span><span style="height:30px;"></span>
          <span style="height:16px;"></span><span style="height:24px;"></span><span style="height:12px;"></span>
          <span style="height:28px;"></span><span style="height:20px;"></span>
        </div>
        <div class="bar full" style="background:linear-gradient(90deg,var(--accent) 40%,rgba(243,239,230,0.16) 40%);"></div>
        <div class="row" style="justify-content:space-between;margin-top:8px;">
          <div class="bar short" style="width:30px;"></div>
          <div class="bar short" style="width:30px;"></div>
        </div>
        <div class="card"><div class="bar short"></div></div>
      </div></div>
    </div>
    <div>
      <span class="tag">Audioguía con IA</span>
      <h2>Narración generada al momento, en tu idioma</h2>
      <p>La IA construye el relato de cada rincón combinando historia, curiosidades y contexto actual, narrado como si caminara contigo un guía experto.</p>
    </div>
  </div>
</section>

<section class="feature" id="rutas">
  <div class="wrap grid">
    <div>
      <span class="tag">Rutas guiadas</span>
      <h2>Recorridos trazados sobre el mapa, paso a paso</h2>
      <p>Elige una ruta temática o deja que GuIA arme una según tu tiempo disponible. El mapa marca el camino y avisa cuando hay algo que contar cerca.</p>
    </div>
    <div class="phone-stage">
      <div class="phone"><div class="screen">
        <div class="notch"></div>
        <div class="row" style="margin-top:14px;"><span class="chip alt">Ruta: Casco antiguo</span></div>
        <div class="mapbox" style="flex:1;">
          <svg viewBox="0 0 200 260" style="position:absolute;inset:0;">
            <path d="M30 220 C 60 180, 40 130, 90 110 S 150 60, 170 30" fill="none" stroke="#E8A33D" stroke-width="3" stroke-dasharray="2 8" stroke-linecap="round"/>
            <circle cx="30" cy="220" r="6" fill="#E8A33D"/>
            <circle cx="90" cy="110" r="6" fill="#F3EFE6"/>
            <circle cx="170" cy="30" r="6" fill="#6FA89A"/>
          </svg>
        </div>
        <div class="card"><div class="row"><div class="bar short" style="width:24px;"></div><div class="bar short" style="width:80px;"></div></div></div>
      </div></div>
    </div>
  </div>
</section>

<section class="feature reverse" id="3d">
  <div class="wrap grid">
    <div class="phone-stage">
      <div class="phone"><div class="screen">
        <div class="notch"></div>
        <div class="row" style="margin-top:14px;"><span class="chip">Vista 3D</span></div>
        <div class="cube-stage">
          <div class="layer" style="width:90px;height:90px;top:60px;left:60px;transform:rotate(8deg);"></div>
          <div class="layer" style="width:70px;height:70px;top:80px;left:80px;transform:rotate(-6deg);border-color:var(--accent);"></div>
          <div class="layer" style="width:50px;height:50px;top:100px;left:100px;transform:rotate(14deg);"></div>
        </div>
        <div class="card"><div class="bar mid"></div></div>
      </div></div>
    </div>
    <div>
      <span class="tag">Representaciones 3D</span>
      <h2>Reconstruye lo que ya no está en pie</h2>
      <p>Modelos tridimensionales muestran cómo lucían ruinas o monumentos desaparecidos, superpuestos al lugar real cuando apuntas la cámara.</p>
    </div>
  </div>
</section>

<section class="feature" id="comunidad">
  <div class="wrap grid">
    <div>
      <span class="tag">Comunidad</span>
      <h2>Cada aporte mejora la guía para el siguiente viajero</h2>
      <p>Los usuarios dejan datos, fotos y correcciones que entrenan y afinan las rutas y los relatos con el tiempo.</p>
    </div>
    <div class="phone-stage">
      <div class="phone"><div class="screen">
        <div class="notch"></div>
        <div class="row" style="margin-top:14px;"><span class="chip alt">Comunidad</span></div>
        <div class="feed-card"><div class="avatar"></div><div style="flex:1;"><div class="bar short"></div><div class="bar mid" style="margin-top:6px;"></div></div></div>
        <div class="feed-card"><div class="avatar" style="background:var(--accent-2);"></div><div style="flex:1;"><div class="bar short" style="width:30%;"></div><div class="bar full" style="margin-top:6px;"></div></div></div>
        <div class="feed-card"><div class="avatar"></div><div style="flex:1;"><div class="bar short"></div></div></div>
      </div></div>
    </div>
  </div>
</section>

<section class="pricing" id="precios">
  <div class="wrap">
    <span class="tag">Modelo de pago</span>
    <h2>Un servicio de pago, con opciones para cada tipo de viaje</h2>
    <p>El acceso a la IA, el mapa y las reconstrucciones 3D se financia por suscripción o por uso puntual.</p>
    <div class="plans">
      <div class="plan">
        <div>Día de visita</div>
        <div class="price">4,99&nbsp;€ <small>/ 24h</small></div>
        <ul>
          <li>Acceso completo un día</li>
          <li>Audioguía y mapa</li>
          <li>Ideal para una visita puntual</li>
        </ul>
      </div>
      <div class="plan highlight">
        <div>Explorador</div>
        <div class="price">9,99&nbsp;€ <small>/ mes</small></div>
        <ul>
          <li>Uso ilimitado en cualquier ciudad</li>
          <li>Reconstrucciones 3D incluidas</li>
          <li>Rutas comunitarias destacadas</li>
        </ul>
      </div>
      <div class="plan">
        <div>Viajero anual</div>
        <div class="price">79&nbsp;€ <small>/ año</small></div>
        <ul>
          <li>Todo lo del plan mensual</li>
          <li>Descarga de rutas sin conexión</li>
          <li>Ahorro frente al pago mensual</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div>Gu<span style="color:var(--accent);">IA</span> — guía con inteligencia artificial</div>
    <div>Concepto de diseño</div>
  </div>
</footer>

</body>
</html>
