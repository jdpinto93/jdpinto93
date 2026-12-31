<div align="center">

<h1>Escala Tu App</h1>

<p>Ingeniería de software a medida, comercio electrónico, sistemas ERP y automatización con IA.</p>

<p>
  <a href="https://escalatuapp.com/"><img src="https://img.shields.io/badge/Sitio_web-escalatuapp.com-111827?style=flat-square" alt="Sitio web oficial" /></a>
  <a href="https://vormir.app/"><img src="https://img.shields.io/badge/Producto-vormir.app-0F766E?style=flat-square" alt="Vormir ERP y POS" /></a>
  <a href="mailto:contacto@escalatuapp.com"><img src="https://img.shields.io/badge/Contacto-contacto%40escalatuapp.com-2563EB?style=flat-square" alt="Correo de contacto" /></a>
  <a href="https://github.com/jdpinto93"><img src="https://img.shields.io/badge/GitHub-%40jdpinto93-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub @jdpinto93" /></a>
</p>

</div>

Somos el equipo de ingeniería de [Escala Tu App](https://escalatuapp.com/), liderado por José Pinto (`@jdpinto93`). Desarrollamos y mantenemos aplicaciones web, tiendas en línea, sistemas ERP/POS, conectores de inventario y herramientas internas para empresas en Venezuela, México, Chile y Estados Unidos.

Nuestro producto propio es [Vormir](https://vormir.app/), una plataforma ERP y POS multimoneda con storefront SaaS multi-tenant.

## Áreas de trabajo

- **Sistemas ERP, POS y paneles operativos.** Facturación, inventario multisucursal, compras, cuentas por cobrar y pagar, nómina y control por roles.
- **Comercio electrónico y catálogos B2B/B2C.** Tiendas en línea, portales mayoristas, conciliación de pagos y sincronización con proveedores.
- **Aplicaciones en el edge.** Desarrollos nuevos y migraciones desde Next.js y PostgreSQL hacia Astro 7.5 SSR, React 19 y Cloudflare Workers.
- **Herramientas internas y automatización.** Extensiones de Chrome, agentes de escritorio en Windows, aplicaciones de producción audiovisual y utilidades de diagnóstico.
- **Implementaciones comerciales.** También entregamos sitios estáticos y embudos HTML/CSS/JS para clientes que operan sobre GoHighLevel.

## Producto propio: Vormir

[Vormir](https://vormir.app/) es nuestro sistema ERP y punto de venta para operaciones comerciales multimoneda.

| Componente | Descripción | Tecnologías |
| :--- | :--- | :--- |
| ERP y POS web | Procesa ventas en bolívares y dólares con tasa BCV, verificación de Pago Móvil, integración con Cashea, inventario multisucursal, compras, cuentas por cobrar y pagar, nómina y reportes. Incluye una vertical para tiendas de repuestos. | Laravel 13, Filament 5, Inertia.js, React |
| Agente fiscal Windows | Servicio local en segundo plano para Windows 10 y 11. Conecta el POS web con impresoras fiscales SENIAT por puerto serial/USB, impresoras carta y A4 sin diálogo del navegador e impresoras térmicas ESC/POS de 58mm y 80mm. | C# / .NET 8 (Windows), puente .NET Framework 4.8 (x86), serial/USB, winspool.drv |
| Storefront SaaS | Tienda en línea multi-tenant conectada al ERP mediante un contrato API v1.1 versionado. | Astro 5 SSR, React 19, Tailwind CSS, Zod, Zustand, Cloudflare Workers |

## Portafolio de proyectos

Para proteger la confidencialidad de nuestros clientes, los proyectos de terceros omiten dominios en producción y detalles internos de autenticación o seguridad. Los proyectos privados o de holdings aparecen anonimizados por sector.

<details>
<summary><strong>Ver portafolio completo de proyectos en producción (+25 sistemas)</strong></summary>

### Sistemas ERP, POS y plataformas SaaS

| Proyecto | Descripción | Stack principal |
| :--- | :--- | :--- |
| [Vormir](https://vormir.app/) | ERP y POS multimoneda, agente fiscal para Windows y storefront SaaS multi-tenant. | Laravel 13, Filament 5, .NET 8, Astro 5, React 19, Cloudflare Workers |
| [Escala Tu App](https://escalatuapp.com/) | Sitio público, catálogo de servicios, portafolio, CRM operativo, módulo financiero y estudio de marketing con IA. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Bigcom | Tienda y panel administrativo en producción con motor de sincronización de catálogos, homologación de proveedores, reglas de precios y generación de banners con IA. | Next.js 16, React 19, PostgreSQL, Drizzle ORM, Laravel 13, Filament 5, Horizon |
| NexoDrops | Plataforma de automatización eCommerce para vendedores de tecnología con fichas técnicas, catálogo sincronizado y cobros en línea. | Next.js 16, React 19, PostgreSQL, Drizzle ORM |
| Ordena Fácil | Punto de venta PWA para restaurantes con carta digital, pantallas para TV, panel administrativo, módulo de reparto y portal de socios. | Next.js 16, React 19, Serwist PWA, Cloud Functions, Genkit |
| Pharmacy System | Gestión farmacéutica dividida en cuatro paneles (administración, compras, inventario y ventas) con lotes, principios activos, traslados entre almacenes, cajas y turnos. | Laravel 13, Filament 5 |
| Plataforma de movilidad | Backend administrativo (tarifas, zonas, conductores, billeteras, retiros, botón de pánico y rastreo en tiempo real) y aplicación móvil. | Laravel 12, Filament 5, Horizon, Reverb, Expo / React Native |
| Ploutus Lab | Plataforma de educación financiera para niños con fichas A4 imprimibles generadas con IA y aplicación de escritorio (Ploutus Studio) para producción de video con Gemini. | Web: Next.js 16, React 19, Genkit, Stripe. Studio: Electron, React 18, SQLite |
| Krafta | Plataforma venezolana de print-on-demand con editor visual de diseños, Template Studio y seguimiento entre clientes, creadores y talleres. | Next.js 16, Prisma, PostgreSQL |

### Comercio electrónico y portales web

| Proyecto | Descripción | Stack principal |
| :--- | :--- | :--- |
| Florería Bella Primavera | Tienda en línea y panel administrativo con pagos locales, migrados desde Next.js a Cloudflare Workers. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Laboratorio privado de análisis | Plataforma eCommerce privada con verificación de certificados de análisis (COA) por lote, atribución de socios y operaciones POS. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Los Sabores de México | Menú digital bilingüe (ES/EN) y panel administrativo para restaurante en Montebello, CA. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Biosen | Comercio B2B PWA para distribución mayorista de lácteos y productos venezolanos. | Next.js 15, React 18, PostgreSQL, Drizzle ORM, Genkit |
| Blanco & Prieto | Sitio web y panel administrativo para servicios multigráficos. | Next.js 16, React 19, PostgreSQL, Drizzle ORM |
| One Travel México | Directorio nacional de hoteles y experiencias en México. | Next.js 16, React 19, PostgreSQL, Drizzle ORM |
| Fluffy Pancakes | Sitio web, menú digital y panel administrativo para restaurante en Santa Ana, CA. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Fernanda Store | Base web modular con renderizado en el edge y panel de gestión. | Astro 7.5, React 19, Cloudflare Workers, Drizzle ORM |
| Nucleus | Sitio de presentación para plataforma de facturación electrónica en la nube. | HTML, CSS, JavaScript |

### Logística internacional y comercio exterior

Conjunto de sistemas para un holding logístico internacional. Varios proyectos cuentan con migración desde Next.js hacia Astro 7.5 SSR sobre Cloudflare Workers.

| Proyecto | Descripción | Stack principal |
| :--- | :--- | :--- |
| Plataforma de casilleros y aduana | Logística multimodal, casilleros internacionales y aduana directa con portal de clientes y panel administrativo. | Astro 7.5, React 19, Cloudflare Workers, Next.js |
| Agencia de viajes y CRM/CMS | Catálogo de destinos y paquetes turísticos, blog editorial y panel CRM/CMS privado. | Astro 7.5, React 19, Cloudflare Workers, Next.js 15 |
| Cotizador logístico B2B | Sitio corporativo bilingüe (ES/EN), cotizador y CRM B2B para carga multimodal, procura en China y gestión aduanal. | Astro 7.5, React 19, Cloudflare Workers, Next.js |
| Tienda mayorista y conector | Comercio electrónico y panel administrativo conectados a un motor de sincronización de inventario, marcas y precios. | Next.js, PostgreSQL, Drizzle ORM, Laravel 13, Filament 5 |
| Portal de agencia aduanal | Sitio corporativo para operador logístico y agente de aduanas. | Astro 7.5, React 19, Cloudflare Workers, Next.js |
| Portal corporativo y dossier | Sitio corporativo y dossier interactivo con gráficos y exportación a PDF. | Astro 7.5, React 19, Cloudflare Workers, React, Vite, Chart.js, jsPDF |
| Holding empresarial y división energética | Sitio corporativo del holding, dossier interactivo y portal de su división de proyectos especiales. | Astro 7.5, React 19, Cloudflare Workers, React, Vite |

### Herramientas internas, producción audiovisual y utilidades

| Proyecto | Descripción | Stack principal |
| :--- | :--- | :--- |
| Auditor Web IA | Extensión de Chrome (Manifest V3 con Side Panel) y servidor puente local que audita seguridad pasiva, SEO y stack tecnológico, y exporta el informe a Google Docs. | Chrome Extensions MV3, Node.js, `@google/genai`, Google Docs |
| Escala Reels Studio | Estudio programático para renderizar Reels 9:16 a 30 fps y carruseles 4:5 y 1:1 de Escala Tu App con tokens de marca y revisión de calidad automatizada. | Node.js, `@google/genai`, Motion-UI |
| Estudio Motion-UI para restauración | Librería de marca y estudio programático de video 30 fps para cliente del sector gastronómico. | Node.js, `@google/genai`, Motion-UI |
| NetPulse | Utilidad local para macOS con servidor DNS dual (UDP y TCP) sobre DoH, listas de bloqueo, cuarentena por dispositivo y monitor de red Wi-Fi. | Node.js 26, SQLite nativo (sin dependencias externas) |
| Auditorías técnicas web | Informes de diagnóstico sobre disponibilidad, rendimiento, UX y estructura comercial de sitios web. | Análisis HTTP/DOM, capturas de evidencia e informes HTML/PDF |

</details>

<details>
<summary><strong>Sitios estáticos y embudos para GoHighLevel (6 proyectos)</strong></summary>

Páginas estáticas en HTML, CSS y JavaScript puro, preparadas para incrustar en GoHighLevel junto con landings promocionales y formularios.

| Proyecto | Sector y ubicación | Alcance |
| :--- | :--- | :--- |
| Salón de belleza | Santa Ana, CA | Sitio principal y 5 landings promocionales |
| Detailing automotriz móvil | Orange County y Los Ángeles, CA | Sitio principal, cotizador interactivo y landings con documentación A2P 10DLC |
| Contratista general | Santa Ana, CA | Sitio de 5 páginas |
| Restaurante | Los Ángeles, CA | Sitio principal y 3 landings promocionales |
| Agencia de marketing | Orange County, Los Ángeles y Riverside, CA | Sitio bilingüe (ES/EN) con calendario y formularios integrados |
| Techado residencial y comercial | Santa Ana, CA | Sitio principal y compilación de archivo único incrustable |

</details>

## Arquitectura de referencia

```mermaid
flowchart LR
  subgraph Edge["Sitios y tiendas en el edge"]
    A1["Astro 7.5 SSR + React 19"] --> A2["Cloudflare Workers"]
    A2 --> A3["SQLite distribuido / Object Storage / Cache"]
  end

  subgraph Apps["Aplicaciones web y SaaS"]
    B1["Next.js 16 + React 19"] --> B2["PostgreSQL + Drizzle ORM"]
    B2 --> B3["Almacenamiento + APIs y webhooks"]
  end

  subgraph ERP["ERP, POS y conectores"]
    C1["Laravel 13 + Filament 5"] --> C2["Colas, tiempo real y APIs"]
    C2 --> C3["Storefronts, agente fiscal Windows y app Expo"]
  end
```

## Stack técnico

<p>
  <img src="https://img.shields.io/badge/Astro-7.5-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro" />
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
</p>
<p>
  <img src="https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/Filament-5-FDAE4B?style=flat-square" alt="Filament" />
  <img src="https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Expo-React_Native-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron" />
</p>
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Cloudflare_D1_%26_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare D1 y R2" />
  <img src="https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black" alt="Drizzle ORM" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" />
</p>

## Estándares de ingeniería

- **Arquitectura documentada.** Mantenemos especificaciones técnicas propias para despliegues con Astro en Cloudflare Workers y con Next.js, Supabase y Drizzle ORM.
- **Separación por contrato API.** En Vormir, el ERP principal y el storefront multi-tenant operan en repositorios independientes bajo un contrato API v1.1 versionado.
- **Verificación previa al despliegue.** Los proyectos integran validación de tipos, pruebas automatizadas (Vitest o Playwright) y escaneos de seguridad según el stack.

## Contacto

- Sitio web: [escalatuapp.com](https://escalatuapp.com/)
- Producto propio: [vormir.app](https://vormir.app/)
- Correo: [contacto@escalatuapp.com](mailto:contacto@escalatuapp.com)
- GitHub: [@jdpinto93](https://github.com/jdpinto93)
