FROM python:3.14-alpine

# Sicherheits-Updates fürs Basis-Image (Trivy-Scan: brotli-libs u. a.)
RUN apk upgrade --no-cache

LABEL org.opencontainers.image.title="ReactorSim"
LABEL org.opencontainers.image.description="Nuclear power plant control room simulation in the browser"
LABEL org.opencontainers.image.source="https://github.com/LuckyTriple7/Dockergames"
LABEL org.opencontainers.image.licenses="MIT"

# nodejs: fuer verify_run.mjs (app.py scores_add()) -- rechnet einen
# eingereichten Lauf serverseitig nach, statt den gemeldeten Kennzahlen zu
# vertrauen. Kein npm/package-lock noetig, das Skript hat keine
# Abhaengigkeiten ausserhalb der ohnehin mitgelieferten static/js-Module.
RUN apk add --no-cache curl nodejs

WORKDIR /app

COPY requirements.txt .
# pip danach wieder entfernen: Es bringt eigene Kopien von certifi und setuptools
# (pip/_vendor) mit, die Trivy als verwundbar meldet. Zur Laufzeit wird nichts nachinstalliert.
RUN pip install --no-cache-dir -r requirements.txt && \
    pip uninstall -y pip

# Root-Dateien einzeln, damit dev_run.py und dev_data/ nicht ins Image wandern.
COPY app.py .
COPY auth.py .
COPY users.py .
COPY mailer.py .
COPY persist.py .
COPY scoring.py .
COPY atomic_io.py .
COPY verify_run.mjs .
COPY VERSION .

# Verzeichnisse als Ganzes: unter static/js liegen dutzende ES-Module, eine
# Einzelliste liefe garantiert auseinander. Ein vergessenes Modul stürzt nicht
# ab, es liefert still 404 und eine halbtote Oberfläche -- deshalb prüft
# tests/test_dockerfile.py den Importgraph gegen diese COPY-Zeilen.
COPY templates/ templates/
COPY static/ static/
COPY locales/ locales/

COPY run.sh /run.sh
RUN chmod +x /run.sh

EXPOSE 17779

HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -sf http://localhost:17779/health || exit 1

CMD ["/run.sh"]
