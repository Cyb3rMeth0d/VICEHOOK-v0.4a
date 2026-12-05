<div align="center">

# 🌴 ViceHook v0.4a — Mod Menu (Edición Español PS5)

**Payload ELF para PS5 con interfaz neón Vice City, traducción completa al castellano, emoticonos nativos en el menú principal, controles DualSense optimizados (`L3 + ◯`) y detección automática del HUD.**

[![Plataforma](https://img.shields.io/badge/Plataforma-PS5%20ELF%20Payload-0070D1?style=for-the-badge&logo=playstation&logoColor=white)](#requisitos-e-instalación-en-ps5)
[![Requisito](https://img.shields.io/badge/Requisito-ps5debug--NG-22c55e?style=for-the-badge)](https://github.com/Pharaoh2k/ps5debug-NG)
[![Idioma](https://img.shields.io/badge/Idioma-Castellano%20(ES)-ff4fa3?style=for-the-badge)](#novedades-de-esta-edición)
[![Tema](https://img.shields.io/badge/Tema-ViceHook%20v0.4a-53e1ef?style=for-the-badge)](#novedades-de-esta-edición)
[![Controles](https://img.shields.io/badge/Abrir%20Menú-L3%20%2B%20Círculo-7c3aed?style=for-the-badge)](#controles-dualsense)

</div>

---

## ✨ Novedades de esta edición

- **Traducción completa al castellano**: `411` cadenas únicas de interfaz traducidas, categorías completas de teletransporte, vehículos, modelos, armas y **524 prendas/conjuntos** reconstruidos dentro del pool `kWdText`.
- **Tema visual ViceHook v0.4a**: Degradados neón cian/magenta, barra de desplazamiento redondeada, cabecera personalizada (`ViceHook` / `v0.4a` / `https://cyb3rmeth0d.com`) y pie de página `Hecho por Cyb3rMeth0d` flanqueado por dos diablos rojos nativos (`blip_emoji_devil_red`) y palmeras laterales.
- **Menú Principal 100% con emoticonos nativos (`blip_emoji_*`)**: Cada fila principal usa su propio icono emoji del binario del juego.
- **Posición optimizada (`ShiftX: -200 px`)**: Desplazado hacia la izquierda para mejorar el encuadre en pantalla y evitar recortes en valores y deslizadores.
- **Apertura rápida con `L3 + Círculo`**: Con supresión de cierre accidental (`Back`) en el frame de activación y notificación inicial estilizada con iconos nativos de botones.
- **Búsqueda automática y continua del HUD (`-AutoFindHud`)**: Escanea el proceso en ejecución hasta encontrar el puntero HUD aunque el payload se inyecte antes de cargar la partida, reintenta si el puntero queda inactivo (>60 frames sin tick) y bloquea la apertura mientras `hud == 0` para evitar fallos en el menú.

---

## 🎮 Controles (DualSense)

| Acción | Botón / Combinación |
|---|---|
| **Abrir / Cerrar menú** | **`L3 + ◯` (Círculo)** |
| **Navegar arriba / abajo** | **Cruceta `▲` / `▼`** |
| **Cambiar valores / deslizadores / listas** | **Cruceta `◀` / `▶`** |
| **Entrar en submenú / activar opción** | **`✕` (Cruz)** |
| **Volver atrás / cerrar** | **`◯` (Círculo)** |
| **Nitro vehículo** *(cuando está activo)* | **`L3`** |
| **Salto vehículo** *(cuando está activo)* | **`L3`** |
| **Vuelo libre (noclip)** *(cuando está activo)* | **`L1`** bajar · **`R1`** subir · **`L3`** rápido |
| **Fuego rápido (armas)** *(cuando está activo)* | Mantener **`R2`** |

---

## 📋 Catálogo completo de funciones

### Menú Principal (`kMain`)

| Icono | Categoría | Blip interno |
|:---:|---|---|
| 💀 | **Menú Personal** | `blip_emoji_skull` |
| ⭐ | **Estadísticas** | `blip_emoji_star` |
| 👮 | **Nivel de búsqueda** | `blip_emoji_police_officer` |
| 👽 | **Teletransporte** | `blip_emoji_alien` |
| 😎 | **Modelo del jugador** | `blip_emoji_sunglasses` |
| 🚗 | **Menú de vehículos** | `blip_emoji_vehicle` |
| 🔫 | **Menú de armas** | `blip_emoji_gun` |
| 💣 | **Menú del mundo** | `blip_emoji_bomb` |
| 🔥 | **Menú varios** | `blip_emoji_fire` |
| ⚙️ | **Menú depuración** | — |

---

### 💀 1. Menú Personal
- **Salud y protección**: Modo dios, Salud infinita (ragdoll), Sin caídas (ragdoll), Aliento infinito, Curación completa y Recargar blindaje.
- **Resistencia y estado**: Resistencia infinita, Concentración infinita, Limpiar jugador, Bloquear sudor y Sudor (`0–100%`).
- **Sigilo y búsqueda**: Todos te ignoran.
- **Movimiento y habilidades**:
  - Supersalto + Altura de salto (`1–10`).
  - Supercarrera (`x2`, `x3`, `x4`, `x5`).
  - Invisible.
  - Cámara lenta (`No`, `75%`, `50%`, `25%`).
  - Vuelo libre (`L1`/`R1`/`L3`) + Velocidad sin colisión (`Lento`, `Normal`, `Rápido`, `Muy rápido`, `Máx.`).
- **Campo de fuerza**: `No`, `Empujar`, `Destruir`, `Empujar + Destruir`.

### ⭐ 2. Estadísticas
- **Jason y Lucia**:
  - Relación (`En reserva`, `Cómplices`, `Locos de amor`, `Juntos en racha`).
  - Puntos de relación (`0–100`).
- **Lucia y Jason (perfil independiente para cada protagonista)**:
  - Perfil criminal (`Psicópata`, `Despiadado`, `Curtido`, `Profesional`) y Restablecer perfil.
  - Salud máxima, Resistencia máxima, Resistencia cuerpo a cuerpo máx. y Concentración máxima (`0–100`).
  - Acceso directo **Máximo en todo**.
- **Dinero**:
  - Añadir efectivo, Añadir al banco, Quitar efectivo y Quitar del banco (`$1,000`, `$10,000`, `$100,000`, `$1,000,000`, `$10,000,000`).

### 👮 3. Nivel de búsqueda
- **Monitor en tiempo real**: Muestra Nivel, Puntos y estado de la Policía.
- **Control de estrellas**:
  - Fijar estrellas (`0–6`).
  - Limpiar búsqueda / perder policía.
  - Restablecer ropa y cara.
  - Bloquear búsqueda y Nunca buscado.
- **Comportamiento policial**:
  - La policía te ignora y Los delitos no dan estrellas.
  - Dificultad policial (`Juego`, `Muy fácil`, `Fácil`, `Normal`, `Difícil`, `Muy difícil`).

### 👽 4. Teletransporte
- **Acciones rápidas**:
  - Ir al marcador e Ir al objetivo.
  - Vehículo más cercano (filtro `Todos / Coches / Motos / Aeronaves / Barcos` y distancia mínima `0–500 m`).
  - Último vehículo usado (`Conductor / Pasajero`) y lista de Vehículos personales.
  - Teletransporte adelante (`5–500 m`).
  - Guardar posición actual e Ir a posición guardada.
- **Lugares (`48` categorías)**: Abandonados, Actividades, Aeropuertos, Bancos, Barberías, Bares y clubes, Concesionarios, Lavaderos de coches, Tiendas de ropa, Tiendas 24 horas, Cargadores eléctricos, Electrónica, Estaciones de bomberos, Comida y bebida, Territorio de bandas, Garajes, Gasolineras, Armerías, Gimnasios, Hospitales, Hoteles y moteles, Casas, Zonas de caza, Depósitos de vehículos, Industrial, Joyerías, Lugares emblemáticos, Licorerías, Casas de préstamos, Puertos deportivos, Talleres, Oficinas, Casas de empeño, Pay 'n' Spray, Farmacias, Comisarías, Prisiones, Residencial, Zonas restringidas, Refugios, Servicios, Barcos, Galerías de tiro, Tiendas de tatuajes, Estaciones de transporte, Transporte, Suministros y Otros.
- **Secretos (`26` categorías)**: `18` colecciones de cartas coleccionables, Cementerios, Descubribles, Lugares emblemáticos, Curiosidades, Naufragios, Estatuas, Vehículos ocultos y Miradores.

### 😎 5. Modelo del jugador
- **Cambiar modelo (`17` categorías)**: Personajes principales, Personajes de la historia, Animales (Perros, Gatos, Aves, Peces y vida marina, Reptiles y anfibios, Granja, Salvajes), Policía y servicios uniformados, Servicios de emergencia, Bandas, Trabajadores (Tiendas y locales / Otros empleos), Playa y turistas, Peatones (Hombres / Mujeres).
- **Cambiar conjunto (`13` grupos / `524` presets en castellano)**: Cambio rápido de ropa, peinados, sombreros/gorras, gafas, sujetadores, camisetas, uñas, mangas, variantes y conjuntos listos.

### 🚗 6. Menú de vehículos
- **Generador (`24` clases)**: *Super, Sports, Sports Classics, Muscle, Coupes, Sedans, Compacts, SUVs, Pickups, Off-Road, Vans, Motorcycles, Cycles, Boats, Helicopters, Planes, Emergency, Military, Trucks, Service, Industrial, Utility, Trailers, Trains*.
  - Opciones al generar: Aparecer dentro, Eliminar anterior generado, Estilo aleatorio, Generar personalizado y Eliminar último generado.
- **Reparaciones rápidas y protección**: Reparar vehículo, Reparar motor, Rellenar combustible y carga, Enderezar vehículo, Modo dios, Neumáticos antibalas, Quitar rastreador (sin policía), Bloquear puertas y Autoenderezar.
- **Conducción especial**: Nitro (`L3`), Nitro infinito, Impulso ahora, Salto (`L3`), Pegar al suelo, Conducir en el aire y Conducir sobre el agua.
- **Tuning, pintura y handling**:
  - **Pintura**: Color (`0–140`), Acabado (`Brillo`, `Metálico`, `Mate`, `Satinado`, `Mate metálico`, `Satinado metálico`, `Cromo`), Pintura arcoíris y Velocidad arcoíris (`1–10`).
  - **Personalizar**: *Ruedas* (`Urbano`, `Muscle`, `Todoterreno`, `Retro`, `Otros`), *Carrocería*, *Luces y cristales*, *Cosméticos*, *Rendimiento*, *Interior* y *Extras*.
  - **Conducción (Handling)**: Potencia motor, Fuerza freno, Freno de mano, Agarre, Agarre derrape, Masa, Altura susp. y Giro volante.
  - **Estado y carrocería**: Lavar, Suciedad (`0–100%`), Luces (`Auto / No / Sí`), Abrir puertas y Alarma.
- **Destrucción**: Apagar motor, Vaciar combustible, Reventar neumáticos, Destruir carrocería y Explotar vehículo.

### 🔫 7. Menú de armas
- **Dar arma (`14` clases)**: *Pistols, Revolvers, Submachine Guns, Shotguns, Assault Rifles, Tactical Rifles, Sniper Rifles, Machine Guns, Launchers, Explosives, Special, Melee, Sports, Equipment*.
- **Munición y combate**: Munición máxima, Recargar cargador, Munición infinita, Sin recarga, Muerte de un tiro y Fuego rápido (mantener `R2`).
- **Balas explosivas (`29` modos)**: *No, Granada, Bomba lapa, Cóctel molotov, Gran incendio, Alto octanaje, Cohete, Torpedo, Dinamita, Pila de dinamita, Relámpagos, Fuegos artificiales, Bombona de gas, Chorro de llamas, Chorro de agua, Coche, Avión, Tren, Cisterna, Camión, Helicóptero, Barco, Surtidor, Farol, Humo, Gas lacrimógeno, Vapor, Extintor y Excremento de ave*.
- **Armas divertidas**: Pistola teletransporte y Disparar vehículos.

### 💣 8. Menú del mundo
- **Menú del clima**:
  - Clima natural y Mantener clima elegido.
  - Olas y viento (`Juego`, `Calma`, `Luz`, `Medio`, `Fuerte`, `Tormenta`, `Huracán`) y `10` niveles de Nubes.
  - `14` estados de clima: Soleado, Despejado, Nubes, Nublado, Muy nublado, Brumoso, Niebla, Llovizna, Chubasco, Lluvia, Truenos, Tormenta eléctrica, Huracán y Tormenta de arena.
- **Menú de hora**: Sincronizar con reloj consola, Hora (`0–23`), Minuto (`0–59`), Congelar hora, `+1 hora`, `-1 hora` y 7 preajustes rápidos (`00:00`, `05:00`, `08:00`, `12:00`, `16:00`, `19:00`, `22:00`).
- **Menú del agua**: Nivel del agua (`-50` a `300 m`), Aspecto del agua (`11` estilos, desde *Cristalina* y *Turquesa tropical* hasta *Rojo sangre*, *Verde tóxico* o *Petróleo negro*) y Altura de olas (`0–120`).
- **Caos**: Caos de peatones (`No / Disturbios / Agresivo / Purga`), Armar peatones cercanos, Rayo al apuntar y Tormenta eléctrica.

### 🔥 9. Menú varios
- **Modo 60 FPS**: Activa/desactiva el modo 60 FPS.
- **Cámara y postefectos**:
  - Limpiar efecto.
  - **Efectos de pantalla** (`196` filtros).
  - **Cámara y color** (`173` preajustes).
  - **Niebla y bruma** (`8` preajustes).

### ⚙️ 10. Menú depuración
- **Vista previa**: Prueba de interruptores, deslizadores, listas, submenús y sonidos UI.
- **Notificaciones**: Pruebas de Ayuda (sup. izq.), Feed/Noticias (derecha), Banners centrales, Texto de objetivo y limpieza.
- **ESP de NPCs**: Líneas guía, Caja, Esqueleto y Círculo en cabeza; 9 colores (`Blanco, Rojo, Verde, Azul, Amarillo, Rosa, Cian, Naranja, Negro`); grosor (`1–6 px`); filtros (*También animales*, *También NPCs muertos*, *Solo NPCs en pantalla*); distancia máxima (`10–500 m`); Anclar al mundo y Compensación de lag (`0–30` frames).
- **Fuentes, Sonidos y Texturas**: Selector de fuentes (`cabecera`, `pie`, `opciones`), explorador de sonidos HUD, iconos del mapa, imágenes y animaciones Scaleform.

---

## 🚀 Requisitos e instalación en PS5

### Requisitos imprescindibles
- Consola **PS5** con jailbreak y cargador de payloads (`elfldr` en el puerto `9021` o Payload Manager).
- **[ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG)** cargado y activo en la PS5 *(necesario para iniciar e inyectar el mod menu)*.
- Binario del mod menu: **`VICEHOOK_v0.4a.elf`** (`1,061,400` bytes).

### Pasos de carga
1. Inicia el jailbreak en tu PS5 y carga **[ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG)**.
2. Arranca el juego en la PS5 *(gracias a `-AutoFindHud`, aunque inyectes antes de cargar la partida, el menú seguirá buscando el HUD automáticamente hasta engancharse)*.
3. Envía **`VICEHOOK_v0.4a.elf`** a tu PS5 (por `elfldr` en el puerto `9021` o Payload Manager):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\LeonidaLoaderRebuild\send_payload.ps1 `
       -File .\VICEHOOK_v0.4a.elf -PS5 192.168.1.50
   ```
   *(Sustituye `192.168.1.50` por la IP local de tu PS5).*
4. Verás la notificación en pantalla:
   > **ViceHook v0.4a cargado — Ábrelo con `L3 + ◯` — Hecho por Cyb3rMeth0d**
5. Pulsa **`L3 + Círculo`** para abrir y cerrar el menú.

---

## 📦 Verificación de integridad (`VICEHOOK_v0.4a.elf`)

- **Tamaño**: `1,061,400` bytes
- **SHA-256**: `D03FFAB786F82873604870EE712C946C87A52763AED2F21A2CDD6720D633896D`

---

<div align="center">

**Hecho por Cyb3rMeth0d · Edición ViceHook v0.4a (ES)**

</div>
