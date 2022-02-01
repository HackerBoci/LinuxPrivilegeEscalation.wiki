Felhasználók, csoportok felderítése és jogosultságaik felderítése az adott rendszeren ( User Enumeration):
  Használatban lévő user: whoami /priv
  Felhasználók listázása: net users
  Felhasználó részletei: net user felhasznalonev (pl. net user Administrator)
  További bejelentkezett felhasználók: qwinsta vagy query session
  Felhasználói csoportok: net localgroup
  Csoportok tagjai: net localgroup groupname (pl. net localgroup Administrators)

Rendszerinformációk felderítése (Collecting System Information):
  Rendszer adatai: systeminfo
  
Fájlok keresése (Searching Files):
  findstr (pl. findstr /si password *.txt
  ahol: findstr = A szövegfájlok keresi a megadott mintát
        /si = A használt mappában és almappáiban keres, valamint figylmen kívűl hagyja a kis-nagybetű különbségeket
        password = Ezt a mintát keresi a fájlokban
        *.txt = Ebben a fájltípusban)
        
  A szövegminta és fájlkiterjesztésmegváltoztatható. Általában az alábbi fejlkiterjesztéseket érdemes megpróbálni: ".txt",".xml",".ini","*.config" és ".xls" vagy ".doc"
  
Patch szint (Patch Level):
  Egy hiányzó kritikus patch a célrendszeren akár könnyen ki is használható lehet. A következő parancs listázza a telepített javításokat:
  wmic qfe get Caption,Description,HotFixID,InstalledOn
  
Hálózati csatlakozások (Network Connections):
  Az összes listening port listázása: netstat -ano
  Ahol:
    -a = Megjeleníti az összes aktív csatlakozást és listening portot a rendszeren
    -n = Megakadályozza a névfeloldást. Az IP-címek és portok számokkal kerülnek megjelenítésre
    -o = Megjeleníti a folyamat ID-jáz minden listázott csatlakozásnál
    
 Ütemezett feladatok (Scheduled Tasks):
   Néhány feladat végrehajtása ütemezve lehet megadott időpontokban. Ha emelt jogosultsági szinttel fut és a feladata módosítható, akkor könnyen kihasználható a sérülékenysége
   Parancs: schtasks /query /fo LIST /v
   
 Illesztőprogramok (Drivers):
   Parancs: driverquery
   
 Vírusirtó (Antivirus):
   Két módon lehet megállapítani, hogy fut-e vírusirtó a célgépen: listázni az összes futó szolgáltatást vagy pontosan a vírusirtó keresése
   Parancs: sc query servicename