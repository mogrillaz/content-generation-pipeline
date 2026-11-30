# content-generation-pipeline

n8n-Workflow, der automatisch kurze Videos für Social Media erstellt und veröffentlicht.

## Ablauf

1. Ein Zeitplan startet den Workflow täglich um 10 und 18 Uhr.
2. Ein KI-Agent (Claude 3.5 Sonnet über OpenRouter) entwickelt ein Videokonzept mit Geschichte, Video-Prompt und Beschreibung. Ein Output-Parser bringt das Ergebnis in ein festes JSON-Format.
3. Die Idee wird in Google Sheets gespeichert, ein Inhalts-Hash verhindert doppelte Ideen.
4. Der Workflow schickt den Prompt an die Veo3-API, wartet auf die Verarbeitung und holt die fertige Video-URL ab.
5. Blotato lädt das Video hoch und veröffentlicht es auf TikTok und YouTube.
6. Status und Ergebnis werden in Google Sheets protokolliert.

## Technik

n8n, Claude über OpenRouter, Veo3 API, Blotato, Google Sheets

## Einrichtung

1. Die JSON-Datei in n8n über „Import from File“ laden.
2. Zugangsdaten für OpenRouter, Veo3 (Bearer Token), Blotato und Google Sheets neu verbinden. Im Export sind keine Zugangsdaten enthalten.
3. In den Google-Sheets-Knoten die eigene Tabelle auswählen.
