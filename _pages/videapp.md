---
layout: default
title: VideApp
permalink: /videapp/
---

<h1>{{ page.title }}</h1>

<div class="videapp-disclaimer" role="note">
  <strong>Hinweis:</strong> Die VideApp befindet sich noch in Entwicklung. Dies betrifft die Funktionalität wie auch bestimmte Inhalte. (Beispielsweise werden die angebotenen Transkriptionen teilweise aus älteren Datenstrukturen automatisiert in die aktuelle Datenstruktur konvertiert. Das Projektteam arbeitet zurzeit an der Überprüfung dieser Inhalte.) Funktionsumfang, Darstellung und Daten können sich daher jederzeit ändern, und einzelne Funktionen sind möglicherweise noch unvollständig oder fehlerhaft. Über Hinweise per <a href="mailto:info@beethovens-werkstatt.de">Email</a> freuen wir uns dennoch.
</div>

<p>Die VideApp macht Beethovens Schreibprozesse in den Quellen nachvollziehbar. Die aktuelle VideApp-Version besteht aus zwei miteinander verbundenen Werkzeugen zur Visualisierung und Auswertung der in Modul 4 erarbeiteten Forschungsdaten. Gegenstand der aktuellen VideApp ist somit das im <a href="{{ '/module/#modul-4' | relative_url }}">4. Projektmodul</a> bearbeitete <strong>Notirungsbuch K</strong>. Dabei handelt es sich um ein im Frühjahr 1823 genutztes Skizzenbuch Beethovens, in dem hauptsächlich Skizzen zu den Diabelli-Variationen op. 120 sowie zur 9. Sinfonie op. 125 enthalten sind. Der primäre Zugang zum digital rekonstruierten und in seiner Struktur (Seitenfolge; Schreibzonen) erschlossenen Notirungsbuch K erfolgt über das Werkzeug “Digitales Faksimile”. Die skizzeneditorische Behandlung jeder einzelnen Schreibzone von ihren skripturalen Details bis hin zur textlichen Deutung wird durch das zweite Werkzeug, “Transkriptionen”, erschlossen.</p>

<div class="videapp-entry">
  <div class="videapp-entry-item">
    <h3><a href="{{ '/facs/' | relative_url }}">Digitales Faksimile</a></h3>
    <p>Mit diesem VideApp-Werkzeug können Sie das Notirungsbuch K als <strong>Dokument</strong> betrachten und über Filtermöglichkeiten die verschiedenen Schreibzonen erkunden. Dies ist der primäre Zugang.</p>
  </div>
  <div class="videapp-entry-item">
    <h3><a href="{{ '/transcription/NK/wz29.5/' | relative_url }}">Transkriptionen</a></h3>
    <p>Mit diesem VideApp-Werkzeug lassen sich einzelne <strong>Schreibzonen</strong> ("Skizzen") im Detail betrachten und über verschiedene, miteinander interaktiv verbundene Transkriptionen inhaltlich erschließen.</p>
  </div>
</div>

<p>Beide VideApp-Werkzeuge sind untereinander verbunden und erlauben jederzeit einen Perspektivwechsel. Weitere Werkzeuge, die weitere Perspektiven auf den Forschungsdatenbestand zum Notirungsbuch K, aber auch aus den vorangehenden Modulen erlauben, sind in Entwicklung.</p>

<h2>Ältere VideApps</h2>

<p>Die in den <a href="{{ '/module/' | relative_url }}">Modulen</a> 1, 2, 3 und 4 zunächst für bestimmte Fragestellungen separat entwickelten VideApp-Werkzeuge sind weiterhin verfügbar:</p>

<ul class="videapp-others">
{%- for modul in site.data.module_content -%}
  {%- for item in modul[1].editionen_software -%}
    {%- if item.title contains "VideApp-" -%}
  <li>
    <a href="{{ item.url }}" target="_blank" rel="noopener noreferrer">{{ item.title }}</a>{% if item.beschreibung %} – {{ item.beschreibung }}{% endif %}
  </li>
    {%- endif -%}
  {%- endfor -%}
{%- endfor -%}
</ul>

<p>Einen Überblick über sämtliche bisher erarbeiten Editionen und Werkzeuge erhalten Sie unter <a href="{{ '/module/' | relative_url }}">Module</a>.</p>
