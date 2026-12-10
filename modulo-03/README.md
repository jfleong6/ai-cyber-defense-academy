# Módulo 3 · Modelado de ataques con Attack Flow

> **Entregable:** laboratorio guiado «Construyan su Kali365» (Módulo 3, Sesión 3, diapositivas 25 y 26).
> **Caso:** Kali365, kit de phishing como servicio que roba sesiones de Microsoft 365. Ya lo analicé en el [Módulo 2](../modulo-02/README.md).
> **Reglas del laboratorio:** datos **ficticios**; cada paso va marcado como **observado**, **inferido** o **simulado**.

![Attack Flow de Kali365: cadena del ataque, activos arriba y defensas abajo](kali365-flujo.png)

| Archivo | Qué es |
|---|---|
| [kali365-modelo.afb](kali365-modelo.afb) | El modelo editable. Se abre en [Attack Flow Builder](https://center-for-threat-informed-defense.github.io/attack-flow/ui/) con **File → Open File** |
| [kali365-flujo.png](kali365-flujo.png) | La imagen que exporta el Builder (**File → Save as Image**), para presentar |
| [kali365-modelo.stix.json](kali365-modelo.stix.json) | Opcional: el mismo modelo en STIX 2.1, exportado por el Builder (**File → Export STIX File**) |
| [explicacion-90-segundos.md](explicacion-90-segundos.md) | La explicación ejecutiva de 90 segundos |

## Los seis pasos del laboratorio

| Paso | Lo que pide | Lo que tiene el modelo |
|---|---|---|
| 1. Documento | Nombre, autor, alcance y fuente | «Kali365 · Modelo didáctico de ataque» · autor: Jhon Fredy León García · alcance: *incident* · marca **TLP:CLEAR** · fuentes: FBI IC3 y MITRE ATT&CK (S9044) |
| 2. Núcleo | 4 acciones, 1 activo y 1 condición | **7 acciones**, **3 activos** y **1 condición** («Sesión válida») |
| 3. Ramas | 1 OR, y explicar cuándo se usa AND | **1 OR** (las dos variantes del robo) y **1 AND** (el fraude final). La explicación está en la sección 2 |
| 4. Defensa | 1 detección, 1 mitigación y 1 contramedida | **2 detecciones**, **3 mitigaciones** y **1 contramedida** (D3FEND D3-ST) |
| 5. Validación | 1 prueba del Red Team, simulada y autorizada | **1 prueba**: simulacro de phishing por código de dispositivo con una cuenta de prueba |
| 6. Entrega | `.afb` + imagen | `.afb`, PNG y STIX. El panel **PROBLEMS** del Builder 4.0 dice **«Valid Attack Flow»** (flujo válido, sin errores) |

**Escenario ficticio:** la víctima es la tesorería de **Empresa Demo S.A.S.**, que no existe. El dominio `documentos-compartidos[.]example` y la IP `203.0.113[.]25` también son inventados: `.example` y `203.0.113.0/24` están reservados para documentación, así que no apuntan a nadie real.

---

## 1. ¿Qué pasó y qué es hipótesis?

**Cómo leer las marcas:** **OBSERVADO** significa que las fuentes públicas documentan ese paso en Kali365, aunque los datos de la víctima sean ficticios. **INFERIDO** es una deducción razonable que falta comprobar. **SIMULADO** es un ejercicio de laboratorio autorizado. **CONTROL** es una medida defensiva.

| # | Paso del modelo | ATT&CK | Marca | Base |
|---|---|---|---|---|
| 1 | Envía un correo que suplanta un documento compartido (SharePoint, OneDrive, Teams o DocuSign) | T1566.002 | OBSERVADO | FBI, MITRE |
| 2 | La página falsa genera un código real de Microsoft y pide escribirlo «para ver el documento» | T1204 | OBSERVADO | FBI, MITRE |
| 3a | **Modo código:** la víctima aprueba su MFA real y el atacante recibe los tokens | T1528 | OBSERVADO | FBI, MITRE |
| 3b | **Variante intermediaria (AiTM):** la página roba la cookie de sesión | T1539 | OBSERVADO | MITRE (y Arctic Wolf, ver Módulo 2) |
| — | **Condición:** la sesión robada sigue válida | — | OBSERVADO | Así funciona el mecanismo: sin sesión válida no hay acceso |
| 4 | Entra al buzón con la identidad robada, sin contraseña ni MFA nuevos | T1550.001 | OBSERVADO | MITRE |
| 5 | Crea reglas de buzón que esconden las alertas | T1564.008 | OBSERVADO | MITRE |
| 6 | Pide un pago a un proveedor con un correo escrito por la IA del kit (BEC) | Sin ID forzado | **INFERIDO** | MITRE documenta el módulo de IA para fraude BEC en el código del kit, pero no se sabe cuánto lo usan los afiliados. Que ocurra en Empresa Demo es una inferencia del ejercicio |
| — | El **AND** antes del fraude | — | **INFERIDO** | Es una decisión de modelado: suponemos que el atacante pide el pago solo cuando ya tiene el buzón **y** escondió las alertas |
| — | La prueba del Red Team | — | **SIMULADO** | Diseñada, no ejecutada |

**Hecho ≠ hipótesis:** el OR existe porque las fuentes documentan **las dos** variantes, no porque se hayan visto en un mismo incidente.

## 2. ¿Qué significan los objetos usados?

| Objeto | Color | Qué significa | En este modelo |
|---|---|---|---|
| **Acción** (*action*) | Azul | Lo que hace el adversario, con su táctica y técnica de ATT&CK y una confianza | 7 acciones. Confianza *Certain* (100) en lo observado y *Probable* (70) en el fraude inferido |
| **Activo** (*asset*) | Naranja | Lo que está en juego | Token o sesión de M365, buzón de la tesorería y pagos a proveedores |
| **Condición** (*condition*) | Verde | Un estado que debe cumplirse para seguir. Tiene salida **T** (verdadero) y **F** (falso) | «Sesión válida». Si es verdadera, el atacante entra al buzón |
| **OR** | Rojo | **Basta un camino** para seguir | Robo por código **o** robo de cookie: cualquiera da una sesión válida |
| **AND** | Rojo | **Se necesitan todos** los caminos | Acceso al buzón **y** alertas escondidas → fraude |
| **Mitigación** (*mitigation*) | Gris | Control que reduce la probabilidad de un paso | Capacitar (M1017), bloquear el código de dispositivo y confirmar pagos por otro canal |
| **Detección** (*detection*) | Gris | Cómo vemos el paso y en qué registro | Uso anómalo del token (Entra ID) y reglas de buzón nuevas (Exchange Online) |
| **Contramedida** (*countermeasure*) | Gris | Respuesta técnica del catálogo MITRE D3FEND | D3-ST, terminar sesión: revocar sesiones y tokens |
| **Prueba del Red Team** (*red-team-test*) | Rojo oscuro | Validación autorizada de que los controles funcionan | Simulacro con una cuenta de prueba |
| **Flechas** | — | En la cadena: «lleva a». Hacia los activos: «afecta a». Desde las defensas: «mitiga», «detecta», «contrarresta» o «prueba» | — |

**¿Cuándo se usa AND?** Cuando el paso siguiente **necesita** que se cumplan **todas** las ramas a la vez. Si basta con una, es OR. Regla de la clase: si la evidencia no demuestra una bifurcación, no se presenta como un hecho. Por eso el AND de este modelo va marcado como **inferido**.

## 3. ¿Dónde intervendría el defensor?

| Momento | Control | Tipo | Qué rompe |
|---|---|---|---|
| Antes del clic | Capacitar: nunca escribir un código para «ver un documento» (M1017) | Mitigación | El engaño del paso 2 |
| En la autorización | Bloquear el inicio de sesión por código de dispositivo con Acceso Condicional, con excepciones auditadas | Mitigación | El modo código (3a). **Ojo:** no frena la variante que roba la cookie (3b). Para esa hace falta MFA resistente al phishing (llaves FIDO2 o *passkeys*) |
| **Mientras la sesión siga válida** | Alerta por uso anómalo del token + **revocar sesiones y tokens (D3-ST)** | Detección + contramedida | **La condición.** Si la sesión deja de ser válida, todo lo que está a la derecha se detiene. Este es el **punto de quiebre principal** |
| Cuando se esconde | Alerta por reglas de buzón nuevas que esconden correos | Detección | El paso 5 |
| Antes del impacto | Confirmar pagos y cambios de cuenta por otro canal ya conocido | Mitigación (proceso) | El fraude del paso 6, aunque todo lo anterior haya fallado |
| Para comprobar | Simulacro autorizado: ¿se bloquea el código?, ¿llega la alerta?, ¿se revocan las sesiones a tiempo? | Prueba del Red Team | Convierte «creemos que estamos protegidos» en un dato medido |

## 4. ¿Qué evidencia falta?

- **Registros reales.** Como el caso es ficticio, no hay ninguno. En un incidente de verdad harían falta:
  - los inicios de sesión de Entra ID, con el protocolo de autenticación «código de dispositivo», la IP y el dispositivo;
  - la auditoría de Exchange Online (operaciones `New-InboxRule` y `Set-InboxRule`);
  - los correos con sus encabezados;
  - el registro de dispositivos.
- **Qué variante se usó.** En un incidente concreto habría que demostrar si fue el código o la cookie. El OR solo dice que las dos son posibles.
- **El uso real de la IA del kit.** El módulo existe en el código, pero no hay datos de cuántos afiliados lo usan para fraude BEC.
- **Tiempos.** Faltan dos medidas: cuánto dura válida la sesión robada y cuánto tardaría la organización en detectarla y revocarla. Como referencia, Huntress midió **42 segundos** entre el clic y el acceso persistente (ver [Módulo 2](../modulo-02/incidente-analizado.md)).
- **Resultados de la prueba del Red Team.** Está diseñada, no ejecutada.
- **Eficacia de las detecciones.** Las dos alertas no se han probado contra datos.
- **Pasos que dejé fuera** para que el modelo se lea fácil: el registro de un dispositivo adicional y el phishing interno desde la cuenta comprometida. En el [Módulo 2](../modulo-02/incidente-analizado.md) aparecen como **propuestas** de mapeo (T1098.005 y T1534), porque MITRE no los mapea para Kali365.

## Cómo lo construí

1. Escribí el modelo como bundle STIX 2.1 con la extensión de Attack Flow.
2. Lo importé en **Attack Flow Builder 4.0**.
3. Ordené el diseño: la cadena en el centro, los activos arriba, las defensas debajo de cada paso y la prueba del Red Team abajo.
4. Lo validé en el panel **PROBLEMS** («Valid Attack Flow»).
5. Desde el Builder guardé el `.afb` y exporté la imagen y el STIX.

## Fuentes

1. **FBI IC3, PSA I-052126-PSA (21/05/2026).** «Kali365 Phishing-as-a-Service Kit Hijacks Microsoft 365 Access Tokens» («El kit de phishing como servicio Kali365 secuestra tokens de acceso de Microsoft 365»). https://www.ic3.gov/PSA/2026/PSA260521
2. **MITRE ATT&CK, software S9044: Kali365.** https://attack.mitre.org/software/S9044/
3. **MITRE ATT&CK, técnicas:**
   - [T1566.002](https://attack.mitre.org/techniques/T1566/002)
   - [T1204](https://attack.mitre.org/techniques/T1204)
   - [T1528](https://attack.mitre.org/techniques/T1528)
   - [T1539](https://attack.mitre.org/techniques/T1539)
   - [T1550.001](https://attack.mitre.org/techniques/T1550/001)
   - [T1564.008](https://attack.mitre.org/techniques/T1564/008)
4. **MITRE D3FEND:** D3-ST *Session Termination* («Terminación de sesión»).
5. **Arctic Wolf, Huntress y SpyCloud**, citados con detalle en el [análisis del Módulo 2](../modulo-02/incidente-analizado.md).
6. **MITRE Center for Threat-Informed Defense:** Attack Flow Builder 4.0. https://center-for-threat-informed-defense.github.io/attack-flow/ui/

## Qué aprendí en este laboratorio

- Un Attack Flow no es un dibujo del ataque. Es un **mapa de decisiones**: muestra qué tiene que salir bien para el atacante y, por lo tanto, dónde podemos romperlo.
- La **condición** es el lugar más valioso para el defensor. En Kali365, todo depende de que la sesión robada siga válida.
- Marcar cada paso como observado, inferido o simulado obliga a no vender una hipótesis como un hecho, incluso dentro de un diagrama.

> «El portafolio muestra criterio defensivo, no solamente uso de una herramienta.» (Módulo 3, diapositiva 26)
