# nmap

**Descripción:**  
Nmap (Network Mapper) es una herramienta de código abierto para el descubrimiento y mapeo de redes. Identifica hosts activos, puertos abiertos, servicios en ejecución y, en muchos casos, versiones de servicios y sistema operativo.

**Propósito:**  
Recopilar información sobre la superficie de ataque de un objetivo como paso previo a auditorías o pruebas de penetración.

**Uso común:**  
- Descubrimiento de hosts en una red.  
- Detección de puertos abiertos en un host.  
- Identificación de servicios y versiones (`-sV`).  
- Ejecución de scripts NSE para recopilar información adicional o detectar vulnerabilidades (`-sC` o `--script`).

**Ejemplos prácticos:**
```bash
# Escaneo básico de un host
nmap 10.10.10.5

# Escanear todos los puertos con scripts básicos y detección de versión
nmap -p- --min-rate=5000 -sCV 10.10.10.5

# Detección de sistema operativo (requiere privilegios)
sudo nmap -O 10.10.10.5

# Guardar resultados en varios formatos
nmap -oA scan_results 10.10.10.5
```

**Precauciones y buenas prácticas:**  
- Ejecutar nmap solo en hosts y redes donde tengas permiso.  
- Ajustar la velocidad (`--min-rate`, `-T`) según la calidad de la red para evitar saturación o detección.  
- Usar `sudo` para técnicas avanzadas cuando sea necesario (por ejemplo, `-sS`, `-O`).  
- Complementar los hallazgos con análisis manual y otras herramientas.
