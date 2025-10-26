# XSS (Cross-Site Scripting)

**Descripción:**  
XSS es una vulnerabilidad web que permite inyectar código JavaScript en el navegador de otros usuarios mediante entradas no saneadas. El script inyectado se ejecuta en el contexto de la página vulnerable.

**Tipos principales:**  
- **Reflected XSS:** el payload se refleja en la respuesta inmediata (por ejemplo, en la URL o parámetros).  
- **Stored XSS:** el payload se almacena en el servidor (por ejemplo, en la base de datos) y se entrega a otros usuarios.  
- **DOM-based XSS:** la manipulación insegura del DOM en el cliente permite la ejecución del payload sin pasar por el servidor.

**Cómo identificar (conceptos básicos):**  
- Revisar campos que muestran el contenido ingresado por el usuario en la página.  
- Insertar payloads de prueba y observar si se renderizan o ejecutan.  
- Analizar el flujo desde la entrada hasta el punto donde se muestra el contenido.

**Impacto posible:**  
- Robo de cookies o tokens de sesión.  
- Ejecución de acciones en nombre del usuario.  
- Redirecciones o manipulación del contenido mostrado.

**Medidas de mitigación:**  
- Escapar o codificar correctamente los datos según el contexto (HTML, atributos, JavaScript).  
- Implementar Content Security Policy (CSP) para restringir fuentes de scripts.  
- Evitar renderizar HTML no sanitizado; usar librerías de saneamiento cuando sea necesario.

**Ética:**  
Solo realizar pruebas en entornos autorizados y reportar hallazgos responsablemente.
