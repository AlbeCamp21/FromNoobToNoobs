# nmap

**Description:**  
Nmap (Network Mapper) is an open-source tool for network discovery and mapping. It identifies live hosts, open ports, running services, and often service versions and operating systems.

**Purpose:**  
Collect information about an attack surface as a preliminary step in audits or penetration tests.

**Common uses:**  
- Discover hosts on a network.  
- Identify open ports on a host.  
- Detect services and versions (`-sV`).  
- Run NSE scripts to gather additional info or detect vulnerabilities (`-sC` or `--script`).

**Practical examples:**
```bash
# Basic host scan
nmap 10.10.10.5

# Scan all ports with basic scripts and version detection
nmap -p- --min-rate=5000 -sCV 10.10.10.5

# OS detection (requires privileges)
sudo nmap -O 10.10.10.5

# Save results in multiple formats
nmap -oA scan_results 10.10.10.5
```

**Precautions and best practices:**  
- Run nmap only on hosts and networks where you have permission.  
- Adjust speed (`--min-rate`, `-T`) based on network quality to avoid congestion or detection.  
- Use `sudo` for advanced techniques when necessary (`-sS`, `-O`).  
- Combine nmap findings with manual analysis and other tools to validate results.