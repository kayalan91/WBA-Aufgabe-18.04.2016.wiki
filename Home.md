Welcome to the WBA-Aufgabe-18.04.2016 wiki!

1. Was sind nach Webber die hauptsächlichen Charakteristika der Architektur des Web? Verdeutlichen Sie diese auch anhand von Beispielen!**

* Ressourcen die über lose gekoppelte Netze und URIS zugreifbar sind (lose gekoppelte Ressourcen/Netze)
* virtuelle/physikalische Resourcen
  1. mit zugehörigen Repräsentationen /Dateien (html, txt, xml, json,...)
  2. ueber URIs zugreifbar
  3. von Services verwaltet
  4. zur hypermedialen Informationsvermittlung

***

**2. Was unterscheidet eine Architekturstil von einem Standard?**

**?**
* Standard: formal definiertes Vorgehen / Einsatz von Technologien
* Architektur: Zusammenspiel/Anordnung von Anwendungen (Technologien) die ggf Standards befolgen


***

**3. Charakterisieren Sie die Beziehung zwischen einer Ressource und ihren Repräsentationen!**

* Die Entität braucht eine Adresse(URI) (Identifikation von Ressource durch URI)
* Eine Ressource kann mehrere Repräsentationen besitzen

* Repräsentation ist die Manifestierung der Resource ggüber dem Anfrager

***

**4. Was ist mit dem Begriff „Web as a application Platform“ gemeint?**
 
1. Das Web ist mittlerweile nicht nur noch eine reines Informationssystem, sondern ein "Ökosystem" vieler Dienste
* Gründe:
 * Technology Support
 * Scalability and Performance
 * Loose Coupling
 * Business Processes
 * Consistency and Uniformity
 * Simplicity, Architectural Pervasivness, and Reach

2. Das Web entsteht aus der Anwendung einer Menge von akzeptierten, verbreiteten, unterstützten und vernetzbaren Basistechnologien


***

**5. Erklären Sie "Richardson’s maturity model"?**
 
(Seite 18)

* definiert einen Reifegrad für Anwendungen
* anhand Protokollunterstützung (zur Nutzerzielerreichung) in versch Schichten [URI > HTTP > Hypermedia] der Anwendung 
* Reifegrade / Maturity Levels:
  0. 1 uri & 1 http Methode, 1 Resource, 
   * uri/methode > xml in http.data payload
  1. n uris & 1 http Methode, Verben&parameter zur ressourcen eingrenzung
  2. n uris & n Ressourcen, n Verben, CRUD UNterstützung
  3. l2 + contextsensitive URIs (Hypermedia) in Ressourcen

***

**6. Warum ist es wichtig dass Anwendungen die beabsichtigte Semantik von http Verben befolgen?**

***

**7. Was versteht man unter "URI tunneling"?**

(?)
* Informationstransfer durch integraton/encodierung als Argumente in URI
* Serverseitig Fall-/Argument-abhängige Ausführung von code


***

**8. Warum klassifiziert man "POX applications" als "level 0" und "URI-Tunneling applications" als "level 1"?**

Weil POX dem Nutzer keine/kaum Ausdrucksmöglichkeiten seiner Ziele ermöglicht


***

**9. wie kann das Konzept der "http status codes" adäquat in REST Anwendungen eingesetzt werden?**

***

**10. Analysieren Sie einen existierenden Web Service. Stellen Sie den Zweck des Web Service, die primären  Ressourcen und die OPerationen auf den Ressourcen dar! Diskutieren Sie inwieweit der Service den REST Prinzipien genügt! Existierende Web Services sind z.B.:**

* Amazon Service "S3" 
* ATOM Pub API
* Open Street Map API 


***

Quelle: [REST in Practise - Buch](https://books.google.de/books?hl=de&lr=&id=5CjJcil4UfMC&oi=fnd&pg=PR9&dq=Webber+REST+in+Practice+-+Hypermedia+and+Systems+Architecture.+O%27Reilly+download&ots=SRLMfPDHI7&sig=bIQ42LZ4fFp0140BUAhhvT1Wn3o#v=onepage&q&f=false)