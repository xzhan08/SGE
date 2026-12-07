# Activitat 2.8 — Verificació del funcionament i documentació d'incidències

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

 - Teoria RA2

## CONDICIONS DE TREBALL

 - Treball individual.
 - Entregar al Moodle l'enllaç del github.
 - Github:
   - Treballar en el mateix repositori de la **RA1**.
   - Treballar en la branca **ra2**.
   - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

### 1. Pla de proves

Trieu **quatre** de les activitats fetes (2.1/2.2, 2.3, 2.4, 2.5, 2.6 o 2.7) i, per a cadascuna, ompliu una fitxa de prova:

### Fitxa 1
 
- **Component/activitat provada:** 2.3 — Accés per xarxa local 
- **Acció realitzada:** Obrir una regla d'entrada al tallafoc i accedir des del mòbil a `http://192.168.1.134:8069`.
- **Resultat esperat:** Des d'un altre dispositiu de la mateixa xarxa es veu la pàgina d'Odoo.
- **Resultat obtingut:** El mòbil mostra la pàgina de selecció de bases de dades d'Odoo (`technova`, `xinyizhan`).
- **Correcte (Sí/No):** Sí
 
### Fitxa 2
 
- **Component/activitat provada:** 2.4 — Instal·lació nova d'Odoo amb Docker (`odoo_prova1`)
- **Acció realitzada:** Executar `docker compose up -d` i comprovar amb `docker ps` i `docker volume ls`.
- **Resultat esperat:** Els contenidors `odoo` i `db` arrenquen, i es creen els volums `odoo-db-data` i `odoo-web-data`.
- **Resultat obtingut:** Els dos contenidors estan en marxa, el port 8070 apunta al 8069 del contenidor i els dos volums existeixen.
- **Correcte (Sí/No):** Sí
 
### Fitxa 3
 
- **Component/activitat provada:** 2.4 — Persistència de dades
- **Acció realitzada:** Crear el contacte "Client de Prova SL", fer `docker compose down` i després `docker compose up -d`.
- **Resultat esperat:** El contacte continua existint després de reiniciar els contenidors.
- **Resultat obtingut:** Després del `down` i `up -d`, el contacte es manté.
- **Correcte (Sí/No):** Sí
 
### Fitxa 4
 
- **Component/activitat provada:** 2.5 — Actualització de mòdul i instal·lació de mòdul nou
- **Acció realitzada:** Fer un backup previ amb `pg_dump`, actualitzar un mòdul des d'Apps (Upgrade) i instal·lar un mòdul nou.
- **Resultat esperat:** El mòdul continua funcionant, no es perd cap dada i el mòdul nou no trenca cap funcionalitat existent.
- **Resultat obtingut:**  Continua funcionant sense perdre altres.
- **Correcte (Sí/No):** Sí

### 2. Informe d'operacions realitzades

Redacteu un breu informe (mínim 3 operacions) amb les tasques principals fetes durant el bloc del RA2, seguint aquesta plantilla:

| Operació | Acció/comanda executada | Resultat obtingut | Data |
| :---- | :---- | :---- | :---- |
| Comprovació de Docker | `docker ps`, `docker volume ls` | Docker en marxa; es veuen els volums de la instal·lació anterior | 21/11/2026 |
| Aixecar la instal·lació nova | `docker compose up -d` (carpeta `odoo_prova1`, port 8070) | Contenidors `odoo` i `db` en marxa | 21/11/2026 |
| Backup de les bases de dades | `pg_dump -U odoo -Fc technova > /tmp/backup_technova.dump` (igual amb `technova_2`) | Fitxers `.dump` creats (1,3 MB i 2,3 MB) | 26/11/2026 |
| Verificació del backup | `pg_restore -l /tmp/backup_technova.dump` | Missatge "Backup technova correcte" | 26/11/2026 |
| Còpia dels backups al host | `docker cp odoo_prova1-db-1:/tmp/backup_technova.dump .` | "Successfully copied 1.35MB" | 26/11/2026 |
| Obertura del port al tallafoc | Regla d'entrada `Odoo 8069` (TCP, port 8069) | Accés des del mòbil per `192.168.1.134:8069` | 21/11/2026 |
 
### 3. Documentació d'una incidència

Documenteu **una incidència real** que us hagi sortit en qualsevol de les activitats del RA2 (per exemple: un error en aixecar els contenidors, un port ocupat, un mòdul que no s'actualitzava, un usuari de portal que no veia el que tocava...).

- **Data i hora:** 26/11/2026 a les 10:30
- **Activitat/component afectat:** 2.4 — Instal·lació nova d'Odoo amb Docker
- **Descripció del problema:** Amb la instal·lació anterior (`odoo_prova`) engegada, la instal·lació nova no podia arrencar perquè les dues volien fer servir el port 8069 de l'equip.
- **Passos per reproduir-lo:**
  1. Tenir engegada la instal·lació antiga (`odoo_prova`) amb el port `8069:8069`.
  2. Crear la carpeta nova `odoo_prova1` amb un `docker-compose.yml` fa servir `8069:8069`.
  3. Executar `docker compose up -d`.
- **Missatge d'error / log:** [COPIA aquí l'error real, per exemple: `Bind for 0.0.0.0:8069 failed: port is already allocated`]
- **Causa detectada:** El port 8069 de l'equip ja estava ocupat pel contenidor.
- **Solució aplicada:** Es va canviar el port de la instal·lació nova a `"8070:8069"` al `docker-compose.yml` i s'hi va accedir per `http://localhost:8070`.

## Com entregar-ho

Aquest document amb les 4 fitxes de prova, l'informe d'operacions i la fitxa d'incidència.


