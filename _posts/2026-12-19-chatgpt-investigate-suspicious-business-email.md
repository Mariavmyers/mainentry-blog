---
title: "Before You Reply: How I Used ChatGPT to Investigate a Suspicious Business Email"
title_es: "Antes de responder: cómo usé ChatGPT para investigar un correo comercial sospechoso"
description: "A real, anonymized MainEntry case: learn to check domain registration dates, email authentication, business records and warning signs with AI before trusting a new business lead."
categories: [online-safety]
has_spanish: true
---

Yesterday, December 18, I received an email that looked like the kind of opportunity every small business owner wants: someone had found QueryTrends.ai and wanted to discuss potential work in the Kansas City area.

I was excited. As an entrepreneur working to grow [MainEntry](https://mainentry.net) and [QueryTrends.ai](https://querytrends.ai), an unexpected inquiry gets my attention. But instead of replying immediately, I asked ChatGPT to investigate.

What it discovered made me change my decision.

I'm sharing this real experience with our Plugin & Progress and eStage community because AI is not just a tool for writing posts or finding customers. Used carefully, it can also help you make better decisions about whom to trust.

I've withheld the sender's name, company name, email address and identifying screenshots. The investigation identified risk indicators, not proof that anyone committed fraud.

## Step 1: Look beyond the sender's display name

The message appeared professional. Its sender claimed to administer contracts involving several properties. But it did not identify the specific project, the properties, a business telephone number or the services they wanted from us.

I showed ChatGPT a screenshot and then opened the sender details in Gmail. That revealed the actual email domain: the part after the @ symbol.

A display name can be misleading. Always look at the complete address before trusting a message. A padlock or encrypted connection isn't a guarantee that the sender is honest.

## Step 2: Ask AI to check when the domain was registered

ChatGPT initially found the domain in a third-party list of newly registered websites. Instead of treating that list as conclusive, I asked it to verify the registration with an authoritative source.

It identified the registry through [IANA's official root zone database](https://www.iana.org/domains/root/db/.online.html) and retrieved the registration record using RDAP (Registration Data Access Protocol).

Here is what it verified:

- Domain registered: December 14, 2026.
- Email received: December 18, 2026.
- Domain age when the message arrived: approximately four days.
- The registrant's identifying information was not publicly displayed.

The official record actually corrected the date shown in the preliminary third-party listing. **This is why you ask AI for primary sources, not merely search results.**

A new domain is not proof of a scam. Legitimate businesses launch new domains every day. But an extremely recent registration combined with a vague commercial solicitation deserves closer scrutiny.

### Try this yourself

Visit [ICANN Lookup](https://lookup.icann.org/en), a public domain registration lookup service. Enter the domain only, not your full email address or any password. Look for the registration date, registrar and current domain status. Registration data may be redacted; that is common and is not evidence of wrongdoing.

## Step 3: Examine the original email authentication

With my authorization and connected Gmail access, ChatGPT retrieved the original message's technical headers in read-only mode. It did not send a reply or download attachments.

| Check | What it means | Result in my case |
|---|---|---|
| SPF | The sending server is authorized for the envelope-sender domain | Passed |
| DKIM | A domain's digital signature on the message validates | Passed |
| DMARC | SPF or DKIM authentication aligns with the visible sender domain | Passed |
| Reply-To | The address where a normal reply would go | Matched the sender |
| Delivery provider | The service used to deliver the message | Amazon SES |

The message contained no links or attachments. All three authentication checks passed. Nevertheless, my confidence in the business opportunity remained low.

**Authentication verifies aspects of email delivery and domain authorization. It does not verify that a person is who they claim to be or that their proposal is legitimate.** Even fraudulent senders can use properly authenticated email.

You can check without connecting your inbox. On a computer, open Gmail, find the message, choose the three-dot menu next to Reply and select Show original. Review the authentication results. [Google explains how to view full headers here](https://support.google.com/mail/answer/29436) and [how to check authentication here](https://support.google.com/mail/answer/180707?hl=en).

If you share evidence with an AI tool, provide only the minimum necessary. Remove your own address, private message identifiers, account details and unrelated correspondence. Never provide passwords or verification codes.

## Step 4: Independently verify the business

ChatGPT searched for the company, the claimed representative, public reputation, complaints and a connection to the stated business activity. It could not corroborate the claimed identity or find specific public scam reports.

It also attempted searches through the official [Missouri business registration portal](https://bsd.sos.mo.gov/BusinessEntity/BESearch.aspx) and [Kansas business registration portal](https://www.sos.ks.gov/eforms/BusinessEntity/Search), but security verification screens prevented completion. That means the official state registration check remained inconclusive, not that the company was proven unregistered.

If you're evaluating a potential client, look for a matching legal business name, registration in the appropriate jurisdiction, independently sourced phone number, business address and a credible connection between the representative and company. A registered company can still be impersonated, so verify contact information independently rather than relying on the incoming email.

## Step 5: Make a decision based on the whole picture

Our assessment was an unverified, high-risk prospect. There was insufficient evidence to conclude that the sender was fraudulent. I chose not to reply for now.

The lesson is not to reject every unfamiliar business inquiry. It is to distinguish a promising lead from a qualified, verified opportunity.

Never pay an unexpected vendor enrollment fee, accept a request to return part of an overpayment, share sensitive tax or banking records, or open unexpected files before independently verifying the relationship. The [FTC's small-business warning about fake bills and phishing](https://consumer.ftc.gov/consumer-alerts/2026/05/run-small-business-pay-your-bills-not-scammers) is also worth reading.

## Copy and paste this prompt into ChatGPT

```
Help me evaluate an unexpected business email before I respond.

Sender's public email domain: [domain]
Claimed company and role: [details]
Redacted email text: [paste only the relevant content]

Perform a read-only investigation:
1. Check the domain's registration date using official RDAP or ICANN records.
2. Search for the business, representative, public reputation and scam reports.
3. Check official business registries where applicable.
4. If I provide redacted authentication results, explain SPF, DKIM and DMARC.
5. Separate verified facts, warning signs, hypotheses and unavailable evidence.
6. Cite sources and recommend safe next steps.

Do not contact anyone, follow suspicious links, open attachments,
disclose my data or conclude fraud without evidence.
Tell me what you cannot verify.
```

You need not purchase a subscription to start: public registration records and Gmail's header viewer are accessible directly. An AI assistant with web research capability can help interpret the results. Direct inbox access depends on your account, permissions and available tools; don't grant more access than you need.

## Join the conversation

If you are building a business, using AI to find opportunities or simply learning to protect yourself online, come learn with us in [Plugin & Progress, our free MainEntry community](https://community.mainentry.net). I also invite our eStage community members to practice this workflow and discuss the lessons with us.

My goal isn't to teach you to fear the internet. It's to teach you to use AI intelligently, verify its findings and protect the business you are working so hard to build.

**Your action today:** Check one unexpected email using this workflow before you respond. When sharing your experience with the community, remove sensitive information and avoid publicly accusing anyone without evidence.

<hr>
<h2 id="espanol">🇪🇸 Español</h2>

Ayer, 18 de diciembre, recibí un correo que parecía ser la oportunidad que cualquier dueña de un pequeño negocio desea: alguien había encontrado QueryTrends.ai y quería hablar sobre un posible trabajo en la zona de Kansas City.

Me entusiasmé. Como emprendedora que está haciendo crecer [MainEntry](https://mainentry.net) y [QueryTrends.ai](https://querytrends.ai), una consulta inesperada llama mi atención. Pero en lugar de responder de inmediato, le pedí a ChatGPT que investigara.

Lo que descubrió me hizo cambiar de decisión.

Comparto esta experiencia real con nuestra comunidad Plugin & Progress y con la comunidad de eStage porque la inteligencia artificial no sirve solamente para redactar publicaciones o encontrar clientes. Si la utilizamos con cuidado, también nos ayuda a tomar mejores decisiones sobre en quién confiar.

He omitido el nombre del remitente, el de la empresa, la dirección de correo y las capturas que podrían identificarlo. La investigación detectó señales de riesgo, no pruebas de que alguien cometiera un fraude.

## Paso 1: Mira más allá del nombre del remitente

El mensaje parecía profesional. El remitente decía administrar contratos relacionados con varias propiedades, pero no identificaba el proyecto, las propiedades, un teléfono comercial ni los servicios que necesitaba de nosotros.

Mostré una captura a ChatGPT y después abrí los detalles del remitente en Gmail. Así pude ver el dominio real del correo: la parte después de la arroba.

El nombre que aparece en pantalla puede engañar. Revisa siempre la dirección completa antes de confiar en un mensaje. Un candado o una conexión cifrada no garantizan la honestidad del remitente.

## Paso 2: Pide a la IA que verifique cuándo se registró el dominio

ChatGPT encontró inicialmente el dominio en una lista de terceros de sitios recién registrados. En lugar de dar por cierta esa información, le pedí que verificara el registro en una fuente oficial.

Identificó el registro responsable mediante la [base de datos oficial de IANA](https://www.iana.org/domains/root/db/.online.html) y consultó los datos mediante RDAP (protocolo de acceso a datos de registro).

Esto fue lo que verificó:

- Fecha de registro del dominio: 14 de diciembre de 2026.
- Fecha de recepción del correo: 18 de diciembre de 2026.
- Antigüedad del dominio al recibir el mensaje: aproximadamente cuatro días.
- Los datos identificativos del titular no eran públicos.

El registro oficial corrigió la fecha de la lista preliminar. **Por eso debemos pedir fuentes primarias a la IA, no solamente resultados de búsqueda.**

Un dominio nuevo no demuestra una estafa. Las empresas legítimas crean dominios todos los días. Sin embargo, un registro muy reciente combinado con una propuesta comercial imprecisa merece una revisión más cuidadosa.

### Inténtalo tú

Visita [ICANN Lookup](https://lookup.icann.org/en), una herramienta pública de consulta de registros de dominios. Introduce únicamente el dominio, no tu dirección completa de correo ni ninguna contraseña. Busca la fecha de registro, el registrador y el estado actual del dominio. Algunos datos pueden estar ocultos por motivos de privacidad; eso es habitual y no prueba una conducta indebida.

## Paso 3: Examina la autenticación del correo original

Con mi autorización y acceso conectado a Gmail, ChatGPT recuperó las cabeceras técnicas del mensaje original en modo de solo lectura. No respondió ni descargó archivos adjuntos.

| Comprobación | Qué significa | Resultado en mi caso |
|---|---|---|
| SPF | El servidor está autorizado para el dominio del remitente técnico | Correcto |
| DKIM | La firma digital de un dominio en el mensaje es válida | Correcto |
| DMARC | SPF o DKIM se alinea con el dominio visible del remitente | Correcto |
| Reply-To | Dirección que recibiría una respuesta normal | Coincidía con el remitente |
| Proveedor de envío | Servicio utilizado para entregar el correo | Amazon SES |

El mensaje no contenía enlaces ni archivos adjuntos. Las tres comprobaciones de autenticación fueron correctas. Aun así, mi confianza en la oportunidad comercial seguía siendo baja.

**La autenticación verifica aspectos de la entrega y la autorización del dominio. No demuestra que una persona sea quien afirma ser ni que su propuesta sea legítima.** Los remitentes fraudulentos también pueden enviar correos correctamente autenticados.

Puedes comprobarlo sin conectar tu bandeja de entrada. Desde una computadora, abre Gmail, busca el mensaje, selecciona los tres puntos junto a Responder y elige Mostrar original. Revisa los resultados de autenticación. Consulta las guías de Google para [ver las cabeceras completas](https://support.google.com/mail/answer/29436) y [comprobar la autenticación](https://support.google.com/mail/answer/180707?hl=es).

Si compartes información con una herramienta de IA, utiliza solo lo indispensable. Elimina tu propia dirección, identificadores privados del mensaje, datos de cuenta y correspondencia no relacionada. Nunca compartas contraseñas ni códigos de verificación.

## Paso 4: Verifica la empresa de manera independiente

ChatGPT buscó la empresa, su supuesto representante, su reputación pública, posibles denuncias y una conexión con la actividad comercial descrita. No pudo corroborar la identidad ni encontró denuncias públicas específicas de estafa.

También intentó consultar los registros empresariales oficiales de [Misuri](https://bsd.sos.mo.gov/BusinessEntity/BESearch.aspx) y [Kansas](https://www.sos.ks.gov/eforms/BusinessEntity/Search), pero las pantallas de verificación de seguridad impidieron completar las búsquedas. Por lo tanto, la verificación del registro estatal quedó inconclusa; no se demostró que la empresa estuviera sin registrar.

Si evalúas a un posible cliente, busca el nombre legal de la empresa, su registro en la jurisdicción correspondiente, un teléfono y una dirección obtenidos de fuentes independientes, y una relación verificable entre el representante y la empresa. Incluso una empresa registrada puede ser suplantada: no dependas únicamente de los datos incluidos en el correo entrante.

## Paso 5: Decide teniendo en cuenta toda la evidencia

Nuestra evaluación fue que se trataba de un posible cliente no verificado y de alto riesgo. No había evidencia suficiente para afirmar que el remitente fuera fraudulento. Decidí no responder por el momento.

La lección no es rechazar todas las consultas comerciales desconocidas. Es distinguir entre una oportunidad prometedora y un cliente potencial debidamente identificado y verificado.

Nunca pagues una cuota inesperada de registro como proveedor, aceptes devolver parte de un pago excesivo, compartas información fiscal o bancaria delicada ni abras archivos inesperados antes de verificar la relación de forma independiente. También vale la pena leer la [advertencia de la FTC para pequeños negocios sobre facturas falsas y phishing](https://consumer.ftc.gov/consumer-alerts/2026/05/run-small-business-pay-your-bills-not-scammers).

## Copia y pega este comando en ChatGPT

```
Ayúdame a evaluar un correo comercial inesperado antes de responder.

Dominio público del remitente: [dominio]
Empresa y cargo que afirma representar: [datos]
Texto del correo sin datos privados: [pega solo lo relevante]

Realiza una investigación de solo lectura:
1. Verifica la fecha de registro en fuentes oficiales RDAP o ICANN.
2. Busca la empresa, el representante, su reputación y posibles estafas.
3. Consulta registros empresariales oficiales cuando corresponda.
4. Si te doy resultados de autenticación sin datos privados, explica SPF, DKIM y DMARC.
5. Separa hechos verificados, señales de riesgo, hipótesis y datos no disponibles.
6. Cita tus fuentes y recomienda los siguientes pasos seguros.

No contactes a nadie, no sigas enlaces sospechosos, no abras archivos,
no divulgues mis datos ni afirmes que hubo fraude sin pruebas.
Dime qué no pudiste verificar.
```

No necesitas pagar una suscripción para empezar: los registros públicos de dominios y la función de cabeceras de Gmail se pueden consultar directamente. Una IA con capacidad de investigación web puede ayudarte a interpretar los resultados. El acceso directo al correo depende de tu cuenta, tus permisos y las herramientas disponibles; no concedas más acceso del necesario.

## Únete a la conversación

Si estás construyendo un negocio, utilizando IA para encontrar oportunidades o aprendiendo a protegerte en internet, ven a aprender con nosotros en [Plugin & Progress, nuestra comunidad gratuita de MainEntry](https://community.mainentry.net). También invito a los miembros de la comunidad de eStage a practicar este método y compartir sus aprendizajes.

Mi objetivo no es enseñarte a tener miedo de internet. Es enseñarte a utilizar la IA con inteligencia, verificar sus hallazgos y proteger el negocio que tanto esfuerzo te está costando construir.

**Tu acción de hoy:** Revisa un correo inesperado con este método antes de responder. Si compartes tu experiencia con la comunidad, elimina los datos sensibles y evita acusar públicamente a alguien sin pruebas.
