# Proyecto Clínica · Sistema Jesús

**Planillas médicas que se llenan dictando.** El profesional habla al celular, el sistema transcribe lo que dijo, completa la planilla solo y la deja lista en la compu de la oficina para revisar e imprimir.

Es una **PWA**: funciona en el navegador del celular y de la computadora, y se puede instalar como app.

> **Estado:** demo funcional. Se armó para mostrarle a una clínica de Río Tercero (Córdoba, Argentina) cómo pasar de la planilla en papel a la planilla dictada.

---

## El problema

En una clínica, médicos y enfermeros van de habitación en habitación, de paciente en paciente, turno tras turno. En cada habitación hay una hoja que llenar a mano, una por paciente, todos los días.

Esas hojas llegan a la oficina incompletas, con datos que faltan o que no se entienden. Y lo que no queda anotado, no se factura.

## La solución

1. **Dictar:** desde el celular, el profesional graba lo que hizo, como si mandara un audio de WhatsApp.
2. **Transcribir y ordenar:** el audio se pasa a texto y una IA ubica cada dato en su casillero de la planilla. **Nunca inventa datos**: lo que no entiende con seguridad lo deja vacío y avisa.
3. **Revisar:** el profesional ve la planilla completa, corrige a mano lo que haga falta y confirma.
4. **Llega a la oficina:** la hoja aparece sola, en tiempo real, en el panel de la computadora.
5. **Imprimir:** se genera un PDF igual a la planilla en papel.

## Qué hace

- **Carga por voz y a mano**, con varias grabaciones sobre la misma hoja sin pisar lo ya cargado.
- **Fotos**: se pueden sumar fotos (por ejemplo de un electrocardiograma) desde la cámara o la galería.
- **Panel en la compu** con lista, búsqueda y ficha completa de cada hoja.
- **Tiempo real**: lo que se confirma en el celular aparece solo en el panel.
- **Edición con historial** de quién cambió qué y cuándo.
- **Papelera** para recuperar lo borrado.
- **PDF para imprimir**, fiel a la planilla original, con hojas extra para las fotos.
- **Modo claro y oscuro.**
- **Instalable** en el celular (PWA).

## Planillas

| Planilla | Estado |
|---|---|
| **Formulario N° 5**: hoja de indicaciones médicas y controles de enfermería de internación (grilla de horarios, medicación, controles por turno, diuresis, drenajes, etc.) | Activa |
| **Estudio Ergométrico** del servicio de Cardiología | Terminada, oculta detrás de un interruptor de configuración |

La app está armada para que **sumar una planilla nueva** sea agregar su configuración (campos, instrucciones para la IA y diseño del PDF), reusando todo lo demás.

Las cruces de la grilla de horarios **las calcula código fijo, no la IA**, para que no haya errores en los horarios de medicación.

## Con qué está hecho

| Parte | Tecnología |
|---|---|
| Pantallas | HTML, CSS y JavaScript, sin frameworks |
| App instalable | PWA (`manifest.webmanifest` y `sw.js`) |
| Base de datos, login y archivos | [Supabase](https://supabase.com) (Postgres, Auth, Storage y Realtime) |
| Transcripción y armado de la planilla | Supabase Edge Functions + API de OpenAI |
| Publicación | [Vercel](https://vercel.com) |
| Método de trabajo | [Spec Kit](https://github.com/github/spec-kit): especificación, plan y tareas antes del código |

## Seguridad y privacidad

- **Login** con usuario y contraseña. No hay registro abierto: los usuarios los da de alta el administrador.
- **Cada usuario ve solo lo que cargó** (Row Level Security en la base).
- **Las fotos van a un depósito privado.**
- **La clave de la IA nunca está en el navegador**: vive solo en los secretos de las Edge Functions.
- **La transcripción cruda no se guarda**: solo queda la planilla confirmada.
- Los datos de este repositorio y de la demo son **de prueba**, no de pacientes reales.

## Estructura

```
├── index.html            # La app
├── css/                  # Estilos
├── js/                   # Pantallas, dictado, panel, PDF y cálculo de la grilla
├── assets/               # Logos e íconos
├── supabase/             # Esquema de la base, seguridad y Edge Functions
├── specs/                # Especificación, plan y tareas de cada planilla (Spec Kit)
├── .specify/             # Constitución del proyecto (Spec Kit)
├── manifest.webmanifest  # Datos de la app instalable
└── sw.js                 # Service worker de la PWA
```

## Cómo ponerlo en marcha

1. Crear un proyecto en Supabase y correr los archivos SQL de `supabase/` (esquema y seguridad).
2. Crear el depósito privado para las fotos.
3. Publicar las Edge Functions y cargar la clave de OpenAI como secreto de Supabase.
4. Poner la dirección y la clave pública de Supabase en la configuración de la app.
5. Publicar la carpeta en Vercel (o en cualquier hosting de archivos estáticos).
6. Dar de alta los usuarios desde Supabase.

## Autor

Hecho por **Mauro Gallardo** · [Mauro Ads](https://mauroads.com), agencia de IA.

¿Querés algo así para las planillas de tu clínica? Escribime a **info@mauroads.com**.
