---
title: "Claude Sheets Is Now Free: Build a Client and Invoice Tracker Today"
title_es: "Claude Sheets ya es gratis: crea hoy tu control de clientes y facturas"
description: "Claude Sheets is now on every plan, including Free. Build a client and invoice tracker by asking in plain words, with copy-paste prompts and honest limits."
categories: [ai-tools]
has_spanish: true
---

You know who owes you money. Mostly. It's in your email, a notebook, a sticky note on the fridge, and a spreadsheet you started in March and stopped updating in April. Every time you need to send a reminder, you go digging.

Most solo owners don't skip the spreadsheet because they don't care. They skip it because building one feels like a project: columns, formulas, colors, drop-down menus. That's the part AI can now take off your plate, for free.

On **December 17, 2026**, Anthropic announced that "Claude Whiteboards and Claude Sheets are now generally available on all plans, including Free." Claude Sheets is a spreadsheet that Claude builds and edits *with* you, right inside the Claude app. Anthropic says Claude "can now generate spreadsheets with tabs, formulas, formatting, and drop-downs," often from a simple request.

As someone with ADHD, I'll be honest: the hardest part of any tracking system for me is the setup, not the use. If something else builds the first version, I actually use it. Here's how to build a client and invoice tracker in about 20 minutes, what to type, and where you still need to check the work.

## Why it matters

A tracker isn't about being organized for its own sake. It answers three money questions in seconds:

- **Who owes me, and how much?**
- **Who is late, and by how many days?**
- **Which clients bring in the most work?**

Until now, getting there meant learning spreadsheet formulas or paying someone to set it up. With Claude Sheets, you describe what you want in plain language, and Claude builds the tabs, the formulas and the drop-down menus. Anthropic says each new edit Claude makes is outlined, "so you can track changes." That matters, because you should always be able to see what the AI changed.

## What it costs

| Tool | Cost | Notes |
|---|---|---|
| Claude Sheets on the Free plan | 🆓 Free with limits | The Free plan has "limited usage" that resets every 5 hours and every week, per Anthropic's pricing page |
| Claude Pro | 💳 Paid: $20/month, or $17/month billed yearly ($200 up front), as listed on claude.com/pricing today | More usage. Not needed for this guide |
| Google Sheets | 🆓 Free with a personal Google account | A free alternative if you prefer to build it yourself |
| Excel | 💳 Paid (Microsoft 365) | Claude Sheets can export to .xlsx if you need Excel later |

Everything in this guide works on the Free plan. If you hit the usage limit, wait for it to reset instead of upgrading on the spot.

## Step 1: Open Claude and start the sheet (2 minutes)

1. **Go to claude.ai** on your computer (it also works in the desktop and mobile apps) and sign in or create a free account.
2. **Start a new chat.** No special menu needed: you ask for a spreadsheet the same way you'd ask a question.
3. **Paste the prompt below.** Change the words in brackets to fit your business.

> Build me a spreadsheet to track my clients and invoices. I'm a [solo bookkeeper / photographer / translator / cleaning business]. Make 3 tabs:
> 1. "Clients": client name, contact person, email, phone, service type, notes.
> 2. "Invoices": invoice number, client (drop-down from the Clients tab), date sent, amount, due date, status (drop-down: Draft, Sent, Paid, Late), date paid, days overdue (formula: only counts if the status is not Paid and the due date has passed).
> 3. "Summary": total unpaid, total paid this month, number of late invoices, and total billed per client.
> Use US dollars. Add 3 fake example rows so I can see how it works, and label them "EXAMPLE" so I remember to delete them.

Why the fake rows? You can see if the formulas work before you put real numbers in.

## Step 2: Check the formulas before you trust them (5 minutes)

AI is fast and confident, and it can still be wrong. Before you add real data, test it like this:

1. **Change one example invoice to "Paid."** The "days overdue" should go to zero and the "total unpaid" should drop by that amount.
2. **Change a due date to last week.** That invoice should show up as late.
3. **Add up the example amounts yourself** (a calculator is fine). Does the Summary tab match?

If something is off, tell Claude exactly what you saw:

> On the Summary tab, "total unpaid" shows $1,200, but the unpaid example invoices add up to $800. Please fix the formula and explain in one sentence what was wrong.

Asking for the one-sentence explanation helps you learn what each formula does, without a lecture.

## Step 3: Make it yours (5 minutes)

Now shape it around how you actually work. A few changes I'd suggest asking for, one at a time:

### Add a payment method column

> Add a "Paid by" column on the Invoices tab with a drop-down: Zelle, Check, Card, Cash, Bank transfer.

### Color the late ones

> Make any row where the status is "Late" show in light red, and "Paid" rows in light green.

### Add a "reminder sent" date

> Add a "Last reminder sent" date column after "Status," so I know when I last followed up.

Small requests work better than one giant request. If Claude changes something you didn't ask for, say so and ask it to undo that change.

## Step 4: Add your real clients (5–10 minutes)

1. **Delete the EXAMPLE rows.** Ask: "Delete all rows labeled EXAMPLE."
2. **Type in your open invoices first.** Don't try to enter the whole year today. Start with what's unpaid right now.
3. **Keep private details private.** You don't need full addresses, tax ID numbers or bank account numbers in this tracker. Name, email and amounts are enough. Less sensitive data in any online tool means less risk.

## Step 5: Use it once a week

The tracker only helps if you open it. Pick one day (Friday afternoon works for many people) and ask Claude:

> Look at my Invoices tab. List every invoice that is late or due in the next 7 days, with client name, amount and days overdue. Then draft a short, friendly payment reminder email for each late one. Don't send anything, just draft.

You read the drafts, fix the tone, and send them from your own email. You stay in control of anything that goes to a client.

## Sharing and exporting

- **Sharing:** Anthropic says "you can share sheets with your team, so you and Claude can work on them together." Only share with people who should see your money numbers.
- **Exporting:** If your accountant uses Excel, Anthropic says you can "export your file to .xlsx or CSV." CSV is a plain file that almost any spreadsheet program can open, including Google Sheets.

A good habit: export a copy once a month and save it in your own files. Don't keep your only copy of your business records inside any single app.

## The honest truth

- **It's simple on purpose, for now.** Anthropic says: "For now, sheets have simple spreadsheet functionality, but we are working on adding more." This is great for trackers and budgets. It's not a replacement for accounting software.
- **It doesn't connect to your bank.** You still enter or paste payments yourself. It won't know a client paid unless you tell it.
- **Free means limited.** On the Free plan, a big build session can hit the usage limit. Building in small steps helps.
- **Check every formula** before you make a money decision from it, especially totals you'll send to your accountant or use for taxes.
- **It's not tax or legal advice.** Use the tracker to stay organized, and ask your accountant what records you need to keep.

If you'd rather not use Claude, you can ask any free AI chat to write the formulas for you and paste them into a free Google Sheet. It's a few more steps, but it works.

I answer questions like this every day in my free community, [Plugin & Progress](https://community.mainentry.net). Bring your tracker there if you get stuck on a formula.

## Your one action for today

Open Claude, paste the Step 1 prompt, and build the tracker with fake rows. Don't add real clients yet. Just test whether the "Paid" and "Late" changes work. That's it for today.

<hr>
<h2 id="espanol">🇪🇸 Español</h2>

Sabes quién te debe dinero. Más o menos. Está en tu correo, en una libreta, en una nota pegada al refrigerador y en una hoja de cálculo que empezaste en marzo y dejaste de actualizar en abril. Cada vez que necesitas mandar un recordatorio de pago, te toca buscar por todos lados.

La mayoría de las personas que trabajan solas no evitan la hoja de cálculo porque no les importe. La evitan porque armarla parece un proyecto: columnas, fórmulas, colores, menús desplegables. Esa es justo la parte que ahora la IA puede hacer por ti, gratis.

El **17 de diciembre de 2026**, Anthropic anunció que Claude Whiteboards y Claude Sheets ya están disponibles para todos los planes, incluido el gratuito. Claude Sheets es una hoja de cálculo que Claude construye y edita *contigo*, dentro de la misma app de Claude. Según Anthropic, Claude ahora puede crear hojas de cálculo con pestañas, fórmulas, formato y menús desplegables, muchas veces a partir de una petición sencilla.

Como persona con TDAH, te lo digo con honestidad: lo más difícil de cualquier sistema de control, para mí, es armarlo, no usarlo. Si otra cosa me hace la primera versión, sí la uso. Aquí te explico cómo crear un control de clientes y facturas en unos 20 minutos, qué escribir y dónde todavía tienes que revisar el trabajo.

## Por qué importa

Un control de facturas no es para ser ordenada por gusto. Responde tres preguntas de dinero en segundos:

- **¿Quién me debe y cuánto?**
- **¿Quién está atrasado y por cuántos días?**
- **¿Qué clientes me traen más trabajo?**

Hasta ahora, llegar ahí significaba aprender fórmulas o pagarle a alguien para que lo armara. Con Claude Sheets, describes lo que quieres con palabras normales y Claude crea las pestañas, las fórmulas y los menús desplegables. Anthropic dice que cada cambio nuevo que hace Claude queda marcado para que puedas seguir los cambios. Eso es importante, porque siempre debes poder ver qué cambió la IA.

## Cuánto cuesta

| Herramienta | Costo | Notas |
|---|---|---|
| Claude Sheets en el plan gratuito | 🆓 Gratis con límites | El plan gratuito tiene "uso limitado" que se renueva cada 5 horas y cada semana, según la página de precios de Anthropic |
| Claude Pro | 💳 De pago: US$20 al mes, o US$17 al mes con pago anual (US$200 por adelantado), según claude.com/pricing hoy | Más uso. No lo necesitas para esta guía |
| Google Sheets | 🆓 Gratis con una cuenta personal de Google | Alternativa gratuita si prefieres armarlo tú |
| Excel | 💳 De pago (Microsoft 365) | Claude Sheets puede exportar a .xlsx si luego necesitas Excel |

Todo lo de esta guía funciona en el plan gratuito. Si llegas al límite de uso, espera a que se renueve en vez de pagar en ese momento.

## Paso 1: Abre Claude y empieza la hoja (2 minutos)

1. **Entra a claude.ai** en tu computadora (también funciona en la app de escritorio y en el celular) e inicia sesión o crea una cuenta gratis.
2. **Empieza un chat nuevo.** No necesitas un menú especial: pides la hoja de cálculo como si hicieras una pregunta.
3. **Pega este mensaje.** Cambia lo que está entre corchetes según tu negocio.

> Crea una hoja de cálculo para llevar el control de mis clientes y facturas. Soy [contadora independiente / fotógrafo / traductora / negocio de limpieza]. Haz 3 pestañas:
> 1. "Clientes": nombre del cliente, persona de contacto, correo, teléfono, tipo de servicio, notas.
> 2. "Facturas": número de factura, cliente (menú desplegable de la pestaña Clientes), fecha de envío, monto, fecha de vencimiento, estado (menú desplegable: Borrador, Enviada, Pagada, Atrasada), fecha de pago, días de atraso (fórmula: solo cuenta si el estado no es Pagada y ya pasó la fecha de vencimiento).
> 3. "Resumen": total pendiente de cobro, total cobrado este mes, número de facturas atrasadas y total facturado por cliente.
> Usa dólares estadounidenses. Agrega 3 filas de ejemplo inventadas para ver cómo funciona y márcalas como "EJEMPLO" para acordarme de borrarlas.

¿Por qué filas inventadas? Así ves si las fórmulas funcionan antes de poner tus números reales.

## Paso 2: Revisa las fórmulas antes de confiar en ellas (5 minutos)

La IA es rápida y segura de sí misma, y aun así puede equivocarse. Antes de poner datos reales, haz esta prueba:

1. **Cambia una factura de ejemplo a "Pagada".** Los "días de atraso" deben quedar en cero y el "total pendiente" debe bajar en ese monto.
2. **Cambia una fecha de vencimiento a la semana pasada.** Esa factura debe aparecer como atrasada.
3. **Suma tú los montos de ejemplo** (con una calculadora está bien). ¿Coincide con la pestaña Resumen?

Si algo no cuadra, dile a Claude exactamente lo que viste:

> En la pestaña Resumen, el "total pendiente" dice $1,200, pero las facturas de ejemplo sin pagar suman $800. Corrige la fórmula y explícame en una sola oración qué estaba mal.

## Paso 3: Hazla tuya (5 minutos)

Ahora ajústala a cómo trabajas de verdad. Algunos cambios que te sugiero pedir, uno por uno:

### Agrega una columna de forma de pago

> Agrega una columna "Pagado con" en la pestaña Facturas con un menú desplegable: Zelle, Cheque, Tarjeta, Efectivo, Transferencia.

### Pinta las atrasadas

> Haz que las filas con estado "Atrasada" se vean en rojo claro y las "Pagada" en verde claro.

### Agrega la fecha del último recordatorio

> Agrega una columna "Último recordatorio enviado" después de "Estado", para saber cuándo hice seguimiento por última vez.

Pide cosas pequeñas, no todo de una vez. Si Claude cambia algo que no pediste, díselo y pídele que deshaga ese cambio.

## Paso 4: Agrega tus clientes reales (5 a 10 minutos)

1. **Borra las filas de EJEMPLO.** Pide: "Borra todas las filas marcadas como EJEMPLO."
2. **Escribe primero tus facturas pendientes.** No intentes meter todo el año hoy. Empieza con lo que no te han pagado.
3. **Guarda los datos privados en privado.** No necesitas direcciones completas, números de identificación fiscal ni números de cuenta bancaria en este control. Nombre, correo y montos son suficientes. Menos datos sensibles en cualquier herramienta en línea significa menos riesgo.

## Paso 5: Úsala una vez por semana

El control solo te ayuda si lo abres. Elige un día (el viernes por la tarde le funciona a mucha gente) y pídele a Claude:

> Revisa mi pestaña Facturas. Haz una lista de cada factura atrasada o que vence en los próximos 7 días, con el nombre del cliente, el monto y los días de atraso. Luego escribe un borrador de correo corto y amable para recordar el pago de cada factura atrasada. No envíes nada, solo haz los borradores.

Tú lees los borradores, ajustas el tono y los envías desde tu propio correo. Así tú controlas todo lo que le llega a un cliente.

## Compartir y exportar

- **Compartir:** Anthropic dice que puedes compartir las hojas con tu equipo para que tú y Claude trabajen en ellas juntos. Compártela solo con personas que deban ver tus números de dinero.
- **Exportar:** Si tu contador usa Excel, Anthropic dice que puedes exportar tu archivo a .xlsx o CSV. CSV es un archivo sencillo que casi cualquier programa de hojas de cálculo puede abrir, incluido Google Sheets.

Un buen hábito: exporta una copia una vez al mes y guárdala en tus propios archivos. No tengas la única copia de los registros de tu negocio dentro de una sola app.

## La verdad honesta

- **Por ahora es sencilla a propósito.** Anthropic dice que, por ahora, las hojas tienen funciones básicas y que están trabajando para agregar más. Es excelente para controles y presupuestos. No reemplaza un programa de contabilidad.
- **No se conecta a tu banco.** Tú sigues anotando o pegando los pagos. No sabrá que un cliente pagó si no se lo dices.
- **Gratis significa con límites.** En el plan gratuito, una sesión larga de armado puede llegar al límite de uso. Construir en pasos pequeños ayuda.
- **Revisa cada fórmula** antes de tomar una decisión de dinero con ella, sobre todo los totales que le vas a mandar a tu contador o que vas a usar para impuestos.
- **No es asesoría fiscal ni legal.** Usa el control para mantenerte organizada y pregúntale a tu contador qué registros debes guardar.

Si prefieres no usar Claude, pídele a cualquier chat de IA gratuito las fórmulas y pégalas en una hoja gratis de Google Sheets.

Respondo preguntas como esta todos los días en mi comunidad gratuita, [Plugin & Progress](https://community.mainentry.net). Lleva tu hoja ahí si te trabas con una fórmula.

## Tu única acción para hoy

Abre Claude, pega el mensaje del Paso 1 y crea el control con filas de ejemplo. Todavía no pongas clientes reales. Solo prueba si funcionan los cambios a "Pagada" y "Atrasada". Eso es todo por hoy.
