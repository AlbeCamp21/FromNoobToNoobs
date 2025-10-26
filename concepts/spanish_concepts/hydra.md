# hydra

**Descripción:**  
Hydra es una herramienta de fuerza bruta/ataque por diccionario orientada a servicios de red. Automáticamente prueba combinaciones de nombres de usuario y contraseñas contra protocolos como SSH, FTP, HTTP (autenticación básica y formularios), SMTP, RDP, entre otros.

**Propósito:**  
Detectar credenciales débiles o comprometidas mediante la prueba masiva de pares usuario/contraseña usando listas (wordlists). Se utiliza en auditorías de seguridad y ejercicios educativos para comprobar la robustez de las credenciales.

**Uso y funcionamiento básicos:**  
Hydra toma una lista de usuarios y una lista de contraseñas y las combina para intentar autenticarse contra un servicio objetivo. Permite ajustar concurrencia (threads), tiempos y modos de autenticación, y puede detenerse al encontrar la primera credencial válida.

**Ejemplos de uso:**
```bash
# Usar una lista de usuarios y una lista de contraseñas contra SSH
hydra -L users.txt -P passwords.txt ssh://10.10.10.5

# Probar un único usuario con una wordlist
hydra -l alice -P passwords.txt ssh://10.10.10.5

# Ajustar concurrencia (threads)
hydra -t 4 -L users.txt -P passwords.txt ssh://10.10.10.5
```

**Precauciones y buenas prácticas:**  
- Ejecutar únicamente en objetivos sobre los que tengas autorización explícita.  
- Ajustar la concurrencia y la velocidad para evitar bloqueo de cuentas, activación de sistemas de detección (IDS/IPS) o saturación del servicio.  
- Documentar y reportar los resultados de forma responsable.