# EMNLP Authors Atlas

**Open the atlas: https://atlas-science.github.io/EMNLP_atlas/**

A map of the people of **EMNLP, the Conference on Empirical Methods in Natural Language Processing**: one of the largest yearly
conferences on computers and human language, held since 1996. "Empirical" means that a program learns from many examples, and is then
tested on texts it has never seen. For example, a program reads film reviews marked "good" or "bad" and learns to
tell by itself whether a new review praises the film.

- Every circle is a person who took part in EMNLP.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's EMNLP papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

Every conference from 1996 to 2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers**: long and short papers, system demonstrations, the *Industry Track* (since 2022) and *Findings of EMNLP* (good papers
  that did not fit into the main programme, since 2020). The person card names the part.
- **Programmes**: sessions, session chairs, invited talks and panels, where a programme was found (see below), and tutorials (since 2014).
  They are shown with a label and counted apart from the papers.
- **Journal papers**: papers of the journals *TACL* and *Computational Linguistics* that were presented at the conference (since 2014).
- **Joint conferences**: 1999 and 2000 with the Workshop on Very Large Corpora (VLC), 2005 with HLT (Human Language Technology), 2007 and 2012
  with CoNLL (Computational Natural Language Learning), 2019 with IJCNLP. Nine times EMNLP was held next to ACL, at the same place.
- **Workshops**: 33 workshops that were held only together with EMNLP are atlases of their own, because they have
  their own organizers. The list is in [WORKSHOPS.md](WORKSHOPS.md). Their papers are not counted as EMNLP papers.
  Workshops that were also held with other conferences are in
  [NLP-Workshops_atlas](https://github.com/ATLAS-science/NLP-Workshops_atlas) and
  [ML-Workshops_atlas](https://github.com/ATLAS-science/ML-Workshops_atlas).

## Where the data come from

- [ACL Anthology](https://aclanthology.org/), the open library of papers on language and computers
  ([its data](https://github.com/acl-org/acl-anthology), read 2027-01-01): the papers, their authors and the books of the workshops.
- [dblp](https://dblp.org/db/conf/emnlp/), the computer science bibliography (dump of 2026-12-22, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles. All years were compared
  with it on 2027-01-01: no work is missing.
- The programmes: the first pages of the printed proceedings (1997-1999, 2005-2012, 2015, 2017, 2019), the pages of the conferences of 2000-2003, and the handbooks and
  [sites of the conferences](https://github.com/acl-org), kept by the society (2013, 2014, 2016, 2018, 2020-2026). Each file in `data/programme/` names its page.
- The first pages of the workshop books (since 2018): the speakers of their talks.

## What is missing

- The sessions of the papers of 1996-2000 and 2004 (the old programmes give no names of sessions), and of 2022 and 2025 (the pages found do
  not show them). Most papers of Findings have no session, because they were not presented in one.
- The speakers of the invited talks of 2006 and 2009, and the members of the panel of 2000.
- The names of the session chairs of every year except 2001, 2010-2014, 2016 and 2021.
- The organizers of the workshop IWSLT 2008, and the papers of some small workshops that printed none.
- Some author names fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/EMNLP_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page; `docs/parts/`: its data in small parts, loaded when you come closer or choose a person (`tools/atlas_parts.py`) |
| `data/programs/emnlp<year>.txt` | the papers and the programme of one conference, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/workshop-*.tsv`, `hosts.tsv` | the workshops and what was given there |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_dblp.py` | writes the programme files |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
