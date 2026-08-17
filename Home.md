Welcome to the Linux-AfterBurner wiki!
cd /home/krysa/Plocha/MSI_Afterburner_Linux

# 1. Vytvoření requirements.txt
cat << 'EOF' > requirements.txt
PyQt5
psutil
EOF

# 2. Vytvoření kompletního README.md
cat << 'EOF' > README.md
# Linux-AfterBurner

Grafický a konzolový nástroj pro správu TDP a monitorování systémového výkonu procesorů AMD Ryzen na systémech Linux (Ubuntu).

## Požadavky

* **Systémové balíčky:** `g++`, `python3`, `python3-pip`
* **Nástroj pro TDP:** `ryzenadj`
* **Python knihovny:** `PyQt5`, `psutil`

Instalace závislostí na Ubuntu/Debianu:
```bash
sudo apt update
sudo apt install build-essential python3-pyqt5 python3-psutil