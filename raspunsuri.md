# Utilizați pentru texturare imagini cu transparență și fără. Ce observați?

Când se utilizează imagini fără transparență, textura va acoperi complet suprafața obiectului 3D, ascunzând geometria de dedesubt. Obiectul va avea un aspect opac și compact.

Când se utilizează imagini cu transparență, zonele transparente ale texturii permit vizualizarea geometriei sau a obiectelor din spatele suprafeței texturate. Este necesară activarea blending-ului în OpenGL pentru a procesa corect canalul alpha. Pot apărea efecte vizuale interesante, cum ar fi suprafețe semi-transparente sau decupaje în obiecte. Ordinea de randare devine importantă în acest caz, deoarece obiectele transparente trebuie desenate de la cele mai îndepărtate la cele mai apropiate pentru a evita artefactele vizuale.

# Ce formate de imagine pot fi aplicate în procesul de texturare în OpenGL?

OpenGL suportă diverse formate de imagine pentru texturare, cele mai comune fiind BMP (Bitmap), care este un format simplu, necomprimat și ușor de procesat, PNG (Portable Network Graphics), care suportă transparență prin canalul alpha și oferă compresie fără pierderi, JPEG sau JPG, care utilizează compresie cu pierderi și nu suportă transparență, fiind potrivit pentru imagini fotografice, TGA, care suportă transparență și este utilizat frecvent în aplicații grafice, și DDS (DirectDraw Surface), un format optimizat pentru texturi care suportă compresie și mipmaps.

Este important de menționat că OpenGL nu încarcă direct aceste formate, fiind nevoie de biblioteci auxiliare precum STB Image, DevIL sau FreeImage pentru a converti imaginile în array-uri de date pe care OpenGL le poate utiliza.

# Specificați ce se întâmplă atunci când se modifică culoarea (prin manipularea canalelor RGB) obiectului texturat

Când se modifică culoarea obiectului texturat prin manipularea canalelor RGB, efectul depinde de modul de texturare utilizat. În modul de modulație, care este cel mai comun, culoarea obiectului 3D este înmulțită component cu component cu culoarea texturii. De exemplu, dacă obiectul este roșu cu valorile (1.0, 0.0, 0.0) și textura este verde cu valorile (0.0, 1.0, 0.0), rezultatul va fi negru (0.0, 0.0, 0.0). Dacă obiectul este alb (1.0, 1.0, 1.0), textura își păstrează culorile originale, iar dacă obiectul este gri (0.5, 0.5, 0.5), textura va apărea mai întunecată.

În modul decal sau replace, culoarea obiectului este ignorată și se folosește doar culoarea texturii. Acest mecanism permite aplicarea de tinte sau nuanțe pe texturi fără a le modifica, combinarea efectelor de iluminare cu texturarea și crearea de variații de culoare pentru același obiect texturat.

# Ce deosebiri există între scena ce utilizează obiecte texturate în modul iluminare activat, respectiv dezactivat?

Cu iluminarea dezactivată, textura apare cu culorile sale originale, nemodificate. Nu există umbre, reflexii sau variații de luminozitate pe suprafață, iar aspectul este plat și lipsit de profunzime. Obiectele pot părea bidimensionale chiar dacă sunt 3D.

Cu iluminarea activată, textura este modulată de calculele de iluminare precum difuza, speculara și ambientala. Apar umbre și zone mai luminoase sau mai întunecate pe suprafața texturată, ceea ce conferă obiectelor un aspect mult mai realist și tridimensional. Normalele suprafeței influențează modul în care lumina interacționează cu textura, iar textura se poate combina cu proprietățile materialului precum specular și shininess. Detaliile texturii sunt evidențiate mai bine prin variațiile de lumină și umbră.

În concluzie, iluminarea activată adaugă realismul necesar pentru a crea scene 3D convingătoare, făcând texturarea să interacționeze corect cu sursele de lumină din scenă.