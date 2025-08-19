## Beschreibung von Szenarien für die Anwendung der Module
//TODO
<!-- In diesem Abschnitt werden spezifische Anwendungsfälle und Beispiele für das Modul Lungenfunktion beschrieben.  -->


Konkrete Beispiele:

**Klinische Forschung zu Atemwegserkrankungen (z.B. COPD, Asthma):**

Eine multizentrische Studie untersucht den Zusammenhang zwischen Luftverschmutzung und Lungenfunktion bei COPD-Patienten. Lungenfunktionsdaten wie FEV1, FVC werden mit dem FHIR-Kerndatensatzmodul Lungenfunktion dokumentiert. 
Forscher aus verschiedenen Einrichtungen können die Daten standardisiert erfassen und austauschen. 

**Telemedizinische Betreuung von Patienten mit chronischen Lungenerkrankungen:**

Ziel: Überwachung und Verlaufskontrolle außerhalb der Klinik. 

Beispiel: Ein Patient misst zu Hause regelmäßig seine Lungenfunktion (z.B. mittels Bluetooth-Spirometer). 
Die Werte (z.B. FEV1, FVC) werden automatisch als FHIR-Observationen an die Klinik gesendet. 
Mediziner_Innen überwachen den Verlauf und können frühzeitig intervenieren und Exazerbationen verhindern. 

**Unterstützung von Clinical Decision Support Systemen (CDSS)**

Ziel: Automatische Risikoerkennung oder Therapieanpassung. 

Beispiel: Ein CDSS wertet aktuelle und frühere FEV1-Messwerte eines Patienten_In aus. 
Wird ein kritischer Abfall erkannt, erhält der behandelnde Arzt_In eine Warnmeldung. Grundlage sind standardisierte Lungenfunktionsdaten aus dem KDS-Modul Lungenfunktion. 

**Integration von Lungenfunktionsdaten in die elektronische Patientenakte (ePA)**

Zur langfristigen Nachverfolgbarkeit von Lungenparametern für die Versorgung: Ein Pneumologe_In dokumentiert die Lungenfunktionswerte eines Patienten_In in der Klinik. 
Die Daten werden im FHIR-Format abgelegt und können vom Hausarzt in der ePA eingesehen werden, wodurch eine durchgängige medizinische Dokumentation entsteht. 
