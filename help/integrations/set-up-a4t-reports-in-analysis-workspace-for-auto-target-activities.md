---
title: Einrichten von A4T-Berichten in [!DNL Analysis Workspace] für [!DNL Auto-Target] Aktivitäten
description: Wie konfiguriere ich A4T-Berichte in [!DNL Analysis Workspace], damit beim Ausführen von [!UICONTROL Aktivitäten für automatisches Targeting] die erwarteten Ergebnisse erzielt werden?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
role: User
level: Intermediate
topic: Personalization, Integrations
feature: Analytics for Target (A4T), Auto-Target, Integrations
doc-type: tutorial
thumbnail:
kt:
exl-id: 58006a25-851e-43c8-b103-f143f72ee58d
TQID: 'https://experienceleague.adobe.com/9UgPPqvQiI3LcX1Lhv1yxlM0BnQf6176cTB3bbPd1YE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: d11449f8685d14c2bbd1e70f80711d4edab9d3a1
workflow-type: tm+mt
source-wordcount: '2720'
ht-degree: 1%
---
# Einrichten von A4T-Berichten in [!DNL Analysis Workspace] für [!DNL Auto-Target] Aktivitäten

>[!IMPORTANT]
>
>Für [!UICONTROL Aktivitäten mit automatischem Targeting] müssen Sie die Berichte in [!DNL Analytics Workspace] überprüfen und manuell ein A4T-Bedienfeld erstellen.

Die [!UICONTROL Analytics for Target] (A4T)-Integration für [!DNL Auto-Target]-Aktivitäten verwendet die Algorithmen des maschinellen Lernens (ML) der [!DNL Adobe Target]-Gruppe, um das beste Erlebnis für jeden Besucher basierend auf seinem Profil, Verhalten und Kontext auszuwählen, wobei gleichzeitig eine [!DNL Adobe Analytics]-Zielmetrik verwendet wird.

Obwohl in [!DNL Adobe Analytics] [!DNL Analysis Workspace] umfangreiche Analysefunktionen verfügbar sind, sind aufgrund von Unterschieden zwischen Experimentieraktivitäten (manueller [!UICONTROL A/B-Test] und [!UICONTROL Automatische Zuordnung]) und Personalisierungsaktivitäten (automatisches Targeting) einige Änderungen am standardmäßigen Bedienfeld **[!UICONTROL Analytics for Target]** erforderlich, um [!DNL Auto-Target] Aktivitäten korrekt zu interpretieren.

Dieses Tutorial führt Sie durch die empfohlenen Änderungen zur Analyse von [!UICONTROL Aktivitäten mit automatischem Targeting] in [!DNL Analysis Workspace], die auf den folgenden Schlüsselkonzepten basieren:

* Mit der Dimension **[!UICONTROL Kontrolle vs. Zielgruppe]** kann zwischen [!UICONTROL Kontrollerlebnissen] und Erlebnissen unterschieden werden, die vom ML-Algorithmus der [!UICONTROL automatischen Targeting]-Ensemble bereitgestellt werden.
* Besuche sollten bei der Anzeige von Leistungsaufschlüsselungen auf Erlebnisebene als Normalisierungsmetrik verwendet werden. Darüber hinaus kann die standardmäßige Zählmethodik von [Adobe Analytics Besuche einschließen, bei denen der/die Benutzende keinen Aktivitätsinhalt sieht](https://experienceleague.adobe.com/docs/target/using/integrate/a4t/a4t-faq/a4t-faq-viewing-reports.html?lang=de#metrics){target=_blank}. Dieses Standardverhalten kann jedoch mithilfe eines Segments mit geeignetem Umfang geändert werden (Details unten).
* Die Attribution auf Besuchs-Lookback-Ebene, die im vorgeschriebenen Attributionsmodell auch als „Besuchs-Lookback-Fenster“ bezeichnet wird, wird von den [!DNL Adobe Target] ML-Modellen während ihrer Trainingsphasen verwendet. Für die Aufschlüsselung der Zielmetrik sollte dasselbe (nicht standardmäßige) Attributionsmodell verwendet werden.

## Erstellen des Bedienfelds „A4T“ für [!UICONTROL Automatisches Targeting]&quot; in [!DNL Analysis Workspace]

Um einen Bericht von A4T für [!UICONTROL Automatisches Targeting] zu erstellen, beginnen Sie entweder mit dem Bedienfeld **[!UICONTROL Analytics for Target]** in [!DNL Analysis Workspace], wie unten gezeigt, oder beginnen Sie mit einer Freiformtabelle. Nehmen Sie dann die folgenden Auswahlen vor:

1. **[!UICONTROL Erlebnis steuern]**: Sie können ein beliebiges Erlebnis auswählen. Diese Auswahl wird jedoch später überschrieben. Beachten Sie, dass das Kontrollerlebnis bei [!UICONTROL Aktivitäten mit automatischem Targeting] wirklich eine Kontrollstrategie ist, die entweder a) in zufälliger Abfolge unter allen Erlebnissen bereitstellt oder b) ein einzelnes Erlebnis bereitstellt (diese Auswahl wird bei der Erstellung der Aktivität in [!DNL Adobe Target] getroffen). Selbst wenn Sie sich für Auswahl (b) entschieden haben, hat Ihre Aktivität vom Typ [!UICONTROL Automatisches Targeting] ein bestimmtes Erlebnis als Kontrolle ausgewiesen. Sie sollten dennoch den in diesem Tutorial beschriebenen Ansatz zur Analyse von A4T für [!UICONTROL automatische Targeting]-Aktivitäten befolgen.
2. **[!UICONTROL Normalisierungsmetrik]**: Select [!UICONTROL Besuche].
3. **[!UICONTROL Erfolgsmetriken]**: Sie können zwar beliebige Metriken auswählen, über die Sie Berichte erstellen möchten, Sie sollten jedoch im Allgemeinen Berichte zu derselben Metrik anzeigen, die bei der Erstellung von Aktivitäten in [!DNL Target] zur Optimierung ausgewählt wurde.

   Bedienfeld-Setup von ![[!UICONTROL Analytics for Target] für [!UICONTROL automatische Targeting]-Aktivitäten.](assets/Figure1.png)

   *Abbildung 1: Bedienfeld-Einrichtung von [!UICONTROL Analytics for Target] für [!UICONTROL automatische Targeting]-Aktivitäten.*

>[!TIP]
>
>Um Ihr Bedienfeld [!UICONTROL Analytics for Target] für [!UICONTROL automatische Targeting]-Aktivitäten einzurichten, wählen Sie ein Kontrollerlebnis, [!UICONTROL Besuche] als Normalisierungsmetrik und dieselbe Zielmetrik aus, die bei der Erstellung der [!DNL Target]-Aktivität für die Optimierung ausgewählt wurde.

## Verwenden des [!UICONTROL Steuerelements im Vergleich zuZielgruppendimension &#x200B;] zum Vergleichen des ML-Modells des [!DNL Target]-Ensembles mit dem Steuerelement

Das standardmäßige A4T-Bedienfeld wurde für die klassischen (manuellen) [!UICONTROL A/B-Test]- oder [!UICONTROL automatischen Zuordnungs]-Aktivitäten entwickelt, bei denen das Ziel darin besteht, die Leistung einzelner Erlebnisse mit der Kontrollerlebnis zu vergleichen. In [!UICONTROL Aktivitäten mit automatischem Targeting] sollte der erste Reihenfolgenvergleich jedoch zwischen der *Kontrollstrategie* und der *Zielstrategie* erfolgen. Mit anderen Worten, die Bestimmung der Steigerung der Gesamtleistung des ML-Modells des [!UICONTROL Ensembles mit automatischem Targeting] im Vergleich zur Kontrollstrategie.

Verwenden Sie für diesen Vergleich die Dimension **[!UICONTROL Kontrolle vs. Zielgruppe (Analytics for Target)]**. Drag-and-Drop, um die Dimension **[!UICONTROL Target-Erlebnisse]** im standardmäßigen A4T-Bericht zu ersetzen.

Beachten Sie, dass durch diese Ersetzung die standardmäßigen [!UICONTROL Anstiegs- und Konfidenzberechnungen] im A4T-Bedienfeld ungültig werden. Um Verwirrung zu vermeiden, können Sie diese Metriken aus dem Standardbedienfeld entfernen und so den folgenden Bericht beibehalten:

Bedienfeld ![[!UICONTROL Erlebnisse nach Aktivitätskonversionen] in [!DNL Analysis Workspace]](assets/Figure2.png)

*Abbildung 2: Der empfohlene Baseline-Bericht für [!DNL Auto-Target] Aktivitäten. Dieser Bericht wurde konfiguriert, um den Zieldatenverkehr (bereitgestellt vom ML-Modell des Ensembles) mit dem Kontrolldatenverkehr zu vergleichen.*

>[!NOTE]
>
>Derzeit sind [!UICONTROL Steigerung und Konfidenz]-Zahlen für [!UICONTROL Kontroll- vs. Zielgruppendimensionen] für A4T-Berichte für [!UICONTROL Automatisches Targeting] nicht verfügbar. Bis zum Hinzufügen der Unterstützung können [!UICONTROL Steigerung und Konfidenz] manuell berechnet werden, indem der [Konfidenzrechner](https://experienceleague.adobe.com/docs/target/assets/complete_confidence_calculator.xlsx) heruntergeladen wird.

## Aufschlüsselungen von Metriken auf Erlebnisebene hinzufügen

Um weitere Informationen zur Leistung des Ensemble-ML-Modells zu erhalten, können Sie Aufschlüsselungen des **[!UICONTROL Steuerelements im Vergleich zur Zieldimension]** auf Erlebnisebene untersuchen. Ziehen Sie in [!DNL Analysis Workspace] die Dimension **[!UICONTROL Target-Erlebnisse]** auf Ihren Bericht und schlüsseln Sie dann die einzelnen Kontroll- und Zieldimensionen getrennt auf.

Bedienfeld ![[!UICONTROL Erlebnisse nach Aktivitätskonversionen] in [!DNL Analysis Workspace]](assets/Figure3.png)

*Abbildung 3: Aufschlüsselung der Zieldimension nach Zielerlebnissen*

Ein Beispiel für den resultierenden Bericht finden Sie hier.

Bedienfeld ![[!UICONTROL Erlebnisse nach Aktivitätskonversionen] in [!DNL Analysis Workspace]](assets/Figure4.png)

*Abbildung 4: Ein standardmäßiger [!UICONTROL automatischer Targeting]-Bericht mit Aufschlüsselungen auf Erlebnisebene. Beachten Sie, dass Ihre Zielmetrik möglicherweise anders ist und Ihre Kontrollstrategie möglicherweise über ein einziges Erlebnis verfügt.*

>[!TIP]
>
>Klicken Sie in [!DNL Analysis Workspace] auf das Zahnradsymbol, um die Prozentsätze in der Spalte [!UICONTROL Konversionsrate] auszublenden, damit der Fokus weiterhin auf den Erlebnis-Konversionsraten liegt. Die Konversionsraten werden dann als Dezimalzahlen formatiert, interpretieren sie jedoch entsprechend als Prozentzahlen.

## Warum &quot;[!UICONTROL Besuche]&quot; die richtige Normalisierungsmetrik für [!UICONTROL automatische Targeting]-Aktivitäten ist

Wählen Sie bei der Analyse einer [!UICONTROL automatischen Targeting]-Aktivität immer [!UICONTROL Besuche] als Standard-Normalisierungsmetrik aus. Durch die [!UICONTROL automatische Targeting]-Personalisierung wird ein Erlebnis für einen Besucher einmal pro Besuch ausgewählt (formell einmal pro [!DNL Target]-Sitzung). Das bedeutet, dass sich das einem Besucher angezeigte Erlebnis bei jedem einzelnen Besuch ändern kann. Wenn Sie also [!UICONTROL Unique Visitors] als Normalisierungsmetrik verwenden, würde die Tatsache, dass einem einzelnen Benutzer möglicherweise mehrere Erlebnisse (über verschiedene Besuche hinweg) angezeigt werden, zu verwirrenden Konversionsraten führen.

Ein einfaches Beispiel veranschaulicht dies: Stellen Sie sich ein Szenario vor, in dem zwei Besucher eine Kampagne mit nur zwei Erlebnissen betreten. Der erste Besucher besucht zweimal. Sie werden Erlebnis A beim ersten Besuch zugewiesen, aber Erlebnis B beim zweiten Besuch (aufgrund der Änderung des Profilstatus bei diesem zweiten Besuch). Nach dem zweiten Besuch konvertiert der Besucher, indem er eine Bestellung aufgibt. Die Konversion wird dem zuletzt angezeigten Erlebnis (Erlebnis B) zugeordnet. Der zweite Besucher besucht ebenfalls zweimal und erhält beide Male Erlebnis B, konvertiert jedoch nie.

Vergleichen wir Berichte auf Besucher- und Besuchsebene:

| Erlebnis | Unique Visitors | Besuche | Konversionen | Besucherbereinigte Konversionsrate | Besuchsbereinigte Konversionsrate |
| --- | --- | --- | --- | --- | --- |
| A | 1 | 1 | - | 0% | 0% |
| B | 2 | 3 | 1 | 50% | 33.3% |
| Gesamt | 2 | 4 | 1 | 50% | 25 % |

*Tabelle 1: Beispiel für den Vergleich von Besuchernormalisierten und Besuchsnormalisierten Berichten für ein Szenario, in dem Entscheidungen an einem Besuch haften bleiben (und nicht an einem Besucher, wie bei regelmäßigen A/B-Tests). Besuchernormalisierte Metriken sind in diesem Szenario verwirrend.*

Wie die Tabelle zeigt, gibt es eine eindeutige Inkongruenz bei den Zahlen auf Besucherebene. Obwohl es insgesamt zwei Unique Visitors gibt, ist dies nicht die Summe der Unique Visitors pro Erlebnis. Obwohl die Konversionsrate auf Besucherebene nicht unbedingt falsch ist, ist es wohl viel sinnvoller, wenn man individuelle Erlebnisse vergleicht. Formal ist die Einheit der Analyse („Besuche„) dieselbe wie die Einheit der Entscheidungssicherheit, was bedeutet, dass Aufschlüsselungen von Metriken auf Erlebnisebene hinzugefügt und verglichen werden können.

## Filtern nach tatsächlichen Besuchen der Aktivität

Die Standardzählungsmethode [!DNL Adobe Analytics] für Besuche auf einer [!DNL Target]-Aktivität kann Besuche enthalten, bei denen der Benutzer nicht mit der [!DNL Target]-Aktivität interagiert hat. Das liegt daran, wie [!DNL Target] Aktivitätszuweisungen im Besucherkontext [!DNL Analytics] beibehalten werden. Daher kann es vorkommen, dass die Anzahl der Besuche auf der Aktivität [!DNL Target] überhöht ist, was zu niedrigeren Konversionsraten führt.

Wenn Sie lieber Berichte über Besuche erstellen möchten, bei denen der Benutzer tatsächlich mit der [!UICONTROL automatischen Targeting]-Aktivität interagiert hat (entweder über den Eintritt in die Aktivität, ein Anzeige- oder Besuchsereignis oder eine Konversion), haben Sie folgende Möglichkeiten:

1. Erstellen Sie ein bestimmtes Segment, das Treffer aus der betreffenden [!DNL Target]-Aktivität enthält, und dann
1. Filtern Sie die Metrik [!UICONTROL Besuche] mithilfe dieses Segments.

**So erstellen Sie das Segment:**

1. Select die Option **[!UICONTROL Komponenten > Segment erstellen]** in der Symbolleiste [!DNL Analysis Workspace].
2. Geben Sie einen **[!UICONTROL Titel]** für Ihr Segment an. Im folgenden Beispiel heißt das Segment [!DNL "Hit with specific Auto-Target activity"].
3. Ziehen Sie die Dimension **[!UICONTROL Target-Aktivitäten]** in den Abschnitt **[!UICONTROL Definition]** des Segments.
4. Verwenden Sie den Operator **[!UICONTROL ist gleich]**.
5. Suchen Sie nach Ihrer spezifischen [!DNL Target]-Aktivität.
6. Klicken Sie auf das Zahnradsymbol und wählen Sie dann **[!UICONTROL Attributionsmodell > Instanz]** wie in der folgenden Abbildung dargestellt.
7. Klicken Sie auf **[!UICONTROL Speichern]**.

![Segment in [!DNL Analysis Workspace]](assets/Figure5.png)

*Abbildung 5: Verwenden Sie ein Segment wie das hier dargestellte, um die Metrik [!UICONTROL Besuche] in Ihrem A4T nach [!UICONTROL Bericht zum automatischen Targeting] zu filtern*

Nachdem das Segment erstellt wurde, verwenden Sie es zum Filtern der Metrik [!UICONTROL Besuche], sodass die Metrik [!UICONTROL Besuche] nur Besuche umfasst, bei denen der Benutzer mit der Aktivität [!DNL Target] interagiert hat.

**So filtern Sie [!UICONTROL Besuche] mithilfe dieses Segments:**

1. Ziehen Sie das neu erstellte Segment aus der Komponenten-Symbolleiste und bewegen Sie den Mauszeiger über die Basis der Metrikbeschriftung **[!UICONTROL Besuche]**, bis eine blaue Eingabeaufforderung **[!UICONTROL Filtern nach]** angezeigt wird.
2. Segment freigeben. Der Filter wird auf diese Metrik angewendet.

Das letzte Bedienfeld wird wie folgt angezeigt:

Bedienfeld ![[!UICONTROL Erlebnisse nach Aktivitätskonversionen] in [!DNL Analysis Workspace]](assets/Figure6.png)

*Abbildung 6: Bedienfeld „Reporting“ mit dem Segment „Treffer mit spezifischer automatischer Targeting-Aktivität“, das auf die Metrik [!UICONTROL Besuche] angewendet wurde. Dieses Segment stellt sicher, dass nur Besuche im Bericht enthalten sind, bei denen ein Benutzer tatsächlich mit der betreffenden [!DNL Target]-Aktivität interagiert hat.*

## Stellen Sie sicher, dass Zielmetrik und Attribution an Ihrem Optimierungskriterium ausgerichtet sind

Durch die A4T-Integration kann das [!UICONTROL automatische Targeting]-ML-Modell *trainiert* werden, wobei dieselben Konversionsereignisdaten verwendet werden, die [!DNL Adobe Analytics] zum *Generieren von Leistungsberichten* verwendet. Es gibt jedoch bestimmte Annahmen, die bei der Interpretation dieser Daten beim Trainieren der ML-Modelle verwendet werden müssen, die sich von den Standardannahmen unterscheiden, die während der Reporting-Phase in [!DNL Adobe Analytics] gemacht wurden.

Insbesondere verwenden die [!DNL Adobe Target] ML-Modelle ein Attributionsmodell für Besuche. Das heißt, die ML-Modelle gehen davon aus, dass eine Konversion beim selben Besuch als Inhaltsanzeige für die Aktivität erfolgen muss, damit die Konversion der Entscheidung des ML-Modells „zugeordnet“ werden kann. Dies ist erforderlich für [!DNL Target], um ein rechtzeitiges Training der Modelle zu gewährleisten. [!DNL Target] kann nicht bis zu 30 Tage auf eine Konversion (das standardmäßige Attributionsfenster für Berichte in [!DNL Adobe Analytics]) warten, bevor er sie in die Trainings-Daten für seine Modelle aufnimmt.

Daher kann der Unterschied zwischen der von den [!DNL Target] Modellen (während des Trainings) verwendeten Attribution und der bei der Datenabfrage (während der Berichterstellung) verwendeten Standard-Attribution zu Diskrepanzen führen. Es kann sogar den Anschein haben, dass die ML-Modelle schlecht abschneiden, obwohl das eigentliche Problem in der Attribution liegt.

>[!TIP]
>
>Wenn die ML-Modelle für eine Metrik optimieren, die anders zugeordnet ist als die Metriken, die Sie in einem Bericht anzeigen, funktionieren die Modelle möglicherweise nicht wie erwartet. Um dies zu vermeiden, stellen Sie sicher, dass die Zielmetriken in Ihrem Bericht dieselbe Metrikdefinition und Attribution verwenden, die von den [!DNL Target] ML-Modellen verwendet wird.

Die genaue Metrikdefinition und die Attributionseinstellungen hängen von dem [Optimierungskriterium](https://experienceleague.adobe.com/docs/target/using/integrate/a4t/a4t-at-aa.html?lang=de#supported){target=_blank} ab, das Sie bei der Erstellung der Aktivität angegeben haben.

### Zieldefinierte Konversionen oder [!DNL Analytics] Metriken mit *Kennzahlwert pro Besuch maximieren*

Wenn es sich bei der Metrik um eine [!DNL Target]-Konversion oder um eine [!DNL Analytics]-Metrik mit **Maximieren des Metrikwerts pro Besuch** handelt, ermöglicht die Definition der Zielmetrik, dass im selben Besuch mehrere Konversionsereignisse auftreten.

Gehen Sie wie folgt vor, um Zielmetriken anzuzeigen, die dieselbe Attributionsmethode wie die [!DNL Target] ML-Modelle verwenden:

1. Bewegen Sie den Mauszeiger über das Zahnradsymbol der Zielmetrik:

   ![gearicon.png](assets/gearicon.png)

1. Scrollen Sie im angezeigten Menü zu **[!UICONTROL Dateneinstellungen]**.
1. Select **[!UICONTROL Nicht-standardmäßiges Attributionsmodell verwenden]** (falls noch nicht ausgewählt).

   ![non-defaultattributionmodel.png](assets/non-defaultattributionmodel.png)

1. Klicken Sie auf **[!UICONTROL Bearbeiten]**.
1. Select **[!UICONTROL Modell]**: **[!UICONTROL Teilnahme]** und **[!UICONTROL Lookback-Fenster]**: **[!UICONTROL Besuch]**.

   ![ParticipationbyVisit.png](assets/ParticipationbyVisit.png)

1. Klicken Sie auf **[!UICONTROL Anwenden]**.

Mit diesen Schritten wird sichergestellt, dass Ihr Bericht die Zielmetrik der Anzeige des Erlebnisses zuordnet, wenn das Zielmetrikereignis *zu irgendeinem Zeitpunkt* („Teilnahme„) bei demselben Besuch stattgefunden hat, bei dem ein Erlebnis gezeigt wurde.

### [!DNL Analytics] Metriken mit *Konversionsraten eindeutiger Besuche*

**Besuch mit positivem Metriksegment definieren**

Im Szenario, in dem Sie *Konversionsrate für eindeutige Besuche maximieren* als Optimierungskriterium ausgewählt haben, ist die korrekte Definition der Konversionsrate der Anteil der Besuche, in denen der Metrikwert positiv ist. Dies kann erreicht werden, indem ein Segment erstellt wird, das nach Besuchen mit einem positiven Wert der Metrik filtert, und dann die Besuchsmetrik gefiltert wird.

1. Wählen Sie wie zuvor in der Symbolleiste [!DNL Analysis Workspace] die Option **[!UICONTROL Komponenten > Segment erstellen]** aus.
2. Geben Sie einen **[!UICONTROL Titel]** für Ihr Segment an.

   Im folgenden Beispiel heißt das Segment [!DNL "Visits with an order"].

3. Ziehen Sie die in Ihrem Optimierungsziel verwendete Basismetrik in das Segment.

   Im folgenden Beispiel verwenden wir die Metrik **Bestellungen**, sodass die Konversionsrate den Anteil der Besuche misst, bei denen eine Bestellung aufgezeichnet wird.

4. Wählen Sie oben links im Segmentdefinitions-Container **[!UICONTROL Einschließen]** **Besuch**.
5. Verwenden Sie den Operator **[!UICONTROL ist größer als]** und setzen Sie den Wert auf 0.

   Wenn Sie den Wert auf 0 setzen, umfasst dieses Segment Besuche, bei denen die Bestellmetrik positiv ist.

6. Klicken Sie auf **[!UICONTROL Speichern]**.

![Figure7.png](assets/Figure7.png)

*Abbildung 7: Die Segmentdefinition, die nach Besuchen mit positiver Reihenfolge filtert. Abhängig von der Optimierungsmetrik Ihrer Aktivität müssen Sie Bestellungen durch eine geeignete Metrik ersetzen*

**Auf die Besuche in der nach Aktivität gefilterten Metrik anwenden**

Dieses Segment kann jetzt verwendet werden, um nach Besuchen mit einer positiven Anzahl von Bestellungen zu filtern, und wenn bei der Aktivität [!DNL Auto-Target] ein Treffer aufgetreten ist. Das Verfahren zum Filtern einer Metrik ähnelt dem vorherigen. Nach dem Anwenden des neuen Segments auf die bereits gefilterte Besuchsmetrik sollte das Berichtfenster wie in Abbildung 8 aussehen

![Figure8.png](assets/Figure8.png)

*Abbildung 8: Das Bedienfeld „Bericht“ mit der richtigen Konversionsmetrik „Unique Visits“: Die Anzahl der Besuche, bei denen ein Treffer aus der Aktivität aufgezeichnet wurde und bei denen die Konversionsmetrik (Bestellungen in diesem Beispiel) ungleich null war.*

## Letzter Schritt: Erstellen Sie eine Konversionsrate, die die obige Magie erfasst

Mit den Änderungen an den [!UICONTROL Besuchs-] und Zielmetriken in den vorherigen Abschnitten sollten Sie Ihre standardmäßige A4T-Version für das Reporting-Panel [!DNL Auto-Target] endgültig ändern, indem Sie Konversionsraten erstellen, die das richtige Verhältnis aufweisen - das der korrigierten Zielmetrik - und zu einer entsprechend gefilterten „Besuchs“-Metrik führen.

Erstellen Sie dazu eine [!UICONTROL berechnete Metrik] mithilfe der folgenden Schritte:

1. Select die Option **[!UICONTROL Komponenten > Metrik erstellen]** in der Symbolleiste [!DNL Analysis Workspace].
1. Geben Sie einen **[!UICONTROL Titel]** für Ihre Metrik an. Beispiel: „Besuchskorrigierte Konversionsrate für Aktivität XXX“.
1. Select **[!UICONTROL Format]** = Prozent und **[!UICONTROL Dezimalstellen]** = 2.
1. Ziehen Sie die entsprechende Zielmetrik für Ihre Aktivität (z. B. [!UICONTROL Aktivitätskonversionen]) in die Definition und passen Sie das Attributionsmodell wie zuvor beschrieben mit dem Zahnradsymbol für diese Zielmetrik an (Teilnahme|Besuch).
1. Select **[!UICONTROL Hinzufügen > Container]** oben rechts im Abschnitt **[!UICONTROL Definition]**.
1. Select : Der Operator „Division (÷)“ zwischen den beiden Containern.
1. Ziehen Sie das zuvor erstellte Segment mit dem Namen „Treffer mit spezifischer [!UICONTROL automatischer Targeting]-Aktivität“ in dieses Tutorial für diese spezifische [!DNL Auto-Target]-Aktivität.
1. Ziehen Sie die Metrik **[!UICONTROL Besuche]** in den Segment-Container.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

>[!TIP]
>
> Sie können diese Metrik auch mithilfe der [Funktion für schnelle berechnete Metriken](https://experienceleague.adobe.com/docs/analytics-learn/tutorials/components/calculated-metrics/quick-calculated-metrics-in-analysis-workspace.html?lang=de) erstellen.

Die vollständige Definition der berechneten Metrik wird hier angezeigt.

![Figure9.png](assets/Figure9.png)

*Abbildung 7: Die Metrikdefinition für die Besuchs- und Attributionskorrigierte Modellkonversionsrate. (Beachten Sie, dass diese Metrik von Ihrer Zielmetrik und Aktivität abhängt. Mit anderen Worten: Diese Metrikdefinition kann nicht über Aktivitäten hinweg wiederverwendet werden.)*

>[!IMPORTANT]
>
>Die Metrik [!UICONTROL Konversionsrate] im A4T-Bedienfeld ist nicht mit dem Konversionsereignis oder der Normalisierungsmetrik in der Tabelle verknüpft. Wenn Sie die in diesem Tutorial vorgeschlagenen Änderungen vornehmen, passt sich die [!UICONTROL Konversionsrate] nicht automatisch an die Änderungen an. Wenn Sie also die Änderung an der Konversionsereignisattribution oder der Normalisierungsmetrik (oder an beiden) vornehmen, müssen Sie als letzten Schritt daran denken, auch die [!UICONTROL Konversionsrate] zu ändern, wie oben gezeigt.

## Zusammenfassung: Endgültiges [!DNL Analysis Workspace]-Bedienfeld für [!UICONTROL Berichte mit automatischem Targeting]

Die folgende Abbildung zeigt eine vollständige Ansicht des empfohlenen Berichts für [!UICONTROL automatische Targeting]-A4T-Aktivitäten, indem alle oben genannten Schritte zu einem einzigen Bedienfeld kombiniert werden. Dieser Bericht ist derselbe, der von den [!DNL Target] ML-Modellen zur Optimierung Ihrer Zielmetrik verwendet wird. Der Bericht enthält alle Nuancen und Empfehlungen, die in diesem Tutorial besprochen wurden. Dieser Bericht ist auch den Zählmethoden am nächsten, die in herkömmlichen [!DNL Target]-gesteuerten [!UICONTROL automatischen Targeting]-Aktivitäten verwendet werden.

Klicken, um Bild zu erweitern.

![Abschließender A4T-Bericht im [!DNL Analysis Workspace]](assets/Figure10.png "A4T-Bericht in Analysis Workspace"){width="600" zoomable="yes"}

*Abbildung 10: Der endgültige Bericht zum automatischen Targeting von A4T [!UICONTROL 2 in [!DNL Adobe Analytics] [!DNL Workspace], der alle Anpassungen an Metrikdefinitionen kombiniert, die in den vorherigen Abschnitten dieses Tutorials beschrieben wurden.*]
