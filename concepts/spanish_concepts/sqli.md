# SQLi (Inyección SQL)

**Descripción:**  
SQL Injection (inyección SQL) es una vulnerabilidad que surge cuando una aplicación web construye consultas SQL de forma insegura usando datos proporcionados por el usuario. Un atacante puede manipular la consulta para leer o modificar datos, o alterar la lógica de la aplicación.

**Tipos comunes:**  
- **In-band (Error-based / Union-based):** el atacante obtiene resultados directamente en la misma respuesta.  
- **Blind SQLi:** la aplicación no muestra datos, pero se infiere la información mediante condiciones booleanas o temporizadas.  
- **Out-of-band:** el atacante obtiene datos por un canal alternativo (menos frecuente).

**Cómo detectar (conceptos básicos):**  
- Probar entradas sospechosas (parámetros GET/POST, formularios, cookies, cabeceras) con payloads controlados.  
- Observar errores SQL o cambios en la respuesta que indiquen ejecución de consultas.  
- Usar herramientas de análisis inicial y confirmar manualmente.

**Impacto potencial:**  
- Exposición de datos sensibles.  
- Modificación o borrado de información.  
- Bypass de autenticación.  
- En casos avanzados, ejecución de comandos en el sistema si la base de datos lo permite.

**Medidas de mitigación:**  
- Usar consultas parametrizadas (prepared statements) que separen datos y lógica.  
- Validar y normalizar entradas del usuario.  
- Aplicar el principio de mínimos privilegios a la cuenta de la base de datos.  
- Registrar y monitorear consultas inusuales.

**Ética:**  
No realizar pruebas de SQLi fuera de entornos autorizados; reportar vulnerabilidades de forma responsable.
