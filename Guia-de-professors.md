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

## Creació d'un equip
La pantalla de creació d'equips està dissenyada perquè tant professors com estudiants puguin crear nous equips dins dels cursos.

**Informació general**
* **Nom de l'equip:** És un camp obligatori on s'ha d'escriure un nom per identificar l'equip.
* **Selecció del curs:** El curs ja està preseleccionat, ja que aquesta pàgina només és accessible des de la pàgina de detalls d'un curs.
* **Professor avaluador:** S'ha de seleccionar un professor del curs, que serà el responsable d'avaluar l'equip.

**Selecció de membres**
* Es mostra una llista d'estudiants que pertanyen al curs però que encara no formen part de cap equip.
* Es poden buscar estudiants pel seu nom utilitzant la barra de cerca disponible.
* És obligatori seleccionar almenys un membre per poder crear l'equip.

**Procés de creació**
1. Després de completar tots els camps i seleccionar els membres, cal fer clic al botó **"Crear Equip"**. Això mostrarà una finestra emergent (*pop-up*) amb les dades per tal de confirmar la creació de l'equip.
2. Si les dades introduïdes són correctes i es confirma l'acció, l'equip es crea i passa a ser visible a la pàgina d'equips del curs corresponent.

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


## Pàgina de detalls de les mètriques de codi (GitHub)

Aquesta pantalla permet realitzar una anàlisi exhaustiva de les mètriques de cada equip a través de diverses taules i gràfics.

> **💡 Nota sobre la sincronització:** Tant en aquesta pàgina com a la de mètriques de tasques, s'inclou el botó **"Forçar sincronització"**. Aquest botó serveix per tornar a descarregar i sincronitzar totes les dades de l'equip des de zero, ignorant el registre de l'última vegada que es van actualitzar les mètriques.

### Taula de mètriques de contribucions d'usuaris

<img width="60%" alt="Captura desde 2026-10-04 13-08-50" src="https://github.com/user-attachments/assets/f1e6d5f8-5ee3-4087-9978-e85e6d290374" />

* **#Commits:** Quantitat de *commits* realitzats per cada membre de l'equip.
* **#Línies ++:** Nombre total de línies de codi afegides per cada membre.
* **#Línies -:** Nombre total de línies de codi eliminades per cada membre.
* **#PRs Creats:** Quantitat de *pull requests* creades per cada membre.
* **#PRs Fusionats:** Quantitat de *pull requests* fusionades per cada membre.
* **Mitjana general:** A l'última columna es mostra la mitjana per a cada mètrica considerant tots els membres.

### Gràfics de mètriques

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/e8c86489-66e2-446b-96f1-8aa04572c05f" />

* **Distribució de commits:** Gràfic circular que mostra la proporció de *commits* realitzats per cada membre de l'equip.
* **Línies afegides i eliminades:** Gràfic de barres que compara les línies de codi afegides i eliminades per cada membre.

## Pàgina de detalls de les mètriques de tasques (Taiga/GitHub)

Aquesta pantalla permet realitzar una anàlisi exhaustiva de les mètriques de gestió de cada equip. Segons l'eina escollida a l'hora de crear el curs, es mostraran les mètriques corresponents a Taiga o a GitHub.

### Mètriques de Taiga

<img width="60%" alt="Captura desde 2026-10-15 18-42-02" src="https://github.com/user-attachments/assets/1b22905a-54e0-4792-a9df-478a0ac4ff38" />

**1. Taules d'històries d'usuari i tasques**
* **Total tasques:** Quantitat de tasques assignades a cada membre.
* **Total històries participades:** Quantitat d'històries d'usuari en les quals ha participat. Es calcula tenint en compte si l'estudiant té alguna tasca assignada dins de la història.
* **Percentatges:** Una segona taula inferior mostra aquests mateixos valors en format de percentatge.

**2. Detalls d'històries d'usuari**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/96a5d5fb-1b8c-47c2-a1f8-6a297f1675a1" />

Es llisten en detall totes les històries d'usuari creades al projecte de Taiga, especificant el següent:
* **Estat i esforç:** L'estat actual de la història i el nombre d'*Story Points* que té assignats.
* **Sprint:** L'*sprint* on es troba la història.
* **Repartiment de tasques:** Columnes individuals per a cada membre de l'equip on s'indica la quantitat de tasques que tenen assignades dins d'aquesta història.
* **Tasques sense assignar:** Quantitat de tasques pendents d'assignar, si n'hi ha.
* **Recompte total:** Recompte del total de tasques de la història i del total de membres que hi estan treballant.

**3. Gràfics de mètriques**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/2a5081f1-e5c5-4c8c-8d09-83c8484a7f85" />

* **Repartiment de tasques:** Gràfic circular que mostra la proporció de tasques repartides entre els membres de l'equip.
* **Participació en històries:** Gràfic circular de la proporció d'històries on ha participat cada membre.
* **Històries i tasques:** Gràfic de barres apilades que contrasta les històries (i tasques) obertes i tancades per a cada membre de l'equip.
* **Punts d'esforç (SP):** Gràfic de barres que mostra la proporció d'*Story Points* assignats a cada membre.

### Mètriques de GitHub

**1. Taules d'històries d'usuari i tasques**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/2f49f035-2094-4ebb-8d8f-b43b4adec760" />

* **Històries d'usuari:** Quantitat d'històries d'usuari assignades a cada membre.
* **Històries d'usuari tancades:** Quantitat d'històries d'usuari assignades i tancades per cada membre.
* **Tasques:** Quantitat de tasques assignades a cada membre.
* **Tasques tancades:** Quantitat de tasques assignades i tancades per cada membre.
* **Mitjana:** A l'última columna es mostra la mitjana aritmètica de les mètriques de cada fila.

**2. Taules de detalls**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/fc245113-da93-4230-9c3a-ff4ca31343fe" />

* **Detalls d'històries d'usuari:** Es llisten totes les històries creades com a *issues* a GitHub que continguin una etiqueta vàlida ("user story", "historia de usuario" o "història d'usuari"). S'indica a quin membre està assignada. Si no té responsable, la darrera columna marca "No assignat".
* **Detalls de tasques:** Funcionament idèntic al de les històries d'usuari, però filtrant exclusivament per les etiquetes vàlides de tasques ("task", "tarea" o "tasca").

**3. Gràfics de mètriques**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/7d8feb81-b15d-40e7-b6fc-9dbffd5a705e" />

* **Elements tancats:** Gràfic de barres que mostra quantes històries d'usuari i tasques ha tancat cada membre en total.
* **Distribució d'històries d'usuari:** Gràfic circular que il·lustra la proporció d'històries d'usuari totals assignades a cada membre.

## Pàgina d'historial de dades de l'equip
Aquesta pantalla serveix per veure l'evolució de l'equip durant cada iteració.

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/551028db-2894-4e22-acf2-71d8479ee9d6" />

Al final de cada iteració es calcula l'avançament de cada membre de l'equip, tant pel que fa al codi com a la gestió de tasques. Aquesta pàgina s'actualitza automàticament al final de cada iteració (segons les dates establertes pel professor en crear el curs) i les dades es calculen a les 23:59 h del dia de finalització.

En total es mostren 4 gràfics de línies evolutives que contenen la informació següent:
* **Tasques tancades:** El total de tasques tancades durant cada iteració.
* **Punts d'esforç / Històries d'usuari:** El total de punts d'esforç assignats durant cada iteració (si el curs es gestiona amb Taiga) o el total d'històries d'usuari tancades (si el curs es gestiona amb GitHub).
* **Commits:** El nombre de *commits* realitzats en cada iteració.
* **Línies de codi modificades:** El nombre total de línies de codi modificades, que correspon a la suma de les línies afegides i les línies eliminades.

## Pàgina d'avaluacions
Aquesta pàgina proporciona un desglossament de les avaluacions realitzades pels estudiants dins d'un equip. La informació s'estructura en les seccions següents:

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/647b9c6a-3a54-4f79-94cd-45a55191f0c5" />

**Taula resum**

A la part superior es presenta una taula que conté un resum global:
* **Columnes per estudiant:** Cada columna representa un membre de l'equip.
* **Mitjana de companys:** Mostra la mitjana de les avaluacions rebudes per cada estudiant per part dels seus companys al llarg de tots els períodes d'avaluació.
* **Mitjana d'autoavaluacions:** Indica la mitjana de les autoavaluacions realitzades per cada estudiant en els diferents períodes.

**Taules per període d'avaluació**

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/f4b1d41a-a877-45ea-aa8d-a5eff31f412b" />

A sota del resum global, es mostra una taula específica per a cada període d'avaluació amb la informació següent:
* **Files i columnes:** Cada fila i columna correspon a un estudiant. Les interseccions mostren la puntuació que un estudiant ha donat a un altre (o a si mateix, en el cas de la diagonal).
* **Última fila:** Indica la mitjana de les puntuacions que cada estudiant ha rebut dels seus companys durant aquell període concret.

**Sistema de colors**

Per facilitar la interpretació de les dades, les taules utilitzen el codi de colors següent:
* **Verd:** Representa valors superiors a 11, indicant avaluacions altes.
* **Vermell:** Representa valors inferiors a 9, destacant avaluacions baixes.
* **Blau:** Apareix únicament a la diagonal de les taules d'avaluació, indicant les autoavaluacions realitzades pels mateixos estudiants.

## Pàgina de reums de metriques d'un equip

<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/0d97d596-dec4-453b-85b6-94752aa3ff7c" />

A la pàgina de resum de l'equip es poden visualitzar de forma conjunta les taules de mètriques de contribucions dels usuaris i les mètriques d'històries d'usuari i tasques (Taiga/GitHub), així com la taula resum d'avaluacions.

Al final de la pàgina s'inclou un gràfic de tipus aranya (radar) per comparar visualment el rendiment global i les aportacions de cada membre.
<img width="60%" alt="imagen" src="https://github.com/user-attachments/assets/768cc701-4ab8-414e-9ec4-3ec86d243dcc" />

Aquesta vista té com a objectiu proporcionar una visió general de tota la informació rellevant de l'equip en un únic lloc. Si es requereix més detall, el professor pot accedir a qualsevol de les subpàgines específiques per aprofundir en les dades de GitHub, Taiga o en les avaluacions.