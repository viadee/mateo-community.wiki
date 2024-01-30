```Shell
# Container mit Display-Variable erzeugen und starten; VNC auf Port 15900; mateo auf 8124; Eucon-Schlüssel
docker run --publish 8124:8123 --env DISPLAY=":1" --publish 15900:5900 --env MATEO_LICENSE="[...]" \
    --env MATEO_HOST=http://localhost:8124/ --name mateo-vnc-test --detach gcr.io/vtf-cloud/mateo-licensed

# Konsole zum Container öffnen
docker exec -u 0 -it mateo-vnc-test bash

# (In Container-Konsole) Headless-Variable anpassen
sed -i 's/MATEO_HEADLESS=true/MATEO_HEADLESS=false/g' /opt/mateo/bin/start

# (In Container-Konsole) SHM-Nutzung für Chrome deaktivieren
sed -i 's/chromeOptions=/chromeOptions=--disable-dev-shm-usage/g' /opt/mateo/config/environment.properties

# (In Container-Konsole) Nötige Pakete installieren
apt update; apt install -y x11vnc xvfb

# Container stoppen (Neustart von mateo wegen Änderungen an Headless-Variable erforderlich)
docker restart mateo-vnc-test

# Konsole zum Container öffnen
docker exec -u 0 -it mateo-vnc-test bash

# (In Container-Konsole) Virtuellen Framebuffer und VNC-Server starten, Konsole schließen
Xvfb $DISPLAY -screen 0 1920x1080x16 &
x11vnc -display $DISPLAY -forever -bg
exit
```