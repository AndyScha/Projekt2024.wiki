[[_TOC_]]

# Projektbeschreibung

Das Kooperationsprojekt "X-Media Music Storytelling Plattform", entwickelt in Zusammenarbeit zwischen dem RBB Berlin und Studierenden der BHT, zielt darauf ab, eine innovative Plattform für junge, noch unbekannte MusikerInnen sowie MedienmacherInnen in Berlin und Brandenburg zu schaffen. Diese multifunktionale App ermöglicht es, die KünstlerInnen durch ein Netzwerk aus Medienproduktion und öffentlicher Präsenz bekannter zu machen. NutzerInnen können über eine interaktive Karte die Auftritte von StraßenkünstlerInnen in Echtzeit verfolgen, während gleichzeitig die Arbeit der MedienmacherInnen, die für die Erstellung von Werbematerial wie Videos und Fotos verantwortlich sind, hervorgehoben wird. Diese Plattform bietet somit eine essentielle Schnittstelle, um junge Talente zu fördern und eine kulturelle Vernetzung innerhalb der urbanen Landschaft Berlins und Brandenburgs zu unterstützen.

# Teammitglieder

| Name | E-Mail | Matrikelnummer |
|------|:------:|---------------:|
| Justyna Nowicka | s85980@bht-berlin.de | 925841 |
| Marcel Kaschig | s86131@bht-berlin.de | 926775 |
| Sarah Moeller | s53097@bht-berlin.de | 916832 |
| Miro Konieczna | s85930@bht-berlin.de | 927234 |
| Andreas Schaaf | s86592@bht-berlin.de | 926137 |
| Rabia Saglam | s87774@bht-berlin.de | 933422 |
| Clara Frick | s88127@bht-berlin.de | 935942 |

# Teamzusammensetzung

Unser Team besteht aus engagierten Studierenden der Berliner Hochschule für Technik (BHT) und erfahrenen Fachleuten des Rundfunk Berlin-Brandenburg (RBB). Gemeinsam entwickeln wir innovative Formate für Musik-Medienproduktionen.

## Kommunikation

Kommunikation war ein entscheidender Faktor für den Erfolg unseres Teams. Wir haben einen regelmäßigen Meeting-Zeitplan etabliert, um in Kontakt zu bleiben und eventuelle Probleme zeitnah zu besprechen. Unsere Meetings fanden zweimal pro Woche statt, mittwochs und freitags. Je nach Verfügbarkeit haben wir uns entweder auf Discord oder persönlich getroffen. Während dieser Meetings haben wir Fortschritte und Herausforderungen besprochen und die kommende Woche geplant.

Mittwochs haben wir uns auf Discord getroffen, um die Erfolge der Woche zu überprüfen und hervorzuheben. Dies hat es uns ermöglicht, ungelöste Probleme zu identifizieren und uns auf unser persönliches Freitags-Meeting mit Oliver und Frank, unseren Projektleitern, vorzubereiten. Während dieser Treffen präsentierten wir unsere wöchentlichen Erfolge und erarbeiteten einen Plan für die folgende Woche.

Während der Arbeit an den Aufgaben des Projektes waren wir zudem stets im Discord-Channel, um eine kontinuierliche Kommunikation und Zusammenarbeit zu ermöglichen.

Durch die konsequente Nutzung unserer Kommunikationskanäle und die Einhaltung unseres Meeting-Zeitplans konnten wir die Zusammenarbeit fördern, Probleme schnell ansprechen und einen reibungslosen Arbeitsablauf während des gesamten Projekts sicherstellen.

# Tech Stack

## Frontend

<img width="702" alt="Frontend" src="https://github.com/user-attachments/assets/fa280e8a-445c-44a0-9b5d-b3db69fcabba">

* React Native
  * JavaScript
  * Tailwind CSS
  * Babel
    * Nativewind
  * Expo
    * Expo Library
  * Axios

### React Natice

[React Native](https://reactnative.dev/) ist ein Framework zur Entwicklung von plattformübergreifenden mobilen Anwendungen. Es ermöglicht die Erstellung von Apps für sowohl iOS- als auch Android-Geräte mit einer gemeinsamen Codebasis. JavaScript ist die Programmiersprache, die wir für die Entwicklung unseres Projekts gewählt haben. Darüber hinaus nutzen wir verschiedene Bibliotheken von React und React Native, um die Entwicklung zu erleichtern und die Funktionalität unserer App zu erweitern.

### Tailwind CSS

[Tailwind CSS](https://tailwindcss.com/) wird für das Styling der Benutzeroberfläche verwendet. Dies ist eine Utility-First CSS-Bibliothek, die es uns ermöglicht, schnell und effizient benutzerdefinierte Designs zu erstellen. Zusammen mit klassischem CSS sorgt Tailwind CSS für eine konsistente und ansprechende Benutzeroberfläche. Zusätzlich nutzen wir [Nativewind](https://github.com/marklawlor/nativewind), das Tailwind CSS direkt in React Native integriert. Nativewind bietet die gleichen Vorteile wie Tailwind CSS, ist jedoch speziell für die Verwendung mit React Native optimiert.

### Babel

[Babel](https://babeljs.io/) ist ein JavaScript-Compiler, der es uns ermöglicht, modernes JavaScript zu schreiben, das auch auf älteren Plattformen lauffähig ist. Babel übersetzt neuere JavaScript-Syntaxen in eine kompatible Version, wodurch wir aktuelle JavaScript-Funktionen nutzen können, ohne uns um die Unterstützung älterer Geräte zu sorgen.

### Expo

[Expo](https://expo.dev/) bietet eine Plattform für die schnelle Entwicklung und Bereitstellung von React Native-Anwendungen. Es enthält eine Vielzahl von Tools und Bibliotheken, die die Entwicklungszeit verkürzen und die Bereitstellung vereinfachen. Die [Expo Library](https://docs.expo.dev/versions/latest/) umfasst zahlreiche nützliche Komponenten und APIs. Ein Beispiel dafür ist Expo Routing, das wir verwenden, um die Navigation zwischen verschiedenen Screens zu organisieren.

**Hinweis:** Derzeit verwenden wir sowohl Bibliotheken von Expo als auch von React Native, was gelegentlich zu Verwirrung führt, insbesondere beim Routing. Expo bietet "Expo Router" und React Native bietet "useNavigation", was manchmal zu Konflikten führt. Wir arbeiten daran, ein einheitliches System zu implementieren, um diese Probleme zu beheben und die Entwicklung effizienter zu gestalten.

### Axios

[Axios](https://axios-http.com/) ist eine Bibliothek für HTTP-Anfragen, die wir zur Kommunikation mit unserem Backend verwenden. Sie ermöglicht es uns, Daten von externen APIs abzurufen und an den Server zu senden. Zum Beispiel nutzen wir Axios, um in der integrierten Kartenfunktion nach Straßen oder bestimmten Orten zu suchen und diese Informationen in unserer App darzustellen.

## Backend

<img width="702" alt="Backend" src="https://github.com/user-attachments/assets/63af2f74-2bdc-446b-93eb-d8f21a54ce46">

* Firebase
  * Firebase Authentication
  * Firestore
  * Firebase Storage
* Google Cloud

### Firebase

[Firebase](https://firebase.google.com/) ist eine Plattform, die eine Vielzahl von Backend-Diensten und -Tools zur Unterstützung der App-Entwicklung bietet. Sie erleichtert die Entwicklung durch Bereitstellung sofort einsatzbereiter Backend-Dienste, die leicht integriert und verwendet werden können. Zu den wichtigsten Diensten gehören:

#### Firebase Authentication

[Firebase Authentication](https://firebase.google.com/products/auth) bietet umfassende Lösungen zur Benutzeranmeldung und -authentifizierung. Es unterstützt verschiedene Authentifizierungsmethoden, einschließlich E-Mail/Passwort, Telefon, Google, Facebook und viele mehr. Mit Firebase Authentication können wir die Sicherheit und Verwaltung von Benutzerkonten in unserer App effizient handhaben.

#### Firestore

[Firestore](https://firebase.google.com/products/firestore) ist eine flexible, skalierbare NoSQL-Datenbank für die Speicherung und den Abruf von Daten. Firestore ermöglicht es uns, Echtzeit-Datenabfragen und -synchronisierungen durchzuführen, was besonders für Anwendungen mit dynamischen Daten nützlich ist. Es unterstützt sowohl Cloud- als auch lokale Datenbanken, was es zu einer leistungsstarken Lösung für das Datenmanagement macht.

#### Firebase Storage

[Firebase Storage](https://firebase.google.com/products/storage) bietet eine robuste Lösung zur Speicherung und Verwaltung von Benutzerdaten wie Bildern, Videos und anderen Dateien. Es gewährleistet eine sichere und skalierbare Speicherung, die nahtlos in andere Firebase-Dienste integriert werden kann. Firebase Storage erleichtert das Hochladen, Herunterladen und Verwalten von Dateien, die in unserer App verwendet werden.

### Google Cloud

[Google Cloud](https://cloud.google.com/) haben wir verwendet, um das Projekt zu testen und zu evaluieren, wie bestimmte Funktionen implementiert werden können, die dauerhaft im Einsatz sind. Ein Beispiel dafür ist das automatische Löschen eines Events nach 24 Stunden. Da Google Cloud jedoch Kosten verursacht, haben wir beschlossen, diese Lösung vorerst beiseite zu legen und das Projekt nicht über Google Cloud zu deployen. Stattdessen suchen wir nach kosteneffizienteren Alternativen für die dauerhafte Bereitstellung und Verwaltung unserer Anwendung.

## Testing

<img width="702" alt="Testing" src="https://github.com/user-attachments/assets/5c173cec-287d-4f6f-afb1-ba5867ce7fcb">

* CI/CD
  * Jest

### Ci/CD

[CI/CD](https://docs.gitlab.com/ee/ci/) (Continuous Integration/Continuous Deployment) wird verwendet, um automatisierte Tests und Bereitstellungen durchzuführen.

#### Jest

[Jest](https://jestjs.io/) ist ein robustes JavaScript-Testframework, das uns ermöglicht, unseren Code gründlich zu testen, seine Zuverlässigkeit zu gewährleisten und die Fehlerhäufigkeit zu minimieren. Durch den Einsatz von Jest können wir eine umfassende Testsuite implementieren, die verschiedene Szenarien abdeckt und die Gesamtqualität und Stabilität unseres Codebestands verbessert.

## Deployment

<img width="702" alt="Deployment" src="https://github.com/user-attachments/assets/d9791df5-c8c0-4413-bf44-7489e56578aa">

* Expo
  * Die App
* GitLab

### Expo

[Expo](https://expo.dev/) wird für die Bereitstellung unserer Anwendung verwendet. Expo bietet eine Plattform, die den gesamten Entwicklungszyklus von der Erstellung bis zur Bereitstellung von React Native-Anwendungen unterstützt. Es enthält eine Reihe von Tools und Dienstleistungen, die die Entwicklung, das Testen und die Bereitstellung beschleunigen. Mit Expo können wir unsere Anwendung schnell und effizient auf verschiedenen Plattformen veröffentlichen und verwalten.

#### Die App

![App-QRCode](https://github.com/user-attachments/assets/804a93f9-72d3-4895-af63-332e72aeb62c) oder über vollgenden Link: [Expo App](https://expo.dev/preview/update?message=Test%20r%C3%BCckg%C3%A4ngig&updateRuntimeVersion=1.0.0&createdAt=2024-07-15T14%3A18%3A11.464Z&slug=exp&projectId=adbb7f36-abf4-4ddd-97c4-5c81ea770bce&group=1228494c-26ba-4060-bc45-302a2de2256b)

### GitLab

[GitLab](https://gitlab.com/) ist ein Versionskontrollsystem, das wir zur Nachverfolgung und Verwaltung von Änderungen an unserem Quellcode verwenden. In unserem Projekt wird GitLab für die Codebereitstellung genutzt. Es ermöglicht uns, unsere Entwicklungsprozesse effizient zu verwalten, indem es Funktionen für Continuous Integration (CI) und Continuous Deployment (CD) bietet. GitLab unterstützt die automatische Bereitstellung unserer Anwendung, führt Tests durch und integriert Codeänderungen, was eine nahtlose und reibungslose Zusammenarbeit im Team ermöglicht.

## Visualisierung des Tech-Stacks

<img width="2062" alt="Techstack" src="https://github.com/user-attachments/assets/fe1df936-7fc2-4914-bd20-be6023d7d4d6">

# Projekt Planung

## User Storys

US#001: Als Künstler möchte ich mich anmelden.\
US#002: Als Künstler möchte ich ein Event erstellen.\
US#003: Als Künstler möchte ich auf mein Profil zugreifen.\
US#004: Als Künstler möchte ich nach einem Event suchen.\
US#005: Als Künstler möchte ich ein Event ansehen (Detailansicht).\
US#006: Als Künstler möchte ich nach einem andren Künstler suchen.\
...\
\
US#101: Als Gast möchte ich ein Konto erstellen.\
US#102: Als Gast möchte ich nach einer Events suchen.\
US#103: Als Gast möchte ich Eventdetails anzeigen.\
...\
\
US#301: Als Administrator möchte ich eine Events hinzufügen.\
US#302: Als Administrator möchte ich eine Events aktualisieren.\
US#303: Als Administrator möchte ich eine Events löschen.\
US#304: Als Administrator möchte ich eine Events anzeigen.\
US#305: Als Administrator möchte ich Benutzer hinzufügen.\
US#306: Als Administrator möchte ich Benutzer aktualisieren.\
US#307: Als Administrator möchte ich Benutzer löschen.\
US#308: Als Administrator möchte ich Benutzer anzeigen.\
...

# User Flow Diagramm

<img width="4670" alt="Diagramm" src="https://github.com/user-attachments/assets/759cfb3f-2923-45ed-9722-8fc811da8386">


# Mock-ups

Bevor wir mit der Implementierung des Projekts begonnen haben, haben wir mehrere Mock-Ups erstellt, um die zukünftige Gestaltung der App zu visualisieren. Nach sorgfältiger Recherche und Überlegung haben wir uns für ein dunkles Design mit farbigen Akzenten entschieden.

Dieses legt den Fokus auf die vorgestellten Events und die integrierte Karte. Durch die übersichtliche Gestaltung mittels einer Tab-Bar wollten wir ein benutzerfreundliches Erlebnis schaffen, das es den BesucherInnen/NutzerInnen erleichtert, sich durch unsere App zu navigieren und alle notwendigen Informationen über bevorstehende Events in ihrem Umkreis zu erhalten.

Außerdem war es uns wichtig, dass die NutzerInnen der App die Möglichkeit haben, mittels weniger Schritte ein Event zu erstellen.

### Suche-Screen

![Suche](https://github.com/user-attachments/assets/fb4ed86f-6ff3-40e9-b9a3-7608fcc5bcad)

### Event-erstellen-Screen

![Erstellen](https://github.com/user-attachments/assets/34e55f39-2d2f-445f-8f36-1c85a4c8eca6)

### Profil-Screens

![Profil](https://github.com/user-attachments/assets/468c6bae-6dc9-40e5-912f-a5917775c9d5)

### Karten-Screens

![Karte](https://github.com/user-attachments/assets/b2aa9f6e-6300-4f9b-9ab5-1d1473b7875e)

### Event-Screens

![Event](https://github.com/user-attachments/assets/d1149414-6d58-47b1-859b-9907c04735b0)

# Erkenntnisse & Herausforderungen

Im Verlauf des Projekts stießen wir auf verschiedene Herausforderungen, wobei 3 Aspekte für unsere Gruppe besonders schwierig waren. Durch Ausdauer und das Lernen aus diesen Erfahrungen gelang es uns jedoch, diese zu überwinden:

- **Projektmanagement und Team**: Zu Beginn des Projekts hatten wir Schwierigkeiten, eine effiziente Teamdynamik zu entwickeln, da wir es gewohnt waren, individuell oder in kleinen Gruppen zu arbeiten. Diese mangelnde Erfahrung führte anfangs zu Problemen bei der Zeitplanung und Organisation. Mit der Zeit lernten wir jedoch, wie wichtig klare Kommunikation und Rollenverteilung sind. Durch regelmäßige Meetings, das Einführen agiler Methoden wie Sprints und Daily Stand-ups sowie das Delegieren spezifischer Verantwortlichkeiten verbesserten wir unsere Zusammenarbeit erheblich. Am Ende des Projekts waren wir in der Lage, als kohäsives Team von sieben Personen effizient zusammenzuarbeiten und unsere Ziele grade noch so zu erreichen.

- **Firebase/Firestore/Storage/Auth**: Die Integration von Firebase-Diensten stellte unser Team vor einige Herausforderungen. Bei der Authentifizierung hatten wir Schwierigkeiten mit der sicheren und benutzerfreundlichen Einrichtung von Anmelde- und Registrierungsprozessen. Firestore brachte Probleme bei der Datenmodellierung und effizienten Abfrage mit sich, da die NoSQL-Struktur ungewohnt war. Firebase Storage bereitete uns Schwierigkeiten bei der Handhabung großer Mediendateien, insbesondere bei der Optimierung von Upload- und Download-Geschwindigkeiten sowie der Verwaltung von Zugriffsrechten. Diese Herausforderungen führten zu Verzögerungen und erforderten intensive Teamarbeit und kontinuierliches Lernen, um die Dienste erfolgreich zu integrieren und eine stabile Anwendung zu entwickeln.

- **React Native und Expo**: Die Arbeit mit React Native und Expo stellte unser Team vor einige Herausforderungen. Zunächst hatten wir alle nur begrenzte Erfahrung mit React Native, was dazu führte, dass wir uns intensiv in die Dokumentation und die Best Practices einarbeiten mussten. Dies verlangsamte unseren Entwicklungsprozess zu Beginn erheblich. Darüber hinaus stießen wir auf spezifische Probleme mit Expo, insbesondere in Bezug auf die Kompatibilität und die Performance auf verschiedenen Geräten. Einige Funktionen, die in React Native ohne Expo problemlos funktionierten, bereiteten uns in der Expo-Umgebung Schwierigkeiten. Dies erforderte zusätzliche Debugging-Zeit und Anpassungen unseres Codes. Ein weiteres Problem war das Handling von nativen Modulen. Da Expo eine Managed Workflow-Plattform ist, konnten wir nicht ohne weiteres auf alle nativen Module zugreifen, was unsere Flexibilität einschränkte. Wir mussten oft nach Workarounds suchen oder unsere Anforderungen anpassen, um innerhalb der Grenzen von Expo zu bleiben. Diese Herausforderungen führten zu Verzögerungen und erforderten zusätzliche Zeit und Ressourcen, um stabile Lösungen zu entwickeln. Letztendlich haben wir jedoch durch Hartnäckigkeit und Teamarbeit gelernt, diese Probleme zu bewältigen und eine funktionsfähige Anwendung zu erstellen.

Im Allgemeinen war die Umsetzung mit den neuen Frameworks sehr zeitintensiv, womit keiner gerechnet hatte. Erschwert wurde die Arbeit auch dadurch, dass wir uns ausschließlich für Frameworks entschieden haben, mit deren Bedienung wir noch nicht ausreichend vertraut waren. Für zukünftige Projekte haben wir gelernt, dass der Einstieg deutlich einfacher wäre, wenn wir uns besser auf das bereits erlangte Wissen berufen, statt eine breite Palette neuer Dinge auszuprobieren.

# Für die Zukunft

Das Potential dieser App ist unserer Meinung nach grenzenlos. Innerhalb unserer Entwicklungszeit haben wir bereits einige Funktionen in Planung gehabt, die es aus zeitlichen Gründen nicht in die finale Abgabe geschafft haben. Wenn wir an diesem Projekt weiterarbeiten würden, dann wären folgende die ersten Funktionen, die wir implementieren würden:

* Benutzerbewertungen und Kommentare für Events und Artists
* Speicherung von Events für schnellen Zugriff
* Echtzeit-Kommunikation zwischen Fans und Artists
* Nach Genre gefilterte Karte

Zudem ist dieses Projekt noch am Anfang der Entwicklung und in der Zukunft könnten vielseitige weitere Inhalte und Ideen darin umgesetzt werden. Mögliche Ideen:

* Augmented Reality (AR) für Event-Locations
* Benachrichtigungen
* Angabe von Eintrittspreisen von Events und danach gefilterte Karte
* Livestreams und On-Demand-Videos
* Automatische Vorschläge basierend auf bisherigen Musikpräferenzen der Fans
* Crowdfunding und Spendenaktionen

Abschließend lässt sich sagen, dass ein solider Grundstein für die Umsetzung von SoundSpotter als weitverbreitete Musikplattform gelegt wurde. Es liegt nun in unseren Händen, die App weiter zu entwickeln und ihr volles Potenzial auszuschöpfen.