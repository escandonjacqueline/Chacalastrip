<!DOCTYPE html>
<html lang="es-MX">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chacala Trip · Guía Interactiva</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            serif: ['Fraunces', 'Georgia', 'serif']
          },
          colors: {
            ivory: '#F5F2EB',
            coastal: '#1C5D6E',
            coastalDark: '#123F4B',
            ink: '#1A2428',
            muted: '#5D6C72',
            line: '#E3DDD2'
          }
        }
      }
    };
  </script>
  <style>
    * { -webkit-tap-highlight-color: transparent; }
    html, body { background-color: #F5F2EB; color: #1A2428; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .tab-enter { animation: tabFade 0.22s ease-out; }
    @keyframes tabFade {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="min-h-screen flex justify-center sm:py-6 px-0 sm:px-4 overflow-x-hidden">
  <div class="w-full max-w-[460px] bg-ivory min-h-screen sm:min-h-[860px] sm:rounded-[34px] sm:border sm:border-line sm:shadow-[0_24px_60px_rgba(18,63,75,0.14)] flex flex-col overflow-hidden relative">

    <!-- HERO ENCABEZADO (CON FOTO Y PILL FLOTANTE) -->
    <header class="relative w-full h-[270px] bg-coastalDark text-white shrink-0 overflow-hidden">
      <img
        src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1200&q=80"
        onerror="this.onerror=null;this.src='https://placehold.co/1200x540/123F4B/F5F2EB?text=Chacala%2C+Nayarit';"
        alt="Bahía y costa de Chacala, Nayarit"
        class="absolute inset-0 w-full h-full object-cover object-center"
      />
      <div class="absolute inset-0 bg-gradient-to-t from-[#0E2C34]/95 via-[#0E2C34]/45 to-[#0E2C34]/15"></div>

      <!-- Botón rápido WhatsApp arriba a la derecha -->
      <div class="relative z-10 flex items-center justify-between px-4 pt-4">
        <span class="inline-flex items-center gap-1.5 bg-white/95 text-coastalDark text-[11px] font-bold tracking-wider uppercase px-3 py-1 rounded-full shadow-sm">
          <span>🌊</span> GUÍA INTERACTIVA · NAYARIT
        </span>
        <button
          id="btnCopyWhatsApp"
          type="button"
          class="inline-flex items-center gap-1 bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-[11px] font-semibold px-3 py-1 rounded-full shadow transition"
        >
          Copiar WhatsApp
        </button>
      </div>

      <!-- Título editorial, subtítulo y 4 chips compactos -->
      <div class="relative z-10 px-4 pt-12 pb-4 flex flex-col justify-end h-[218px]">
        <h1 class="font-serif text-[34px] leading-[1.05] font-bold tracking-tight text-white">
          Chacala Trip
        </h1>
        <p class="text-[13px] text-white/90 mt-1 font-medium">
          Itinerario, hospedaje y gastos compartidos
        </p>

        <div class="flex items-center gap-1.5 mt-3 overflow-x-auto no-scrollbar">
          <span class="shrink-0 inline-flex items-center gap-1 bg-black/45 backdrop-blur-sm border border-white/20 text-white text-[11px] font-semibold px-2.5 py-1 rounded-full">
            👥 16 integrantes
          </span>
          <span class="shrink-0 inline-flex items-center gap-1 bg-black/45 backdrop-blur-sm border border-white/20 text-white text-[11px] font-semibold px-2.5 py-1 rounded-full">
            🏨 2 Hospedajes
          </span>
          <span class="shrink-0 inline-flex items-center gap-1 bg-black/45 backdrop-blur-sm border border-white/20 text-white text-[11px] font-semibold px-2.5 py-1 rounded-full">
            🏖️ 3 Playas
          </span>
          <span class="shrink-0 inline-flex items-center gap-1 bg-black/45 backdrop-blur-sm border border-white/20 text-white text-[11px] font-semibold px-2.5 py-1 rounded-full">
            💸 Tricount
          </span>
        </div>
      </div>
    </header>

    <!-- TOAST / MENSAJE DE CONFIRMACIÓN -->
    <div id="toastBanner" class="hidden mx-4 mt-3 px-3.5 py-2.5 rounded-2xl bg-coastalDark text-white text-xs font-medium flex items-center justify-between shadow-md z-30">
      <span id="toastMessage">Listo</span>
      <button id="toastCloseBtn" type="button" class="text-white/75 hover:text-white ml-3 font-bold" aria-label="Cerrar">✕</button>
    </div>

    <!-- CONTENEDOR PRINCIPAL DE PESTAÑAS -->
    <main id="mainScroll" class="flex-1 px-4 pt-4 pb-6 space-y-4 overflow-y-auto">

      <!-- 1. INICIO: VISTA GENERAL DEL ITINERARIO -->
      <section data-panel="inicio" class="tab-enter space-y-3.5">
        <div class="bg-white border border-line rounded-2xl px-4 py-3 flex items-center gap-3 shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
          <div class="w-9 h-9 rounded-xl bg-amber-50 border border-amber-200/80 flex items-center justify-center text-base shrink-0">
            📋
          </div>
          <div class="min-w-0">
            <h2 class="text-sm font-bold text-ink leading-tight">Vista General del itinerario</h2>
            <p class="text-xs text-muted truncate">Resumen diario de lo más relevante · Mar 29 a Sáb 2</p>
          </div>
        </div>

        <div class="space-y-3" id="inicioCardsContainer"></div>

        <!-- Franja rápida de estado (Votación + Tricount) -->
        <div class="bg-white border border-line rounded-2xl px-4 py-2.5 flex items-center justify-between text-xs shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
          <span id="statusVotesText" class="font-semibold text-ink">🗳️ Votación grupal: 0/16 votos listos</span>
          <span id="statusTricountText" class="font-semibold text-coastal">💸 Tricount activo</span>
        </div>
      </section>

      <!-- 2. LUGARES RECOMENDADOS (JUSTO DESPUÉS DEL RESUMEN) -->
      <section data-panel="lugares" class="tab-enter hidden space-y-3.5">
        <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
          <button type="button" data-filter="todos" class="place-filter shrink-0 px-3 py-1.5 rounded-full text-xs font-bold bg-coastal text-white">Todos</button>
          <button type="button" data-filter="restaurante" class="place-filter shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white border border-line text-ink">Restaurantes</button>
          <button type="button" data-filter="playa" class="place-filter shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white border border-line text-ink">Playas</button>
        </div>

        <div id="placesCardsContainer" class="space-y-3"></div>

        <!-- Miniatura interactiva de Google Maps con todos los lugares recomendados -->
        <div class="bg-white border border-line rounded-2xl p-4 space-y-2.5 shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-bold text-ink">Mapa de lugares y playas</h3>
              <p class="text-[11px] text-muted">Chacala, hospedajes y Las Varas</p>
            </div>
            <a
              id="btnOpenGmapsPin"
              href="https://www.google.com/maps/search/?api=1&query=Chacala,Nayarit"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 px-2.5 py-1.5 rounded-full text-[10px] font-bold bg-coastal text-white hover:bg-coastalDark transition"
            >
              Abrir en Maps ↗
            </a>
          </div>

          <div class="relative rounded-[14px] overflow-hidden border border-line bg-slate-100">
            <iframe
              id="chacalaGmapsFrame"
              title="Miniatura de Google Maps de Chacala, hospedajes y Las Varas"
              src="https://maps.google.com/maps?q=Chacala,Nayarit&t=&z=12&ie=UTF8&iwloc=&output=embed"
              class="w-full h-[220px] block border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>

          <div id="mapQuickPins" class="flex gap-1.5 overflow-x-auto no-scrollbar pt-0.5"></div>
        </div>
      </section>

      <!-- 3. STAY: HOSPEDAJES -->
      <section data-panel="stay" class="tab-enter hidden space-y-3.5">
        <div class="bg-white border border-line rounded-2xl p-4 space-y-2 shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold uppercase tracking-wide text-coastal">Bloque B</span>
            <span class="text-[11px] text-muted">Misma cuadra</span>
          </div>
          <h3 class="text-base font-bold text-ink">Hospedaje 2</h3>
          <p class="text-xs text-muted">Complemento para el grupo del miércoles 30 con desayuno incluido.</p>
          <div class="flex flex-wrap gap-2 pt-1">
            <a href="https://maps.app.goo.gl/eAMd9TBXakQ4H5vg9" target="_blank" rel="noopener noreferrer" class="px-3 py-2 rounded-xl bg-coastal text-white text-xs font-semibold hover:bg-coastalDark transition">
              Abrir en Google Maps ↗
            </a>
            <button type="button" data-copy-url="https://maps.app.goo.gl/eAMd9TBXakQ4H5vg9" class="copy-url-btn px-3 py-2 rounded-xl bg-ivory border border-line text-ink text-xs font-semibold">
              Copiar enlace
            </button>
          </div>
        </div>

        <div class="bg-white border border-line rounded-2xl p-4 space-y-3 shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-ink">Opciones de estacionamiento cercanas</h3>
            <span class="text-[10px] font-semibold text-muted">Referencia</span>
          </div>
          <div class="space-y-2">
            <div class="p-3 rounded-xl bg-ivory border border-line space-y-1">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-ink">1. Estacionamiento en calle principal / acceso a bahía</span>
                <span class="text-[10px] font-semibold text-coastal">A 1–2 min</span>
              </div>
              <p class="text-[11px] text-muted leading-relaxed">
                Espacios de paso alrededor de la cuadra de los hospedajes; conviene verificar horarios y no obstruir cocheras.
              </p>
              <a href="https://www.google.com/maps/search/?api=1&query=Estacionamiento+Chacala+Nayarit" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-[11px] font-bold text-coastal hover:underline">
                Ver zona en Google Maps ↗
              </a>
            </div>
            <div class="p-3 rounded-xl bg-ivory border border-line space-y-1">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-ink">2. Pensión / lote cercano al malecón de Chacala</span>
                <span class="text-[10px] font-semibold text-coastal">Cerca de playa</span>
              </div>
              <p class="text-[11px] text-muted leading-relaxed">
                Alternativa para quienes prefieran resguardo o tarifa por turno en temporada alta; confirmar cupo al llegar.
              </p>
              <a href="https://www.google.com/maps/search/?api=1&query=Estacionamiento+Playa+Chacala+Nayarit" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-[11px] font-bold text-coastal hover:underline">
                Buscar opciones en Google Maps ↗
              </a>
            </div>
          </div>
          <p class="text-[11px] text-muted bg-amber-50/80 border border-amber-200/80 rounded-xl px-3 py-2 leading-relaxed">
            <strong class="text-ink">Nota:</strong> Los coches también pueden quedarse estacionados en la calle, pero es decisión y responsabilidad de cada quien.
          </p>
        </div>
      </section>

      <!-- 4. TRICOUNT: GASTOS COMPARTIDOS EN TIEMPO REAL -->
      <section data-panel="tricount" class="tab-enter hidden space-y-3.5">
        <div class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-3">
          <div class="flex items-center justify-between">
            <div>
              <h2 class="text-base font-bold text-ink">Gastos compartidos</h2>
              <p class="text-xs text-muted">División en tiempo real entre participantes</p>
            </div>
            <div class="text-right">
              <div class="text-[10px] uppercase tracking-wider text-muted font-semibold">Total</div>
              <div id="tricountTotalLabel" class="text-base font-extrabold text-coastal">$0.00</div>
            </div>
          </div>

          <form id="tricountForm" class="space-y-2.5">
            <input
              id="expDesc"
              type="text"
              required
              placeholder="Descripción (ej. Hielos, tacos del 31, gasolina)"
              class="w-full px-3 py-2.5 rounded-xl bg-ivory border border-line text-sm text-ink focus:outline-none focus:border-coastal"
            />
            <div class="grid grid-cols-2 gap-2">
              <input
                id="expAmount"
                type="number"
                step="0.01"
                min="1"
                required
                placeholder="Monto MXN"
                class="w-full px-3 py-2.5 rounded-xl bg-ivory border border-line text-sm text-ink focus:outline-none focus:border-coastal"
              />
              <select id="expPayer" class="w-full px-3 py-2.5 rounded-xl bg-ivory border border-line text-sm text-ink"></select>
            </div>

            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[11px] text-muted font-medium">
                <span>Dividir entre (<span id="splitCountLabel">16</span> seleccionados):</span>
                <div class="flex gap-2">
                  <button type="button" id="btnSelectAllSplit" class="text-coastal font-semibold hover:underline">Todos (16)</button>
                  <button type="button" id="btnSelectAdvSplit" class="text-coastal font-semibold hover:underline">Avanzada (3)</button>
                </div>
              </div>
              <div id="splitMembersGrid" class="grid grid-cols-4 gap-1.5 max-h-28 overflow-y-auto p-2 rounded-xl bg-ivory border border-line"></div>
            </div>

            <div class="flex items-center gap-2 pt-1">
              <button type="submit" class="w-full py-2.5 px-3 rounded-xl bg-coastal text-white text-xs font-bold hover:bg-coastalDark transition">
                + Agregar gasto
              </button>
            </div>
          </form>
        </div>

        <!-- Balances y transferencias simplificadas -->
        <div class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-2">
          <h3 class="text-sm font-bold text-ink">Quién le paga a quién</h3>
          <ul id="settlementsOutput" class="space-y-1.5 text-xs"></ul>
        </div>

        <!-- Lista de gastos -->
        <div class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-2">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-ink">Movimientos</h3>
            <button type="button" id="btnResetExpenses" class="text-xs font-semibold text-rose-700 hover:underline">Reiniciar</button>
          </div>
          <ul id="expensesOutput" class="divide-y divide-line/60 text-xs"></ul>
        </div>
      </section>

      <!-- 5. VOTOS: VOTACIÓN Y RANKING (16 INTEGRANTES) -->
      <section data-panel="votos" class="tab-enter hidden space-y-3.5">
        <div class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-3">
          <div class="flex items-center justify-between">
            <div>
              <h2 class="text-base font-bold text-ink">Votación y ranking</h2>
              <p class="text-xs text-muted">Elige tu postura y orden de preferencia (1–9)</p>
            </div>
            <span id="votesCompletionBadge" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-coastal/10 text-coastal">0/16</span>
          </div>

          <select id="voterSelect" class="w-full px-3 py-2.5 rounded-xl bg-ivory border border-line text-sm font-semibold text-ink"></select>

          <div id="voteRowsContainer" class="space-y-2"></div>

          <button type="button" id="btnCopyVotesWhatsApp" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition">
            Copiar ranking para WhatsApp
          </button>
        </div>

        <div class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-2">
          <h3 class="text-sm font-bold text-ink">Resultados acumulados</h3>
          <div id="voteLeaderboard" class="space-y-2 text-xs"></div>
        </div>
      </section>
    </main>

    <!-- PIE DE PÁGINA LIMPIO (SIN FOTO) -->
    <footer class="bg-white border-t border-line px-2 py-1.5 shrink-0">
      <nav class="grid grid-cols-5 gap-1" aria-label="Navegación principal">
        <button type="button" data-tab="inicio" class="bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl text-coastal font-bold transition">
          <span class="text-base leading-none">📋</span>
          <span class="text-[10px] mt-1">Inicio</span>
        </button>
        <button type="button" data-tab="lugares" class="bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl text-muted font-medium transition">
          <span class="text-base leading-none">📍</span>
          <span class="text-[10px] mt-1">Lugares</span>
        </button>
        <button type="button" data-tab="stay" class="bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl text-muted font-medium transition">
          <span class="text-base leading-none">🏨</span>
          <span class="text-[10px] mt-1">Stay</span>
        </button>
        <button type="button" data-tab="tricount" class="bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl text-muted font-medium transition">
          <span class="text-base leading-none">💸</span>
          <span class="text-[10px] mt-1">Tricount</span>
        </button>
        <button type="button" data-tab="votos" class="bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl text-muted font-medium transition">
          <span class="text-base leading-none">🗳️</span>
          <span class="text-[10px] mt-1">Votos</span>
        </button>
      </nav>
    </footer>
  </div>

  <script>
    (function () {
      const MEMBERS = [
        'Jacqueline', 'Victor', 'Rocio', 'Gloria',
        'Noly', 'Ramon', 'Mago', 'Pepe',
        'Sergio', 'Pao', 'Ulises', 'Ely',
        'Lalo', 'Marisa', 'Kevin', 'Pancho'
      ];
      const STORAGE_EXP = 'chacala_trip_tricount_v3';
      const STORAGE_VOTES = 'chacala_trip_votes_v3';

      const ITINERARY_DAYS = [
        {
          pill: 'MAR 29 · 1 COCHE',
          pillClass: 'bg-coastal text-white',
          title: 'Avanzada de 3 personas a Chacala',
          desc: 'Salida desde Guadalajara, recepción de llaves en los 2 hospedajes de la misma cuadra y comida libre en ruta. (Lalaxtli cierra los martes, por lo que no se asigna este día).',
          tags: ['🚗 3 personas', '🏨 Check-in']
        },
        {
          pill: 'MIÉ 30 · 3 COCHES',
          pillClass: 'bg-coastalDark text-white',
          title: 'Llegan 13 personas (16 en total)',
          desc: 'Reencuentro en la cuadra, tarde en Playa Chacala y cena en Bustamante’s Grill & Bar (Las Varas). Opción de brunch en Lalaxtli antes de las 16:00.',
          tags: ['🏖️ Playa Chacala', '🍽️ Bustamante’s']
        },
        {
          pill: 'JUE 31 · MARISCOS',
          pillClass: 'bg-amber-600 text-white',
          title: 'Aguachile, ceviche y taquitos',
          desc: 'Compra de camarón en Pescadería Vargas (Las Varas), comida de aguachile y ceviche, brunch opcional en Lalaxtli y cena de taquitos.',
          tags: ['🦐 Pescadería Vargas', '🌮 Taquitos']
        },
        {
          pill: 'VIE 1 · BALLENAS',
          pillClass: 'bg-teal-700 text-white',
          title: 'Avistamiento ($500 c/u) y recalentado',
          desc: 'Salida de avistamiento de ballenas ($500.00 MXN por persona), recalentado familiar y contraste entre Playa Chacalilla y Playa Las Cuevas.',
          tags: ['🐋 $500 MXN c/u', '🍲 Recalentado']
        },
        {
          pill: 'SÁB 2 · REGRESO',
          pillClass: 'bg-slate-700 text-white',
          title: 'Desayuno incluido y regreso a GDL',
          desc: 'Desayuno en hospedaje, check-out y caravana de 4 coches de regreso. Si salen temprano, Lalaxtli abre de 8:00 a 16:00.',
          tags: ['☕ Desayuno', '🚙 4 coches']
        }
      ];

      const PLACES = [
        {
          id: 'lalaxtli',
          type: 'restaurante',
          badge: 'Chacala · 8:00–16:00 (Cerrado mar)',
          name: 'Lalaxtli Bread & Restaurant',
          price: '$$ · $180–$350',
          note: 'Panadería, desayunos tardíos y brunch. Reubicado a Mié 30, Jue 31, Vie 1 o Sáb 2.',
          url: 'https://www.google.com/maps/search/?api=1&query=Lalaxtli+Bread+Restaurant+Chacala+Nayarit',
          lat: 21.1702, lng: -105.2225,
          photo: null
        },
        {
          id: 'bustamante',
          type: 'restaurante',
          badge: 'Las Varas · Parrilla y bar',
          name: 'Bustamante’s Grill & Bar',
          price: '$$ · $220–$450',
          note: 'Alternativa fuerte para cena grupal en Las Varas.',
          url: 'https://www.google.com/maps/search/?api=1&query=Bustamantes+Grill+Bar+Las+Varas+Nayarit',
          lat: 21.1735, lng: -105.1365,
          photo: null
        },
        {
          id: 'vargas',
          type: 'restaurante',
          badge: 'Las Varas · 7:00–15:00',
          name: 'Pescadería Vargas Las Varas',
          price: '$–$$ · Según peso',
          note: 'Camarón fresco para el aguachile y ceviche del jueves 31.',
          url: 'https://www.google.com/maps/search/?api=1&query=Pescaderia+Vargas+Las+Varas+Nayarit',
          lat: 21.1755, lng: -105.1390,
          photo: null
        },
        {
          id: 'angelita',
          type: 'restaurante',
          badge: 'Las Varas · 7:00–16:00',
          name: 'Restaurant Angelita',
          price: '$–$$ · $120–$260',
          note: 'Cocina corrida y desayunos en ruta para grupos.',
          url: 'https://www.google.com/maps/search/?api=1&query=Restaurant+Angelita+Las+Varas+Nayarit',
          lat: 21.1720, lng: -105.1345,
          photo: null
        },
        {
          id: 'lena',
          type: 'restaurante',
          badge: 'Las Varas · 8:00–16:30',
          name: 'La leña',
          price: '$$ · $180–$360',
          note: 'Cortes y cocina a las brasas en horario diurno.',
          url: 'https://www.google.com/maps/search/?api=1&query=La+Lena+Las+Varas+Nayarit',
          lat: 21.1748, lng: -105.1325,
          photo: null
        },
        {
          id: 'jardin',
          type: 'restaurante',
          badge: 'Las Varas · 8:00–14:00 (Cerrado mié)',
          name: 'El Jardín Cocina',
          price: '$$ · $160–$320',
          note: 'Desayunos y almuerzos caseros muy bien valorados.',
          url: 'https://www.google.com/maps/search/?api=1&query=El+Jardin+Cocina+Las+Varas+Nayarit',
          lat: 21.1712, lng: -105.1372,
          photo: null
        },
        {
          id: 'rosita',
          type: 'restaurante',
          badge: 'Las Varas · 8:00–17:00',
          name: 'Restaurant Rosita',
          price: '$$ · $150–$320',
          note: 'Opción familiar amplia para comidas corridas.',
          url: 'https://www.google.com/maps/search/?api=1&query=Restaurant+Rosita+Las+Varas+Nayarit',
          lat: 21.1762, lng: -105.1355,
          photo: null
        },
        {
          id: 'ostionero',
          type: 'restaurante',
          badge: 'Las Varas · 10:30–18:00',
          name: 'El ostionero',
          price: '$$ · $180–$320',
          note: 'Mariscos frescos para comida o botana en la tarde.',
          url: 'https://www.google.com/maps/search/?api=1&query=El+ostionero+Las+Varas+Nayarit',
          lat: 21.1755, lng: -105.1415,
          photo: null
        },
        {
          id: 'playa-chacala',
          type: 'playa',
          badge: 'Bahía principal · A pasos del hospedaje',
          name: 'Playa Chacala',
          price: 'Acceso libre',
          note: 'Base más práctica para caminar desde ambos hoteles y coordinar lanchas.',
          url: 'https://www.google.com/maps/search/?api=1&query=Playa+Chacala+Nayarit',
          lat: 21.1680, lng: -105.2245,
          photo: null
        },
        {
          id: 'playa-chacalilla',
          type: 'playa',
          badge: 'Agua serena · Nado tranquilo',
          name: 'Playa Chacalilla',
          price: 'Acceso libre',
          note: 'Ideal para descansar y nadar con oleaje más moderado.',
          url: 'https://www.google.com/maps/search/?api=1&query=Playa+Chacalilla+Nayarit',
          lat: 21.1628, lng: -105.2355,
          photo: null
        },
        {
          id: 'playa-cuevas',
          type: 'playa',
          badge: 'Oleaje y mirador · Escapada corta',
          name: 'Playa Las Cuevas',
          price: 'Acceso libre',
          note: 'Contrastes rocosos y vista abierta; revisar oleaje antes de entrar.',
          url: 'https://www.google.com/maps/search/?api=1&query=Playa+Las+Cuevas+Nayarit',
          lat: 21.1565, lng: -105.2320,
          photo: null
        }
      ];

      const VOTE_ITEMS = PLACES.map((p) => ({
        id: p.id,
        name: p.name,
        type: p.type === 'playa' ? 'Playa' : 'Restaurante'
      }));

      const toastBanner = document.getElementById('toastBanner');
      const toastMessage = document.getElementById('toastMessage');
      const toastCloseBtn = document.getElementById('toastCloseBtn');
      let toastTimer = null;

      function showToast(msg) {
        if (!toastBanner || !toastMessage) return;
        toastMessage.textContent = msg;
        toastBanner.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastBanner.classList.add('hidden');
        }, 2600);
      }

      if (toastCloseBtn) {
        toastCloseBtn.addEventListener('click', () => {
          clearTimeout(toastTimer);
          toastBanner.classList.add('hidden');
        });
      }

      function copyText(text, successMsg) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast(successMsg);
        } catch (err) {
          showToast('No se pudo copiar automáticamente');
        }
      }

      document.querySelectorAll('.copy-url-btn').forEach((btn) => {
        btn.addEventListener('click', () => copyText(btn.dataset.copyUrl, 'Enlace de Google Maps copiado'));
      });

      // Render Vista General (Inicio)
      const inicioContainer = document.getElementById('inicioCardsContainer');
      inicioContainer.innerHTML = ITINERARY_DAYS.map((d) => `
        <article class="bg-white border border-line rounded-2xl p-4 shadow-[0_1px_2px_rgba(0,0,0,0.03)] space-y-2">
          <span class="inline-block text-[10px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-full ${d.pillClass}">${d.pill}</span>
          <h3 class="text-[15px] font-bold text-ink leading-snug">${d.title}</h3>
          <p class="text-xs text-muted leading-relaxed">${d.desc}</p>
          <div class="flex flex-wrap gap-1.5 pt-1">
            ${d.tags.map((t) => `<span class="text-[11px] font-medium bg-ivory border border-line text-ink px-2.5 py-0.5 rounded-full">${t}</span>`).join('')}
          </div>
        </article>
      `).join('');

      // Render Lugares Recomendados con filtros
      const placesContainer = document.getElementById('placesCardsContainer');
      let currentFilter = 'todos';

      function renderPlaces() {
        const list = currentFilter === 'todos' ? PLACES : PLACES.filter((p) => p.type === currentFilter);
        placesContainer.innerHTML = list.map((p) => `
          <article class="bg-white border border-line rounded-2xl overflow-hidden shadow-[0_1px_2px_rgba(0,0,0,0.03)]">
            ${p.photo ? `
              <img
                src="${p.photo}"
                onerror="this.onerror=null;this.src='https://placehold.co/900x360/123F4B/F5F2EB?text=${encodeURIComponent(p.name)}';"
                alt="${p.name}"
                class="w-full h-36 object-cover"
              />
            ` : ''}
            <div class="p-4 space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] font-bold uppercase tracking-wide text-coastal">${p.badge}</span>
                <span class="text-[11px] font-bold text-emerald-800 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full shrink-0">${p.price}</span>
              </div>
              <h3 class="text-[15px] font-bold text-ink">${p.name}</h3>
              <p class="text-xs text-muted leading-relaxed">${p.note}</p>
              <div class="pt-1">
                <a href="${p.url}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs font-bold text-coastal hover:underline">
                  Ver ubicación en Google Maps ↗
                </a>
              </div>
            </div>
          </article>
        `).join('');
      }

      document.querySelectorAll('.place-filter').forEach((btn) => {
        btn.addEventListener('click', () => {
          currentFilter = btn.dataset.filter;
          document.querySelectorAll('.place-filter').forEach((b) => {
            const active = b.dataset.filter === currentFilter;
            b.className = 'place-filter shrink-0 px-3 py-1.5 rounded-full text-xs transition ' +
              (active ? 'font-bold bg-coastal text-white' : 'font-semibold bg-white border border-line text-ink');
          });
          renderPlaces();
        });
      });
      renderPlaces();

      // Miniatura interactiva de Google Maps con todos los lugares recomendados
      const MAP_PINS = [
        {
          label: '🏨 Hospedaje 1',
          query: 'Casa Maracuya Chacala Nayarit',
          url: 'https://maps.app.goo.gl/qTEBWGDSiez7V3Cs5'
        },
        {
          label: '🏨 Hospedaje 2',
          query: 'Hotel Shalom Boutique Chacala Nayarit',
          url: 'https://maps.app.goo.gl/eAMd9TBXakQ4H5vg9'
        },
        ...PLACES.map((p) => ({
          label: `${p.type === 'playa' ? '🏖️' : '🍽️'} ${p.name}`,
          query: `${p.name}, Nayarit`,
          url: p.url
        }))
      ];

      const gmapsFrame = document.getElementById('chacalaGmapsFrame');
      const openGmapsPin = document.getElementById('btnOpenGmapsPin');
      const quickPinsEl = document.getElementById('mapQuickPins');

      function selectMapPin(idx) {
        const pin = MAP_PINS[idx];
        if (!pin) return;
        gmapsFrame.src = `https://maps.google.com/maps?q=${encodeURIComponent(pin.query)}&t=&z=14&ie=UTF8&iwloc=&output=embed`;
        openGmapsPin.href = pin.url;
        quickPinsEl.querySelectorAll('[data-pin-idx]').forEach((btn) => {
          const active = Number(btn.dataset.pinIdx) === idx;
          btn.className = 'shrink-0 px-2.5 py-1 rounded-full text-[10px] font-semibold border transition ' +
            (active ? 'bg-coastal text-white border-coastal' : 'bg-ivory border-line text-ink hover:border-coastal');
        });
      }

      quickPinsEl.innerHTML = MAP_PINS.map((pin, idx) => `
        <button type="button" data-pin-idx="${idx}" class="shrink-0 px-2.5 py-1 rounded-full text-[10px] font-semibold border transition ${
          idx === 0 ? 'bg-coastal text-white border-coastal' : 'bg-ivory border-line text-ink hover:border-coastal'
        }">
          ${pin.label}
        </button>
      `).join('');

      quickPinsEl.querySelectorAll('[data-pin-idx]').forEach((btn) => {
        btn.addEventListener('click', () => selectMapPin(Number(btn.dataset.pinIdx)));
      });

      // Tricount State
      const expPayerSelect = document.getElementById('expPayer');
      const splitGrid = document.getElementById('splitMembersGrid');
      const splitCountLabel = document.getElementById('splitCountLabel');
      let selectedSplit = new Set(MEMBERS);

      MEMBERS.forEach((m) => {
        const opt = document.createElement('option');
        opt.value = m;
        opt.textContent = m;
        expPayerSelect.appendChild(opt);
      });

      function renderSplitGrid() {
        splitGrid.innerHTML = MEMBERS.map((m) => {
          const active = selectedSplit.has(m);
          return `
            <button type="button" data-split-member="${m}" class="split-chip py-1 px-1.5 rounded-lg text-[10px] font-semibold border truncate transition ${
              active ? 'bg-coastal text-white border-coastal' : 'bg-white text-muted border-line'
            }" title="${m}">${m}</button>
          `;
        }).join('');
        splitCountLabel.textContent = String(selectedSplit.size);
        splitGrid.querySelectorAll('.split-chip').forEach((btn) => {
          btn.addEventListener('click', () => {
            const member = btn.dataset.splitMember;
            if (selectedSplit.has(member)) {
              if (selectedSplit.size > 1) selectedSplit.delete(member);
            } else {
              selectedSplit.add(member);
            }
            renderSplitGrid();
          });
        });
      }
      renderSplitGrid();

      document.getElementById('btnSelectAllSplit').addEventListener('click', () => {
        selectedSplit = new Set(MEMBERS);
        renderSplitGrid();
      });
      document.getElementById('btnSelectAdvSplit').addEventListener('click', () => {
        selectedSplit = new Set(MEMBERS.slice(0, 3));
        renderSplitGrid();
      });

      function loadExpenses() {
        try {
          const raw = localStorage.getItem(STORAGE_EXP);
          if (raw) {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) return parsed;
          }
        } catch (e) {}
        return [{
          id: 'whales-seed',
          desc: 'Avistamiento de ballenas ($500 × 16)',
          amount: 8000,
          payer: 'Jacqueline',
          split: [...MEMBERS]
        }];
      }

      let expenses = loadExpenses();
      function saveExpenses() {
        try { localStorage.setItem(STORAGE_EXP, JSON.stringify(expenses)); } catch (e) {}
      }

      function renderTricount() {
        const total = expenses.reduce((s, e) => s + Number(e.amount || 0), 0);
        const totalFmt = '$' + total.toLocaleString('es-MX', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        document.getElementById('tricountTotalLabel').textContent = totalFmt + ' MXN';
        document.getElementById('statusTricountText').textContent = '💸 Tricount activo · ' + totalFmt;

        const balances = {};
        MEMBERS.forEach((m) => { balances[m] = 0; });

        const expOut = document.getElementById('expensesOutput');
        if (!expenses.length) {
          expOut.innerHTML = '<li class="py-3 text-muted text-center">Sin gastos aún. Agrega uno arriba.</li>';
        } else {
          expOut.innerHTML = expenses.map((e) => {
            const splitList = Array.isArray(e.split) && e.split.length ? e.split : MEMBERS;
            const amt = Number(e.amount || 0);
            const perHead = amt / splitList.length;
            balances[e.payer] = (balances[e.payer] || 0) + amt;
            splitList.forEach((person) => {
              balances[person] = (balances[person] || 0) - perHead;
            });
            return `
              <li class="py-2.5 flex items-center justify-between gap-2">
                <div class="min-w-0">
                  <div class="font-semibold text-ink truncate">${e.desc}</div>
                  <div class="text-[11px] text-muted">Pagó ${e.payer} · Entre ${splitList.length}</div>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                  <span class="font-bold text-ink">$${amt.toLocaleString('es-MX', { minimumFractionDigits: 2 })}</span>
                  <button type="button" data-del-exp="${e.id}" class="text-rose-600 hover:underline text-[11px]">Borrar</button>
                </div>
              </li>
            `;
          }).join('');

          expOut.querySelectorAll('[data-del-exp]').forEach((btn) => {
            btn.addEventListener('click', () => {
              expenses = expenses.filter((x) => x.id !== btn.dataset.delExp);
              saveExpenses();
              renderTricount();
            });
          });
        }

        const debtors = [];
        const creditors = [];
        Object.entries(balances).forEach(([person, bal]) => {
          if (bal < -0.5) debtors.push({ person, amt: -bal });
          else if (bal > 0.5) creditors.push({ person, amt: bal });
        });

        const transfers = [];
        let i = 0, j = 0;
        while (i < debtors.length && j < creditors.length) {
          const pay = Math.min(debtors[i].amt, creditors[j].amt);
          transfers.push(`${debtors[i].person} → ${creditors[j].person}: $${pay.toFixed(2)} MXN`);
          debtors[i].amt -= pay;
          creditors[j].amt -= pay;
          if (debtors[i].amt < 0.5) i++;
          if (creditors[j].amt < 0.5) j++;
        }

        const setOut = document.getElementById('settlementsOutput');
        setOut.innerHTML = transfers.length
          ? transfers.map((t) => `<li class="px-3 py-2 rounded-xl bg-ivory border border-line text-ink font-medium">${t}</li>`).join('')
          : '<li class="text-muted">Todos los saldos están equilibrados.</li>';
      }

      document.getElementById('tricountForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const desc = document.getElementById('expDesc').value.trim();
        const amount = Number(document.getElementById('expAmount').value);
        if (!desc || !(amount > 0)) return;
        expenses.unshift({
          id: String(Date.now()),
          desc,
          amount,
          payer: expPayerSelect.value,
          split: Array.from(selectedSplit)
        });
        saveExpenses();
        renderTricount();
        e.target.reset();
        showToast('Gasto agregado a Tricount');
      });

      document.getElementById('btnResetExpenses').addEventListener('click', () => {
        expenses = [];
        saveExpenses();
        renderTricount();
        showToast('Gastos reiniciados');
      });

      // Votación & Ranking (16 integrantes)
      const voterSelect = document.getElementById('voterSelect');
      MEMBERS.forEach((m) => {
        const opt = document.createElement('option');
        opt.value = m;
        opt.textContent = m;
        voterSelect.appendChild(opt);
      });

      function loadVotes() {
        try {
          const raw = localStorage.getItem(STORAGE_VOTES);
          if (raw) return JSON.parse(raw);
        } catch (e) {}
        return {};
      }
      let votes = loadVotes();

      function saveVotes() {
        try { localStorage.setItem(STORAGE_VOTES, JSON.stringify(votes)); } catch (e) {}
      }

      function renderVoteForm() {
        const member = voterSelect.value;
        const memberMap = votes[member] || {};
        const container = document.getElementById('voteRowsContainer');

        container.innerHTML = VOTE_ITEMS.map((item) => {
          const current = memberMap[item.id] || { stance: '', rank: '' };
          const stanceBtn = (val, label, activeCls) => `
            <button type="button" data-stance="${item.id}:${val}" class="px-2 py-1 rounded-lg text-[10px] font-semibold border ${
              current.stance === val ? activeCls : 'bg-white text-muted border-line'
            }">${label}</button>
          `;
          const rankOpts = [''].concat(Array.from({ length: VOTE_ITEMS.length }, (_, k) => String(k + 1)));
          return `
            <div class="p-2.5 rounded-xl bg-ivory border border-line space-y-2">
              <div class="flex items-center justify-between gap-2">
                <div class="text-xs font-bold text-ink">${item.name} <span class="text-muted font-normal">(${item.type})</span></div>
                <select data-rank="${item.id}" class="vote-rank-select px-2 py-1 rounded-lg bg-white border border-line text-[11px] font-semibold text-ink">
                  ${rankOpts.map((r) => `<option value="${r}" ${current.rank === r ? 'selected' : ''}>${r ? '#' + r : 'Orden'}</option>`).join('')}
                </select>
              </div>
              <div class="flex gap-1.5">
                ${stanceBtn('love', 'Me encanta', 'bg-emerald-600 text-white border-emerald-600')}
                ${stanceBtn('maybe', 'Iría', 'bg-amber-500 text-white border-amber-500')}
                ${stanceBtn('no', 'No iría', 'bg-rose-600 text-white border-rose-600')}
              </div>
            </div>
          `;
        }).join('');

        container.querySelectorAll('[data-stance]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const [pid, stance] = btn.dataset.stance.split(':');
            votes[member] = votes[member] || {};
            votes[member][pid] = { ...(votes[member][pid] || {}), stance };
            saveVotes();
            renderVoteForm();
            renderVoteLeaderboard();
          });
        });

        container.querySelectorAll('.vote-rank-select').forEach((sel) => {
          sel.addEventListener('change', () => {
            const pid = sel.dataset.rank;
            votes[member] = votes[member] || {};
            votes[member][pid] = { ...(votes[member][pid] || {}), rank: sel.value };
            saveVotes();
            renderVoteLeaderboard();
          });
        });
      }

      function computeVoteStats() {
        let completedMembers = 0;
        MEMBERS.forEach((m) => {
          const entry = votes[m];
          if (entry && Object.values(entry).some((v) => v && v.stance)) completedMembers++;
        });

        const stats = VOTE_ITEMS.map((item) => {
          let love = 0, maybe = 0, no = 0, score = 0;
          MEMBERS.forEach((m) => {
            const v = (votes[m] || {})[item.id];
            if (!v) return;
            if (v.stance === 'love') { love++; score += 3; }
            else if (v.stance === 'maybe') { maybe++; score += 1; }
            else if (v.stance === 'no') { no++; score -= 2; }
            if (v.rank) score += Math.max(0, 10 - Number(v.rank));
          });
          return { ...item, love, maybe, no, score };
        }).sort((a, b) => b.score - a.score);

        return { completedMembers, stats };
      }

      function renderVoteLeaderboard() {
        const { completedMembers, stats } = computeVoteStats();
        document.getElementById('votesCompletionBadge').textContent = `${completedMembers}/16`;
        document.getElementById('statusVotesText').textContent = `🗳️ Votación grupal: ${completedMembers}/16 votos listos`;

        document.getElementById('voteLeaderboard').innerHTML = stats.map((s, idx) => `
          <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-ivory border border-line">
            <div class="min-w-0">
              <span class="text-[11px] font-bold text-coastal mr-1">#${idx + 1}</span>
              <span class="font-semibold text-ink">${s.name}</span>
            </div>
            <span class="shrink-0 font-mono text-[11px] text-muted">💚${s.love} 🙂${s.maybe} 🚫${s.no}</span>
          </div>
        `).join('');
      }

      voterSelect.addEventListener('change', renderVoteForm);

      // WhatsApp copy actions
      document.getElementById('btnCopyWhatsApp').addEventListener('click', () => {
        const txt = [
          '🌊 *Chacala Trip · Guía Interactiva*',
          '👥 16 integrantes (3 el Mar 29 + 13 el Mié 30) · 4 coches',
          '🏨 Hospedaje 1: https://maps.app.goo.gl/qTEBWGDSiez7V3Cs5',
          '🏨 Hospedaje 2: https://maps.app.goo.gl/eAMd9TBXakQ4H5vg9',
          '• Mar 29: 1 coche (3 personas)',
          '• Mié 30: 3 coches (13 personas) · Playa Chacala & Bustamante’s',
          '• Jue 31: Camarón (Pescadería Vargas), aguachile/ceviche y tacos',
          '• Vie 1: Ballenas ($500 c/u), recalentado y playas',
          '• Sáb 2: Desayuno incluido y regreso a GDL',
          'Nota: Lalaxtli cierra los martes; se reubica en días abiertos.'
        ].join('\n');
        copyText(txt, 'Resumen de Chacala Trip copiado para WhatsApp');
      });

      document.getElementById('btnCopyVotesWhatsApp').addEventListener('click', () => {
        const { completedMembers, stats } = computeVoteStats();
        const lines = stats.map((s, i) => `${i + 1}. ${s.name} — 💚${s.love} 🙂${s.maybe} 🚫${s.no}`);
        copyText([`🗳️ *Ranking Chacala Trip (${completedMembers}/16)*`, ...lines].join('\n'), 'Ranking copiado para WhatsApp');
      });

      // Bottom tab navigation
      const tabButtons = Array.from(document.querySelectorAll('.bottom-tab'));
      const panels = Array.from(document.querySelectorAll('[data-panel]'));
      const mainScroll = document.getElementById('mainScroll');

      function setActiveTab(tabName) {
        panels.forEach((p) => p.classList.toggle('hidden', p.dataset.panel !== tabName));
        tabButtons.forEach((b) => {
          const active = b.dataset.tab === tabName;
          b.className = 'bottom-tab flex flex-col items-center justify-center py-1.5 rounded-xl transition ' +
            (active ? 'bg-coastal/10 text-coastal font-bold' : 'text-muted font-medium hover:text-ink');
        });
        mainScroll.scrollTop = 0;
      }

      tabButtons.forEach((btn) => btn.addEventListener('click', () => setActiveTab(btn.dataset.tab)));

      renderTricount();
      renderVoteForm();
      renderVoteLeaderboard();
      setActiveTab('inicio');
    })();
  </script>
</body>
</html>
