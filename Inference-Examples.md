## Model Details

* requested features: dependency, frequency, length, levenshtein
* effective batch size: 64 (batch size = 16 and update frequency = 4)
* number of epochs: 90
* learning rate: 0.00001

Evaluation results on test split:
* BLEU: 63.813
* Sari: 62.895
* Fkgl: 5.658
* Bertscore F1: 0.65

## Example Dataset

The sentence in the small test data set from which the examples are taken was created by selecting 10 very recent (August 2022) news articles from www.zeit.de and www.spiegel.de to avoid the possibility that the articles could be part of the training data. 

## Example Sentences

**Length = 0.95, frequency = 0.75 and levenshtein = 0.75**

|Source Sentence | Generated Sentence |
| --- | --- |
| "Aber trotzdem kann das Sinn machen." | Aber das kann trotzdem Sinn machen." | 
| Er wies auch darauf hin, dass die Gasspeicher in Deutschland derzeit besser gefüllt seien als in früheren Jahren. | Er wies auch darauf hin, dass die deutschen Speicher derzeit besser gefüllt sind als in den vergangenen Jahren. |
| Bundesarbeitsminister Hubertus Heil (SPD) lehnt eine weitere Anhebung ab. | Der deutsche Minister Hubertus Heil (SPD) lehnt den weiteren Vorschlag ab. |
| Dort soll er inspiziert werden. | Dort soll er untersucht werden. | 
| Innerhalb weniger Stunden seien mehr als 200.000 Tickets vorbestellt worden. | Es wurden innerhalb weniger Stunden mehr als 200.000 Tickets angeboten. | 
| Derzeit können Firmen die Kosten für Firmenwagen steuerlich absetzen. | Die Kosten für Firmenwagen können Unternehmen steuerlich absetzen. |

**Length = 0.95, frequency = 0.75 and levenshtein = 0.3**

|Source Sentence | Generated Sentence |
| --- | --- |
| Scholz verwies auf unterschiedliche Fortschritte beim Ausbau der erneuerbaren Energien in den Bundesländern. | Es gibt verschiedene Fortschritte beim Ausbau erneuerbarer Energien in den einzelnen Bundesländern. | 
| Derzeit können Firmen die Kosten für Firmenwagen steuerlich absetzen. | Aktuell können Unternehmen die Kosten für Fahrzeuge steuerlich absetzen. | 
| Das kündigte SPD-Gesundheitsminister Karl Lauterbach am Mittwoch an. | Das gab Gesundheitsminister Karl Lauterbach am Mittwoch bekannt. | 
| Damit stieß er auf Kritik. | Damit kam er zu Kritik. | 


**Length = 0.55, frequency = 0.75 and levenshtein = 0.75**

|Source Sentence | Generated Sentence |
| --- | --- |
| Sie sei leichter umzusetzen als eine allgemeine Einführung der Rente mit 70. | Sie sei leichter umzusetzen als eine Rente mit 70. |
| Das 9-Euro-Ticket dürfe nicht einfach im September ohne Anschlusslösung auslaufen, forderte sie. | Das 9-Euro-Ticket darf nicht einfach im September auslaufen. |
| Das 9-Euro-Ticket ist laut Dröge ein Erfolg. | 9-Euro ist ein Erfolg.|
| Es könne Sinn machen, AKW länger laufen zu lassen als geplant, sagt der Kanzler. | Es kann AKW länger als geplant, sagt der Kanzler. | 
| Insbesondere in Bayern sei der Ausbau von Windenergie langsam vorangegangen. | In Bayern ist der Ausbau von Windenergie. | 

**Length = 1.30, frequency = 1.25 and levenshtein = 0.75**

|Source Sentence | Generated Sentence |
| --- | --- |
| "Aber trotzdem kann das Sinn machen." | "Nichtsdestotrotz kann das Sinn auch machen." | 
| "Wir werden länger und mehr arbeiten müssen." | "Wir müssen länger arbeiten und wir werden mehr arbeiten." |
| Für die Beschäftigten ist die Nutzung der Pkw damit fast kostenlos. | Für die Arbeitnehmerinnen und Arbeitnehmer ist die Nutzung der Pkw nahezu kostenlos. |
| Bald jedoch sollen Hunderte Hilfskräfte aus dem Ausland die Situation lindern. | Bald sollen Hunderte von Hilfskräften aus dem Ausland die Lage lindern, um die Situation zu lindern. | 
| Auf dem eigenen Gelände hätte die Werft »die gesamte Ausrüstung und alle Mitarbeiter, die daran arbeiten. | Auf dem eigenen Gelände hätte die Werft mauer alle Mitarbeiterinnen und Mitarbeiter und Mitarbeiterinnen und Mitarbeiter, die daran arbeiten. |


**Length = 1, frequency = 1 and levenshtein = 1**
|Source Sentence | Generated Sentence |
| --- | --- |
| Der Mittelteil der Brücke kann auf etwa 40 Meter hochgefahren werden – doch das war zu niedrig für Bezos' Megajacht. | Der Mittelteil der Brücke kann auf etwa 40 Meter hochgefahren werden. Das war für Bezos' Megajacht jedoch zu niedrig. | 
| Kommt es zu keiner Einigung, drohen weitere Streiks. | Kommt es zu keiner Einigung, drohen weitere Streiks. |
| Das kündigte SPD-Gesundheitsminister Karl Lauterbach am Mittwoch an. | Das kündigte Gesundheitsminister Karl Lauterbach am vergangenen Mittwoch an. |
| Strom wird teilweise in eigenen Anlagen erzeugt. | Strom wird in eigenen Anlagen teilweise erzeugt. |
| Es könne Sinn machen, AKW länger laufen zu lassen als geplant, sagt der Kanzler. | Es ist möglich, dass Sinn macht, AKW länger als geplant zu lassen, sagt der Kanzler.
In Mülheim an der Ruhr besichtigte er die Nord-Stream-1-Turbine, die von Kanada gewartete. |

