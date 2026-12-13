# Baza wiedzy @burzawmozgu

Interaktywny podgląd bazy wiedzy z 558 postów Instagrama @burzawmozgu:
graf kategorii, lista postów z podglądem pierwszego slajdu karuzeli,
szczegóły posta z embedem, top 3 podobne z tej samej kategorii oraz
klikane plasterki kategorii otwierające listę całej grupy.

Strona: https://janarlukiewicz.github.io/burzawmozgu-baza-wiedzy/

Publikacja: GitHub Actions (`.github/workflows/pages.yml`) przy każdym
pushu na `main` składa stronę i wdraża ją na GitHub Pages. Miniatury
pierwszego slajdu są w repo jako archiwum base64 w `assets/`
(konektor GitHuba przyjmuje tylko pliki tekstowe) i są dekodowane
podczas builda do `thumbs/`.

Dane w `data/`:
- `rag-chunks.jsonl` — 558 chunków do RAG (tekst + metadane z URL posta)
- `graf-wiedzy.json` — węzły i krawędzie grafu wiedzy
- `burzawmozgu-baza-wiedzy.md` — jeden Markdown z wikilinkami i embedami
- `indeks-postow.csv` — płaski indeks

Treści są polskimi syntezami własnymi słowami, nie dosłownym tekstem
postów; oryginały są pod linkami i w embedach Instagrama.

Disclaimer: Wszystkie treści źródłowe prezentowane na tej stronie są własnością twórców kanału i marki Burza w mózgu (@burzawmozgu — Magdalena Owsiany i Tomek Kuźniar), którzy są ich autorami. Ta strona nie jest powiązana z marką Burza w mózgu ani przez nią autoryzowana. Służy wyłącznie statycznej analizie wiedzy publicznie udostępnianej na Instagramie, do celów edukacyjnych. Streszczenia są opracowaniem własnym, a prawa do oryginalnych treści należą do ich autorów — oryginały znajdziesz pod linkami do postów na Instagramie.
