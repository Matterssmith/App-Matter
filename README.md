## 2026-12-15 — Catálogo visual compacto v1

32 JPEG individuales de 48 × 32, derivados por recorte de la lámina del propietario; 2 personajes, 2 avatares, 16 expresiones y 12 mascotas. Manifiesto versionado en `assets/characters/v1/manifest.json` con hashes Git comprobados contra los archivos locales. Se conservan los banner/avatar anteriores. La expresión sleep del personaje Global se archiva como referencia ambigua; utilizar su zorro dormido en runtime. Son miniaturas con fondo, no originales de alta resolución ni ilustraciones nuevas. Sin cambios de producción; render real pendiente. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-15 — Integridad de miniatura Matterbot

JPEG corregido y cotejado contra el hash Git del archivo local (67d39069f2987e156abd7ea89abd62a3a520ae92). Sin cambios de runtime. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-15 — Matterbot Global: miniatura compacta

Se incorpora `assets/matterbot/preview.jpg` (96 × 48, JPEG, 1178 bytes), recorte directo de la referencia del propietario, con identidad masculina Global y sin botones. Recurso estático, no fotografía adjunta ni prueba de render. Pendientes: ilustraciones independientes de los dos personajes y mascotas, expresiones, banners por estado y validación WhatsApp. Sólo alpha. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-14 — Identidad Matter

Ejemplo Rich renombrado sin alterar sus bytes ni recursos. Nomenclatura externa retirada de la documentación. README revisado. Sin despliegue.

# ꧁✪⃢.✪ 𝐌𝖆𝖙𝖙𝖊𝖗𝖘𝖘𝖒𝖎𝖙𝖍۞₪»̶ ༄☾︎𝐌𝐒☽︎༄
#Matterssmith

## Programa Matterssmith Commerce — requisitos futuros

Aplicación nativa, productos y posventa. Requisitos MAT-COM-003,007,008,010,013,018. [Instrucciones y criterios](docs/COMMERCE_REQUIREMENTS.md) · [Matriz transversal](https://github.com/Matterssmith/Marketplace-Matter/blob/matter/docs/REQUISITOS_ECOSISTEMA_COMERCIO.md).

**Estado: diseño pendiente; sin implementación comercial.**

Créditos:
Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-14 — Social Mati: recursos públicos de presentación

Por solicitud del propietario se incorporan dos recortes de su referencia visual, sin interfaz del teléfono ni datos de conversación: `assets/social-mati/banner.jpg` (320×120) y `assets/social-mati/avatar.jpg` (72×68). Son recursos estáticos JPEG para probar dos tarjetas AI Rich desde un entorno de pruebas externo; no son un servicio social activo. La publicación se limita a alpha del repositorio público App-Matter, sin cambios de runtime, cifrado ni promoción a stable. Los clientes pueden bloquear imágenes remotas; comprobar render real. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-14 — Social Mati: código final elegido por el propietario

Se conserva íntegro el Eval JS suministrado por el propietario en [`examples/social-mati/rich-html.eval.txt`](https://github.com/Matterssmith/App-Matter/blob/alpha/examples/social-mati/rich-html.eval.txt). Es la referencia final de diseño y prueba: bienvenida de WhatsApp con negritas, tarjeta de accesibilidad y tarjeta de acciones, tres envíos explícitos en ese orden. JPEG públicos fijados a b1012915787026feff61956b8f3d3e7e78a6e7c5, descargados e incorporados como data URI Base64; CSS claro, tablas 2×2 y 1×3, foco visible y movimiento reducido. Mantener código, estilos y transporte sin optimizaciones no solicitadas. Los botones contienen acciones locales de demostración, no servicios reales. El texto de retorno del Eval se conserva y el host podría mostrarlo adicionalmente. El propietario observó duplicación y desaparición posterior de Rich; la elección de esta referencia no confirma estabilidad de render ni compatibilidad Rust. Archivo de ejemplo manual, no ejecutable de producción ni dependencia de Base-Matter; no desplegar. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-17 — Banners de LinkPreview Matterbot

Se añaden cinco recursos JPEG panorámicos de 144 × 32 (Update, Restart, Changelog, Status y Vault) bajo `assets/matterbot/linkpreview/`. El manifiesto de `assets/characters/v1/manifest.json` registra rutas y hashes. Son recursos de catálogo; la integración en el generador nativo de LinkPreview de Base-Matter y la validación visual en WhatsApp siguen pendientes. No ejecutar `=/>update` por este commit aislado.
