# Kali365 en 90 segundos (explicación ejecutiva)

> **Para:** la gerencia. **Escenario ficticio:** Empresa Demo S.A.S. **Apoyo visual:** [kali365-flujo.png](kali365-flujo.png).
> Unas 220 palabras: a ritmo tranquilo caben en 90 segundos.

**[0 a 15 s] Qué pasa.**
Kali365 es un kit de phishing que se alquila. Llega un correo que parece un documento compartido y le pide a la persona escribir un código en la página **real** de Microsoft. Con ese gesto, y con su propia verificación en dos pasos, le entrega la sesión al atacante.

**[15 a 35 s] Por qué importa.**
El atacante no necesita la contraseña. Entra al correo de la tesorería y crea reglas para que no veamos las alertas. Con el asistente de IA que trae el kit, puede escribirle a un proveedor para desviar un pago. Ese último paso, en nuestro caso, es una inferencia. Lo demás lo documentan el FBI y MITRE.

**[35 a 70 s] Dónde lo rompemos.**
Todo depende de una cosa: que la sesión robada siga válida. Por eso proponemos cuatro medidas:
1. Bloquear el inicio de sesión por código de dispositivo, con excepciones controladas.
2. Una alerta cuando la cuenta se use desde una IP o un dispositivo nuevos.
3. Revocar de inmediato todas las sesiones cuando salte esa alerta.
4. Una regla de negocio: ningún pago ni cambio de cuenta bancaria se aprueba solo por correo.

**[70 a 90 s] Qué pedimos.**
Autorización para un simulacro controlado, con una cuenta de prueba. Mediremos si el bloqueo funciona, si la alerta llega y en cuánto tiempo revocamos la sesión. Con ese resultado sabremos si estamos protegidos o si solo lo creemos.
