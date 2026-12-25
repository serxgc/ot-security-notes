# El correo que reenviaste sin copia oculta ya es una fuga de datos
### Cómo el ciclo de vida de identidades falla antes de que entre ningún atacante

La mayoría de incidentes de seguridad no empiezan con un exploit. Empiezan con una lista de distribución mal gestionada, un correo mandado sin copia oculta, o una cuenta de alguien que ya no trabaja ahí y que nadie se acordó de desactivar. Ninguno de los tres requiere técnica. Los tres son, sin embargo, superficie de ataque real.

## El fallo 1: el correo "para todos" sin CCO

Cuando alguien manda un correo a una lista grande metiendo a los destinatarios en "Para" o "CC" en vez de en copia oculta (CCO/BCC), cada uno de ellos recibe de regalo la lista completa de direcciones corporativas de la organización.

No hace falta ningún ataque: es información entregada por error humano, sin que el firewall ni el antivirus puedan hacer nada. Y esa lista es exactamente lo que un atacante necesita para una campaña de phishing dirigida. Con el formato de dirección deducible (`nombre.apellido@empresa.com`) y, a menudo, el asunto del correo indicando departamento o proyecto, ya tiene objetivos y contexto para suplantar a alguien de dentro. Es reconocimiento gratuito, regalado por la propia organización.

## El fallo 2: cuentas que siguen vivas después de la baja

Este es más grave. Si el proceso de baja no desactiva la cuenta en el momento exacto en que la persona deja de trabajar ahí, esa persona puede seguir accediendo con sus propias credenciales, sin necesidad de ningún ataque: solo tiene que entrar con lo que ya tenía.

Y el riesgo no termina con la propia persona. Una cuenta o alias que permanece activo es también una puerta que nadie vigila desde fuera: nadie revisa sus accesos, nadie nota si alguien la usa. Si la contraseña se filtró en otro sitio antes de la baja —algo frecuente, por reutilización de contraseñas entre servicios—, sigue siendo válida indefinidamente, y la usa quien la tenga, no solo quien la tenía legítimamente.

Encaja directamente con **Valid Accounts (T1078)** de MITRE ATT&CK: usar una cuenta legítima es mucho más difícil de detectar que un intento de intrusión externo, porque el sistema la trata como tráfico normal. No hay alerta que salte, porque, técnicamente, nada ha fallado.

## Por qué los dos fallos son el mismo problema

Ambos son síntomas de que nadie gestiona el **ciclo de vida de la identidad**: alta, cambios de rol, y sobre todo baja. Una organización que no automatiza ni revisa periódicamente ese ciclo acumula, con el tiempo, cuentas fantasma y listas de distribución que nadie depura. Cuantos más años de antigüedad tiene una empresa, más grave suele ser esto, porque el problema no se nota en el día a día: una cuenta inactiva no genera tickets, no rompe nada, simplemente espera.

Es el mismo patrón que ya vimos con la trazabilidad industrial y con EtherCAT: lo que parece administrativo o irrelevante —una lista de correo, una cuenta que ya no se usa— es, en realidad, donde vive buena parte del riesgo real, precisamente porque nadie lo trata como seguridad.

## Qué revisar

1. **¿Existe un proceso formal de baja que incluya TI**, no solo RRHH? Si el aviso de que alguien se va no llega de forma automática al equipo que gestiona cuentas, hay una ventana de tiempo —a veces días, a veces meses— en la que la cuenta sigue activa sin que nadie lo sepa.
2. **¿Se revisan periódicamente las listas de distribución** para ver quién sigue en ellas y si debería seguir?
3. **¿El correo corporativo fuerza CCO en listas grandes**, o depende de que cada persona se acuerde cada vez?
4. **¿Hay una alerta si una cuenta dada de baja intenta autenticarse**, o simplemente queda deshabilitada sin que nadie lo compruebe después?

## Controles, de menor a mayor esfuerzo

1. **Formación básica y una plantilla de correo masivo con CCO por defecto.** Coste cero, elimina el fallo 1 casi por completo.
2. **Checklist de baja compartido entre RRHH y TI**, con fecha de ejecución registrada y desactivación inmediata, el mismo día. Requiere coordinación entre departamentos, no herramienta nueva.
3. **Revisión trimestral de cuentas activas contra la plantilla de personal.** Detecta lo que el checklist de baja no capturó a tiempo.
4. **Automatizar la baja de cuentas** vía integración entre el sistema de RRHH y el directorio (Active Directory, Google Workspace, lo que corresponda). El esfuerzo más alto, pero cierra la ventana de tiempo por completo.
5. **Alertas de autenticación en cuentas marcadas como dadas de baja.** Complementa al punto 4: si por algún motivo una cuenta sigue viva, al menos que se sepa en el momento en que alguien intenta usarla.

## La idea de fondo

La gestión de identidades no es glamurosa, no suena a "hacking" y por eso se descuida. Pero una cuenta sin dar de baja o una lista de correo sin depurar no son errores administrativos menores: son, literalmente, acceso sin vigilancia. La seguridad de una organización rara vez se rompe por un exploit sofisticado. Se rompe por una puerta que alguien dejó abierta y nadie volvió a comprobar.
