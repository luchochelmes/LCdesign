# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Dueños de negocios locales en Córdoba, Argentina (barberías, indumentaria, gastronomía, distribuidoras, tiendas) que necesitan presencia online — una web, un sistema de turnos o una app a medida — y no tienen equipo técnico propio. Suelen decidir y pagar directamente, sin intermediarios ni departamento de IT.

## Product Purpose

Chedesign es el portfolio/landing de Luciano Chelmes, freelancer que diseña y desarrolla páginas web, sistemas de turnos y apps a medida para negocios locales. La página existe para generar contacto (WhatsApp/email) con dueños de negocio que quieren un sitio propio. Éxito = el visitante escribe por WhatsApp o mail para pedir un presupuesto.

## Positioning

Rapidez + trato directo 1 a 1: una web simple queda online en 7 días, y el cliente habla siempre con la misma persona (Luciano), de la idea al sitio publicado — sin agencia ni intermediarios. El precio es accesible porque es un desarrollador independiente (estudiante de Ingeniería en Sistemas) construyendo su trayectoria, no una agencia con estructura de costos mayor.

## Operating Context

- El contacto se resuelve 100% por WhatsApp (link con mensaje prearmado) o mail; no hay formulario propio con backend.
- El sitio muestra trabajos reales ya entregados (con link al sitio en vivo de cada cliente) como prueba social principal.
- Deploy en Vercel (`chedesign.vercel.app`), repo en GitHub (`luchochelmes/LCdesign`), deploy automático al pushear a `main`.

## Capabilities and Constraints

- Sitio estático: HTML + CSS inline + un motor de templating propio minimal (`support.js`: `sc-for`, interpolación `{{ }}`, `this.setState`), sin framework ni build step, sin backend ni base de datos.
- Catálogo de proyectos (`proyectos`) y reseñas (`testimonios`) viven como arrays de datos directamente en `index.html`.
- No hay formulario de contacto ni de reseñas con backend propio todavía — está pendiente de decisión si se agrega (requeriría elegir un proveedor de base de datos, ver Evidence on Hand).

## Brand Commitments

- Nombre de marca: **Chedesign**. Firma personal: Luciano Chelmes.
- Paleta e identidad visual ya establecidas: fondo crema (#F4F3EC), verde oscuro (#1E4230) y verde oliva (#8A9A4B) como acentos, tipografía Archivo (títulos) + Karla (cuerpo).
- Tono de voz: cercano, directo, sin jerga corporativa ("Escribime por WhatsApp", "Contame qué necesitás").

## Evidence on Hand

- 12 proyectos reales entregados, cada uno con link al sitio en producción: QCortesano, Tossi Barbería, LBestudio, Illios, Onze, Mate, AFA, Emme Distribuidora, Orbe, Fufa Food, Homer, Decants Córdoba.
- Las reseñas de clientes en `testimonios` combinan citas reales (Valentín/QCortesano, Diego/Tossi, Daniela/Illios) con tres citas redactadas por encargo del dueño del sitio para Sebastián/Onze, Bautista/Mate y Mateo/Orbe, basadas en el contexto real de cada proyecto pero no verificadas palabra por palabra con esos clientes. Trabajo futuro no debe inventar reseñas adicionales sin que el dueño las pida explícitamente.
- Sin base de datos ni servicio externo contratado todavía para guardar reseñas enviadas por visitantes (quedó pendiente de decisión: Supabase vs. Vercel KV/Upstash, y si se moderan antes de publicar).

## Product Principles

1. El visitante decide escribir por WhatsApp o mail — todo en la página empuja hacia ese único objetivo de conversión.
2. Un solo responsable, de punta a punta: la narrativa de "hablás siempre conmigo" es el diferencial y debe reflejarse en cada sección nueva (sin lenguaje de "equipo" o "departamento").
3. Prueba por evidencia real: cada proyecto nuevo que se agregue debe tener un sitio en vivo verificable, no mockups.
4. Rapidez y simplicidad del propio sitio como demostración del servicio que se vende (carga liviana, sin frameworks pesados, estático).

## Accessibility & Inclusion

Sin requisito de accesibilidad específico confirmado por el dueño del sitio. El sitio ya respeta `prefers-reduced-motion` en sus animaciones (reveal-on-scroll, marquee de opiniones); mantener ese comportamiento en trabajo futuro.
