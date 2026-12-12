# Tranquilein

> **Más vale prevenir que transferir.**  
> *El estafador necesita a la víctima sola. Tranquilein pone a la familia a su lado.*

Proyecto desarrollado para **Hackaconce 2026 · Track 02 (Desinformación y deepfakes)** por **X Corporation (Mesa 8)**.

## El problema
Las estafas telefónicas (*vishing* y suplantación de familiares bajo urgencia) dependen del pánico y el aislamiento de la víctima. En Chile (2025), se estima que el **29 %** de las víctimas de fraude digital perdió su dinero mediante una llamada (~86.000 fraudes y ~\$42.500 millones de pesos reclamados a la banca).

## ¿Cómo funciona?
Tranquilein protege a personas mayores y a su familia usando señales simples del teléfono, **sin escuchar llamadas ni usar IA en ejecución**:

1. **Detección en segundo plano:** identifica si hay una llamada activa desde un número desconocido y si se abre una app bancaria durante la llamada (además de señales contextuales como duración > 3 min y horario nocturno).
2. **Intercepción preventiva:** pausa el acceso al banco antes de que ocurra la transferencia y solicita verificar la **palabra clave familiar** (que solo vale si el familiar la dice primero).
3. **Pausa y verificación real:** si la palabra no coincide, aplica una pausa de 30 segundos, avisa al grupo familiar y ofrece colgar para llamar directamente al número guardado del familiar. La decisión final siempre queda en manos de la persona.

## Privacidad y ética por diseño
- **Sin audio ni lectura de mensajes:** nunca graba llamadas ni accede a saldos, montos o claves bancarias.
- **Sin IA en tiempo de ejecución:** las reglas de intercepción son locales y transparentes.
- **Limitaciones conocidas:** la intercepción durante llamadas aplica solo a Android, requiere configuración previa del grupo familiar y no cubre otros canales (SMS, WhatsApp sin llamada o transferencias desde computador).

## Contenido del repositorio
- `index.html` — Prototipo web interactivo (simulación local con datos ficticios, panel de señales en vivo y guía paso a paso de 9 etapas).
- `Tranquilein · Pitch Hackaconce 2026 Final.pptx` / `.pdf` — Presentación del proyecto.
- `Hoja de riesgos - X Corporation Mesa 8.docx` — Análisis de riesgos, privacidad y mitigaciones.

## Cómo probar la demo
Abre `index.html` directamente en cualquier navegador moderno (no requiere instalación ni servidor). Usa las flechas `→` / `←` o `Espacio` para avanzar en la guía, `R` para reiniciar y `P` para ocultar el panel de guía.
