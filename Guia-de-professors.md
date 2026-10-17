## Pàgina d'inici (Home)

La pàgina d'inici és la primera pantalla que apareix després d'iniciar sessió a **CERCLES**.
<img width="60%" alt="Captura de la pàgina d'inici del professor" src="https://github.com/user-attachments/assets/4118a039-e1f3-4026-bead-54a8f4385964" />

> **⚠️ Important:** En el cas que l'usuari no hagi configurat el seu compte de GitHub en el seu perfil, apareixerà un avís destacat. Aquest avís serveix per a recordar a l'usuari que ha de completar la configuració del seu compte de GitHub, ja que és necessari per al correcte funcionament de l'aplicació.

---

## Pàgina de perfil

La pàgina de perfil és comuna tant per a professors com per a estudiants i permet gestionar la connexió de l'usuari amb el seu compte de GitHub. Es presenten dos estats principals en aquesta pantalla:

### 1. Estat inicial (Sense connectar)

<img width="60%" alt="Captura de la pàgina de perfil sense connectar" src="https://github.com/user-attachments/assets/88b6bd47-d25b-4bdf-9513-df3dca2fa358" />

En aquest cas, el sistema mostra un botó **"Connecta amb GitHub"**, que redirigeix a la pàgina oficial de GitHub per a realitzar la connexió.

> **💡 Nota sobre la sessió:** És important parar atenció al missatge destacat en negreta. Aquest indica que, si ja existeix una sessió activa a GitHub, CERCLES associarà automàticament el compte que estigui actiu. Per a connectar un altre compte, serà necessari tancar prèviament la sessió a GitHub.

### 2. Estat connectat

Un cop s'ha establert la connexió, i per tal de poder verificar que el compte connectat és el correcte, la pàgina mostra les següents dades relacionades amb l'usuari de GitHub:

* **Nom d'usuari** a GitHub.
* **Nombre de repositoris** públics i privats.
* **Nombre d'organitzacions** en les quals participa l'usuari.

<img width="60%" alt="Captura de la pàgina de perfil connectat" src="https://github.com/user-attachments/assets/16573815-4f55-4ae6-8291-3c49b6aae71a" />

Es pot desconnectar d'aquest compte simplement fent clic al botó **"Desconnecta el compte de GitHub"**.

---

## Pàgina de cursos

Aquesta pàgina mostra una llista dels cursos en els quals l'usuari està registrat com a professor, tant els actius com els inactius (aquests últims es poden consultar a la pestanya "Inactius").

<img width="60%" alt="Captura de la pàgina cursos" src="https://github.com/user-attachments/assets/875e57dc-2ce9-41ce-8b42-a7cb99d24c97" />

**Funcionalitats principals:**

* **Accés als detalls:** Cada curs de la llista inclou informació bàsica que permet als professors accedir fàcilment als detalls específics de cadascun d'ells.
* **Creació de cursos:** A la part superior dreta s'inclou el botó **"Crear un nou curs"**, perquè el professor pugui registrar nous cursos al sistema.
* **Registre de docents:** També a la part superior dreta hi ha el botó **"Afegir professor"**, dissenyat perquè un professor pugui registrar un de nou a la base de dades.

A més a més, en aquesta captura es pot apreciar la barra lateral de navegació. Aquesta barra està visible en totes les pantalles de l'aplicació per tal de garantir un accés fàcil i ràpid a la resta de seccions.

## Pàgina de creació d'un curs
<img width="60%" alt="Captura de la pàgina crear curs" src="https://github.com/user-attachments/assets/c7033f60-60e9-4a3c-b55d-93b6790f1660" />

En aquesta pàgina, el professor ha de completar un formulari que inclou diversos camps per a configurar el curs:

* **Nom de l'assignatura:** Camp obligatori on s'ha d'indicar el nom de l'assignatura.
* **Any d'inici:** Selecció de l'any en què començarà el curs. Per simplicitat, només s'ofereixen els pròxims cinc anys disponibles.
* **Quadrimestre:** Selecció entre dues opcions: Tardor o Primavera.
* **Professors associats:** Es presenta una llista de professors actius a la base de dades, d'entre els quals s'han de seleccionar els que participaran en el curs.
* **Llistat d'estudiants (Arxiu Excel):** Cal pujar un arxiu Excel amb els estudiants que participaran en el curs. Aquest arxiu ha de contenir exactament tres columnes:
    * **Grup:** Indica el grup al qual pertany l'estudiant.
    * **Cognoms, Nom:** Cognoms i nom de l'estudiant (estrictament en aquest ordre i separats per una coma).
    * **Correu electrònic:** Correu electrònic de l'estudiant.
* **Credencials de GitHub:** Cal establir el compte de GitHub del professorat i el *token* d'accés.
* **Gestió de tasques:** S'ha d'establir si la gestió de tasques del curs es farà amb GitHub o Taiga. Si se selecciona Taiga, s'haurà d'indicar l'enllaç del servidor de Taiga que s'utilitzarà.
* **Períodes d'avaluació:** S'ha d'especificar el nombre de períodes d'avaluació (entre 0 i 5). Per a cada període indicat, s'han d'establir les dates d'inici i de finalització.

## Pàgina del curs
Aquesta pàgina permet a un professor gestionar en detall cada assignatura.
<img width="60%" alt="Captura de la pàgina d'un curs" src="https://github.com/user-attachments/assets/d1c1c11b-225e-4dd1-a2a4-346b74d2c05e" />

En aquesta pantalla es presenten les dades generals del curs, incloent-hi:

1. **Informació bàsica del curs**:
* Nom.
* Any d'inici.
* Quadrimestre.
* Compte de GitHub del professorat i el *token* d'accés.
* Nombre total d'estudiants.
* Nombre total d'equips creats.
* Nombre d'estudiants sense equip.
* L'eina amb la qual es gestionen les tasques del curs i si és amb Taiga inclou l'enllaç del servidor a Taiga que es fa servir. 
2. **Llista de professors del curs**: Es mostra el nom dels professors assignats a l'assignatura.
3. **Equips**:
* Els equips estan organitzats en seccions segons pertanyin al professor que visualitza la pantalla o a altres professors del curs.
* Cada equip inclou els seus membres i mostra una icona de verificació (*tick*) si la seva organització de GitHub ha estat configurada correctament.
4. **Estudiants sense equip**: Una taula amb els noms, grups i correus electrònics dels estudiants que no estan assignats a cap equip.

A més a més, el professor pot realitzar les següents accions des d'aquesta pàgina:
* **Modificar dades del curs**: Permet editar informació com els professors assignats o els detalls d'avaluació.
* **Afegir o esborrar estudiants**: Es poden gestionar els estudiants registrats al curs.
* **Esborrar equip**: Elimina els equips seleccionats.
* **Crear un nou equip**: Obre un formulari per registrar un equip al curs.
* **Desactivar curs**: Canvia l'estat del curs a inactiu.
* **Veure comparativa dels equips**: Veure comparativa de l'estat de cada equip del curs. 
* **Exportar a Excel**: Permet exportar la informació de cada equip del curs en format Excel.

## Pàgina de l'equip
La pàgina de l'equip mostra informació rellevant sobre l'equip i els seus membres.
<img width="60%" alt="Captura de la pàgina d'un equip" src="https://github.com/user-attachments/assets/6fb78a0e-b437-492a-96d9-93e0af1516d6" />

**Informació general**
* **Nom de l'equip:** Es mostra a la part superior de la pantalla.
* **Curs associat:** Inclou el nom de l'assignatura i el quadrimestre.
* **Organització de GitHub i/o projecte de Taiga:** Mostra l'estat de la configuració de l'organització i del projecte associat a l'equip. Si s'ha configurat correctament, s'indica amb un missatge i una icona verda.

**Funcionalitats principals**

**Accés a subpàgines** (explicades amb més detall més endavant):
* **Dades generals de l'equip:** Proporciona un resum amb informació addicional sobre els membres i el rendiment de l'equip.
* **Historial:** Mostra mètriques de l'evolució del codi i de la gestió del projecte per part dels membres de l'equip.
* **Detalls de les mètriques a GitHub i Taiga:** Mostra estadístiques detallades sobre l'activitat dels membres a l'organització de GitHub i al projecte de Taiga associat.
* **Detalls de les avaluacions:** Proporciona una vista detallada de les avaluacions realitzades dins de l'equip.

**Gestió d'estudiants:**
* **Modificar membres:** El professor pot afegir o eliminar estudiants de l'equip. A diferència dels estudiants (que ja no poden editar-ho un cop iniciada la primera avaluació), els professors poden fer aquestes modificacions durant tota la durada del curs.