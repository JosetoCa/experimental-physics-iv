# experimental-physics-iv

Notebooks de análisis de datos experimentales, propagación de incertidumbres y caracterización espectroscópica/estructural desarrollados en el curso **Física Experimental IV** (Instituto de Física, Universidad de Antioquia — Prof. Alejandro Vélez Zea).

---

## Prácticas y proyecto final

| Carpeta | Práctica / Tema | Contenido principal |
|---|---|---|
| [`01_poisson/`](01_poisson/) | Estadística de Poisson y radiación de fondo | Análisis de conteos radiactivos, distribución de Poisson y caracterización de radiación de fondo (`Radiación_de_fondo.ipynb`, `Estadística de Poisson*.ipynb`). |
| [`02_constante_planck/`](02_constante_planck/) | Constante de Planck y espectroscopía óptica | Determinación de la constante de Planck (`calculos_planck.ipynb`) y calibración/análisis de espectros de lámparas (`Hg_Ar`, `ThorBB2000`, LED, fluorescente) en `espectroscopia/`. |
| [`03_franck_hertz/`](03_franck_hertz/) | Experimento de Franck–Hertz | Análisis de curvas de corriente vs. voltaje acelerador y potenciales de excitación (`franck_hertz.ipynb`). |
| [`04_dilatacion/`](04_dilatacion/) | Dilatación térmica | Procesamiento de datos y ajuste lineal de expansión térmica (`dilatacion.ipynb`). |
| [`05_proyecto_zno/`](05_proyecto_zno/) | Caracterización óptica y estructural de $\mathrm{ZnO}$ / perovskita | Espectroscopía UV-Vis de reflectancia difusa (transformación de Kubelka–Munk y gráficos de Tauc para brecha óptica $E_g$ en polvo *bulk* y láminas delgadas sol-gel) y difracción de rayos X (DRX: `.csv`, `.xy`, `.xrdml`, `.rd`, `.udf`) junto con las figuras finales en `Figuras/`. |

---

## Estructura del repositorio

```text
experimental-physics-iv/
├── 01_poisson/
│   ├── Estadística de Poisson.ipynb
│   ├── Estadística de Poisson 1.1.ipynb
│   ├── Estadística de Poisson 1.2.ipynb
│   └── Radiación_de_fondo.ipynb
├── 02_constante_planck/
│   ├── calculos_planck.ipynb
│   └── espectroscopia/
│       ├── espectros_planck.ipynb
│       └── *.csv
├── 03_franck_hertz/
│   └── franck_hertz.ipynb
├── 04_dilatacion/
│   └── dilatacion.ipynb
├── 05_proyecto_zno/
│   ├── reflectancia.ipynb
│   ├── DRX/ (Gráficas.ipynb y espectros DRX)
│   ├── Datos_fin/ (reflectancia.ipynb y espectros TiO2/ZnO bulk)
│   ├── Datos_laminas/ (reflectancia.ipynb y láminas ZnO)
│   ├── Figuras/ (DRX's.png, Tauc_bulks.png, Tauc_muestras.png)
│   └── *.csv
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Requisitos e instalación

- **Python:** $\ge 3.10$
- **Dependencias:** `numpy`, `scipy`, `pandas`, `matplotlib`, `jupyter`.

En Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

En Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## Ejecución

Inicia Jupyter desde la raíz del repositorio y abre el notebook correspondiente (cada notebook carga sus archivos `.csv` de forma relativa desde su propia carpeta):

```bash
jupyter notebook
```

---

## Referencias bibliográficas

- Taylor, J. R. (1997). *An Introduction to Error Analysis: The Study of Uncertainties in Physical Measurements* (2nd ed.). University Science Books.
- Tsoulfanidis, N., & Landsberger, S. (2021). *Measurement and Detection of Radiation* (5th ed.). CRC Press.
- UNSCEAR (2008). *Sources and Effects of Ionizing Radiation*, Vol. I. United Nations.
- Kubelka, P., & Munk, F. (1931). *Ein Beitrag zur Optik der Farbanstriche*. Z. Tech. Phys., 12, 593–601.
- Tauc, J., Grigorovici, R., & Vancu, A. (1966). *Optical Properties and Electronic Structure of Amorphous Germanium*. Phys. Status Solidi B, 15(2), 627–637.

---

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta [LICENSE](LICENSE) para más detalles.
