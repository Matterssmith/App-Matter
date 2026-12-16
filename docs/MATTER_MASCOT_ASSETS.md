## 2026-12-15 — Catálogo visual compacto v1

32 JPEG individuales de 48 × 32, derivados por recorte de la lámina del propietario; 2 personajes, 2 avatares, 16 expresiones y 12 mascotas. Manifiesto versionado en `assets/characters/v1/manifest.json` con hashes Git comprobados contra los archivos locales. Se conservan los banner/avatar anteriores. La expresión sleep del personaje Global se archiva como referencia ambigua; utilizar su zorro dormido en runtime. Son miniaturas con fondo, no originales de alta resolución ni ilustraciones nuevas. Sin cambios de producción; render real pendiente. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-15 — Matterbot Global: miniatura compacta

Se incorpora `assets/matterbot/preview.jpg` (96 × 48, JPEG, 1178 bytes), recorte directo de la referencia del propietario, con identidad masculina Global y sin botones. Recurso estático, no fotografía adjunta ni prueba de render. Pendientes: ilustraciones independientes de los dos personajes y mascotas, expresiones, banners por estado y validación WhatsApp. Sólo alpha. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

# Matter mascot assets

The full sprite atlas is `assets/pets/matter/Matter-spritesheet.png`. It uses the Work v2 layout, 1536 × 2288 pixels, with 192 × 208 pixel cells, eight columns, eleven rows, and transparent unused cells.

Individual animation rows are in the same directory. `Matter-manifest.json` records each state, frame count, and look direction order. `README-Matter.txt` summarizes the package.

| Row | File | Frames | State |
|---:|---|---:|---|
| 0 | `Matter-idle.png` | 6 | Idle |
| 1 | `Matter-running-right.png` | 8 | Right movement |
| 2 | `Matter-running-left.png` | 8 | Left movement |
| 3 | `Matter-waving.png` | 4 | Greeting |
| 4 | `Matter-jumping.png` | 5 | Jump |
| 5 | `Matter-failed.png` | 8 | Failed or blocked |
| 6 | `Matter-waiting.png` | 6 | Waiting for input |
| 7 | `Matter-running.png` | 6 | Active work |
| 8 | `Matter-review.png` | 6 | Review |
| 9 | `Matter-look-directions-000-157.png` | 8 | 000° to 157.5° |
| 10 | `Matter-look-directions-180-337.png` | 8 | 180° to 337.5° |

The atlas passed the ChatGPT Work structural sprite-sheet validator. Direction poses are subtle and may need a later art pass.

Créditos:
Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-14 — Social Mati: recursos públicos de presentación

Por solicitud del propietario se incorporan dos recortes de su referencia visual, sin interfaz del teléfono ni datos de conversación: `assets/social-mati/banner.jpg` (320×120) y `assets/social-mati/avatar.jpg` (72×68). Son recursos estáticos JPEG para probar dos tarjetas AI Rich desde Aura Reed; no son un servicio social activo. La publicación se limita a alpha del repositorio público App-Matter, sin cambios de runtime, cifrado ni promoción a stable. Los clientes pueden bloquear imágenes remotas; comprobar render real. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].

## 2026-12-14 — Social Mati: código final elegido por el propietario

Se conserva íntegro el Eval JS suministrado por el propietario en [`examples/social-mati/aura-reed.eval.txt`](https://github.com/Matterssmith/App-Matter/blob/alpha/examples/social-mati/aura-reed.eval.txt). Es la referencia final de diseño y prueba: bienvenida de WhatsApp con negritas, tarjeta de accesibilidad y tarjeta de acciones, tres envíos explícitos en ese orden. JPEG públicos fijados a b1012915787026feff61956b8f3d3e7e78a6e7c5, descargados e incorporados como data URI Base64; CSS claro, tablas 2×2 y 1×3, foco visible y movimiento reducido. Mantener código, estilos y transporte sin optimizaciones no solicitadas. Los botones contienen acciones locales de demostración, no servicios reales. El texto de retorno del Eval se conserva y el host podría mostrarlo adicionalmente. El propietario observó duplicación y desaparición posterior de Rich; la elección de esta referencia no confirma estabilidad de render ni compatibilidad Rust. Archivo de ejemplo manual, no ejecutable de producción ni dependencia de Base-Matter; no desplegar. Créditos: Hecho por Lournyx Matterssmith [Lou-Nyx].
