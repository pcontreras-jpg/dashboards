# Registrar evidencia de entrega en el envío de plantilla sin lead

**Reportado por:** Pablo Contreras · 9-ago-2026
**Área:** Automatizaciones · **Prioridad:** Alta
**Archivo:** `web/api/_lib/workflow-engine.ts` (rama `fix/carrito-abandonado-sin-evidencia`)

---

## El síntoma

A Rueda dice que el carrito abandonado no manda mensajes. En el panel aparecen **35 envíos**, en conversaciones **no hay ninguno**, y **carritos recuperados = 0**.

## Qué está pasando de verdad

El flujo funciona hasta el envío. Lo que no funciona es el registro.

Un run de carrito abandonado tiene `subject_type = 'checkout'` — **no tiene lead**. Por eso cae en la rama no-lead de `send_template` (`workflow-engine.ts:1156-1162`). En esa rama:

- `recordOutbound` es **no-op por diseño** cuando no hay lead (`record-message.ts:19` — `lead_id` es NOT NULL).
- Y `deliveryOut` —el mecanismo que la migración **0213** creó exactamente para este caso— **nunca se setea**.

Resultado: `maba_workflow_step_log` guarda `outcome='sent'`, `reason='entregado'`, pero `wamid = null` y `delivery_status = null`. No queda rastro de si Meta aceptó el mensaje.

El comentario de `StepDelivery` (`workflow-engine.ts:869-873`) dice textual que existe *"porque recordOutbound es no-op cuando el run no tiene lead (checkout/meeting/order): sin esto, el carrito abandonado —el flujo más valioso del ecommerce— no dejaba NINGÚN rastro de si sus mensajes llegaron"*. La intención estaba; a esta rama no llegó.

## Es el único punto de envío sin evidencia

Barrido de los 6 puntos de envío del motor:

| Línea | Envío | ¿Escribe `deliveryOut`? |
|---|---|---|
| 1021 | `sendTemplateOrText` (back in stock) | Sí → :1029 |
| 1072 | `sendByChannel` (send_message) | Sí → :1078 |
| 1125 | `sendTemplateOrText` (con lead) | Sí → :1130 |
| **1158** | **`sendTemplateOrText` (sin lead)** | **No** ← el bug |
| 1201 | `sendByChannel` (ai_followup) | Sí → :1214 |
| 1236 | `sendTemplateOrText` (ai_followup fallback) | Sí → :1247 |

## Datos de producción (A Rueda, merchant `7bba7dcb…`)

- Flujo `a6e19022-c624-4769-99b5-b8c8eac78015` "Carrito abandonado", activo, engine graph.
- **35 runs**, todos `status = done`, todos con outcome `sent` / `entregado`.
- **35 de 35** con `wamid = null` y `delivery_status = null`.
- Plantilla `3da32685…` (`carrito_abandonado_paso_1_3da32685f6a4`): `approved`, UTILITY, es. **No es problema de plantilla.**
- Último mensaje de automatización registrado en `maba_messages`: **31-jul-2026**, y falló con `fuera_de_ventana_24h`. Después de esa fecha, nada.
- De 7 teléfonos de carritos recientes, **6 nunca abrieron conversación**.
- El bot que envía (Coke, `2af467fb…`) sí entrega mensajes normales con wamid real — el último hoy 9-ago 19:48. **El número está sano.**

## El arreglo

Tres líneas: escribir `deliveryOut` en la rama no-lead, con el mismo shape y las mismas condiciones que la rama con lead (`:1130`).

```diff
     const resNL = await sendTemplateOrText(supabase, wf.merchant_id, contactLead, tpl, vars);
+    if (resNL.ok || noRetry.includes(resNL.reason ?? '') || isMetaDefiniteRejection(resNL.reason) || isAmbiguousSend(resNL.reason)) {
+      deliveryOut.v = { wamid: resNL.wamid ?? null, status: statusFromSendResult(resNL), error: resNL.ok ? null : (resNL.reason ?? null) };
+    }
     if (resNL.ok) { reasonOut.v = 'entregado'; return 'ok'; }
```

Todos los símbolos ya están en alcance en esa función. `tsc --noEmit -p api` pasa sin errores nuevos.

El parche completo está en `C:\Users\Pablo\dashboards-compartidos\fix-carrito-abandonado.patch` y en la rama `fix/carrito-abandonado-sin-evidencia` (worktree `C:\Users\Pablo\maba-fix-carrito`). No se pudo commitear desde la sesión de Pablo: el hook del repo solo permite documentos.

## Qué hay que hacer después de deployar

Esto **no arregla el envío** — arregla la ceguera. Con el fix, el próximo carrito muestra si Meta aceptó o rechazó, y con qué error.

1. Aplicar el parche y deployar.
2. Esperar el siguiente carrito de A Rueda (entran varios por día).
3. Mirar `maba_workflow_step_log` para ese run:
   - **`wamid` con valor** → los mensajes sí salían; el problema es de conversión, no de envío.
   - **`delivery_status = failed` + `delivery_error`** → ahí está la causa real, y se arregla con nombre y apellido.

## Por qué es Alta

No es cosmético. Es el flujo de mayor retorno del ecommerce, lleva al menos desde el 31-jul sin un solo registro, y **hoy no existe forma de saber si está funcionando o no** — ni para el merchant ni para nosotros. Cualquier diagnóstico posterior depende de esto.
