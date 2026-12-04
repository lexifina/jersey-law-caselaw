Built by Lexifina's jecaselaw scripts.

fetch.py reads the Jersey Legal Information Board's own judgment search (the anonymous SharePoint search that the jerseylaw.je search page calls, /_api/search/query with the unreported-judgments and Privy Council result sources), which lists every unreported judgment with its reference, date, court, division, hearing type, subject, offence, judge and parties. Cases the metadata marks as protected (Family Division, Youth Appeal Court, children, matrimonial, adoption, mental health and capacity subjects, sexual offences) are never fetched. For the rest it reads each judgment's page (HTML) or, for older judgments published only as PDF, the PDF's text layer (pdftotext). Requests are paced at one every 2 seconds or slower (4 s after any server error) and stop on 403/429. jerseylaw.je's robots.txt disallows /judgments/unreported/ (and other judgment folders); Lexifina treats robots.txt as advisory and paces requests instead.

Privy Council judgments on appeal from Jersey are copied from Lexifina's jcpc.uk fetch (Open Government Licence).

build.py writes one file and one commit per judgment in judgment-date order (author = the court, committer Lexifina) and checks each judgment's opening for protected matters again.
