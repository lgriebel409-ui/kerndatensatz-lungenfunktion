## Datensätze inkl. Beschreibungen
//TODO
Das Kerndatensatzmodul **Lungenfunktion** umfasst ein Profil zur Abbildung anamnestischer Parameter (Demografische Daten, Vitalparameter/Körpermaße, arterielle Blutgase und Risikofaktoren) und ein Profil zu Funktionstests (Spirometrie, Bodyplethysmografie, Diffusion im Single Breath-Verfahren und Provokationstestung). Die Struktur des zugrundeliegenden Befunds oder anderen Dokumenten kann entweder in Freitextform oder in strukturierter als auch semistrukturierter Form vorliegen.

Es ist zu beachten, dass das LogicalModel rein auf die Abbildung der Datenelemente und deren Beschreibung in hierachischer Struktur abzielt. Verwendete Datentypen und Kardinalitäten sind nicht als verpflichtend anzusehen. Dies wird abschließend durch die FHIR-Profile festgelegt. Für jedes Element innerhalb des Logical Models existiert ein 1:1 Mapping auf ein Element einer konkreten FHIR Ressource.

{{tree:MII_LM_Lungenfunktion}}
