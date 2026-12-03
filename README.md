# backend_jegyzeteim

BACKEND jegyzetek
Bináris kód 0 és 1 
magas szintű programozási nyelv java typescript
Közepes az assembly vagy c++
platformfüggetlen az jelenti hogy bármilyen rendszeren elfut linux window mac
a gépi kódot a cpu dolgozza fel
Szemantika és szintaktika
szemantika logikai hiba (lefordul a kód de mást fog csinálni amik akartunk)
szintaktika kihagyott betű vagy karakter (forditási gondok)
absztrakció mit jelent?
A dinamikus forditás nem kötött igy azonnal látható
a nem dinamikust le kell állitani és ujrabuildelni 
Runtime : futásidő
Compile time:  átalakitás értelmezhető nyelvre vagyis forditási idő
A Frontend javascript gyengén tipizált lazább szabályokkal
JAVA a Jokernyelv:
Ha a javat megtanulja valaki igazán profin akkor nagyon könnyű újat tanulni
Első kérdés:
Mi célból szeretném a feladatot? Pyton jó az AI fejlesztésre
Minnél közelebb vagyunk a gépi nyelvhez az annál gyorsabb pl Angular egy magas és sok a munkája a gépi forditásig
Objektum orientált programozási nyelveket használunk a backend tanfolyamon. 
Adatokat objektumokban tudunk leirni, objektumokba szervezzük
Minden objektum egyedileg tudja majd leirni nekünk hogy micsoda.

Frontend Interjúra specifikusan kell készülni pl 10 elvárás abból 7-8 kell jó fogalom róla, elég egy példa nem kell bemagoltan mint egy tételvizsga intejun.
Hétfőnként tananyag összefoglaló online röviden mindenki kérdések félreértések ilyenek
A csapatnak feladatokat látva együtt kell gondolkodni.
Én figyelek és tanulok hogy a tapasztaltabb emberek hogyan kezelnek egy ilyen feladatot.
Ilyen főnököm lenne leszúrnám
Git merch hogy minenki külön tudjon dolgozni ne irjanak egymáséba


Az algoritmus megmondja hogy milyen műveleteket milyen sorrendben kell elvégeznünk a feladat megoldásához.

SQL adatbázis az relációs adatbázis
A logolásnak pl nincs köze a másnaphoz nem kell relációs összekötés

MySQL 3306 az alap 
Elsődleges azonosító a Primary key az ID oszlopának nevezzük

Drop fogalma azzal ha drop Database akkor véglegesen eldobja
egy soros SQL komment a --
több sorra 
/*több 
sor
*/
egy táblát mindig csakis mezőkkel lehet létrehozni
CREATE TABLE student(
id INT AUTO_INCREMENT PRIMARY KEY, (int tipus azt jelenti számot akarok)
first_name varchard(36
CREATE TABLE IF NOT EXISTS (ilyenkor azt mondom hozd létra ha még nincs ilyen)
kiválasztás valahonnan almappából SELECT * FROM hospital.doctor
a * minden oszlopot visszaadja
a name csak a neveket SELECT name FROM hospital.doctor
SELECT id AS ’sorszám’, name AS ’orvos neve’ FROM hospital.doctor;
A sort recordnak nevezzük
a VARCHAR(size) jobb mint a CHAR(size) mert a varchar ha 5 betűs a szó akkor csak 5öt használ de a CHAR az 5 betű után még 95 szóközt is tesz
LONGBLOB ez kép lesz és bináris tárolású
pici profilkép az a BLOB 
TINYTEXT (255 karakter maximum) után nagyobb text aztán longtext 
ENUM az felsorolás egymás mellé irandó egy sorban



SQL fogalmak:
CREATE DATABASE a legelső és adok neki nevet végén pontosvessző majd villám és bal oldalt mini refresh gomb
CREATE TABLE pl student
IF NOT exists akkor azt mondom csináld ha még nincs
SELECT a valamit választok
FROM a táblából pl FROM  Customers (táblából)

create table if not exists student(
	id INT AUTO_INCREMENT PRIMARY KEY, (int mert számot akarok auto increment  mert azt akarom automatikusan növelődjön 1-el és elsődleges kulcsnak állitom ez mindig kell)
    first_name VARCHAR(255) NOT NULL,
    mid_name VARCHAR(100),
    last_name VARCHAR(100)
);
SELECT * FROM student; (a kiválasztott student táblát)

Kész kapcsolótábla kórház példával:

A különböző JOIN-ok azt döntik el, mi történik, ha egy sornak nincs párja:
•	INNER JOIN (sima JOIN): csak azok jönnek, akiknek van párjuk mindkét oldalon. Aki párosítatlan, kimarad.
•	LEFT JOIN: a bal (a FROM utáni) tábla minden sora jön, akkor is, ha nincs párja. A hiányzó oldal NULL lesz.
•	RIGHT JOIN: ugyanez fordítva, a jobb tábla minden sora jön.

A UNIQUE azt jelenti, hogy az oszlopban (vagy oszlopok kombinációjában) ugyanaz az érték nem szerepelhet kétszer.

Az ENUM egy olyan oszloptípus, ahol előre felsorolod a megengedett értékeket, és az oszlopba csak ezek közül kerülhet érték.


Precedencia: legmagasabb tagadás NOT majd ÉS aztán a VAGY

pl: boolean result: true || false && false (sorrend false && false igy ez false -> false majd marad a true || false -> true (itt ha systemoutprintln-be resultot kérem az true)

isValid azt jelenti istvalid van neki
hasHair vagyis van haja

ÉS eset => &&  
Igazságtábla alapján valami csak akkor igaz ha igaz ÉS igaz (true &&true) akkor igaz ha hamis ÉS igaz akkor hamis ha igaz ÉS hamis akkor is hamis

VAGY =>  jelölés: ||   
true || false az true-t ad vissza

indexExtra = 100
indexExtra ++
indexExtra = 100;
indexExtra = indexExtra +1;
és indexExtra += 1;
systemOutPrintln(indexExtra)

i++ az eggyel megnöveli ugyanazt jelenti ha pl indexExtra += 1 és indexExtra +1 mind a 3 verzió ugyanazt jelenti

a ++i viszont előbb növeli és úgy irja ki mert elöl történik a művelet a ++i

Ezek ismétlődő feladatokra használhatók:
for i : ha egy indexet akarunk ez számláló alapú
forEach csak végigmegy az elemeket az indexet nem figyeli

for ciklus az i++ után ujra kezdi a ciklust az eggyel emelt értékkel
 
for i az indexeléssel megy végig a lista elemein amig a ciklus feltétele véget nem ér

a foreach indexelés nélkül megy végig a teljes lista elemein pl gyömölcsök. "alma", "körte" , "szilva" 

3 típusú programozási nyelv van alap közepes és magas szintű az alap ha az bináris rendszerű a gép nyelve gépi nyelv 0 -1 számokból áll, a közepes az például a c és a C plusz plusz a magas szintű az áll legközelebb az emberi nyelvhez ott már konkrét angol kifejezések és szókapcsolatok is vannak ilyen a java python meg a  pascal 


