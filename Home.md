# Gathering LRI results for RIV reporting

## Operator (LRI) Results

Only infrastructure, not research in our fields with no relation to the LRI itself. This means acceptable results are mainly:
1. about creation of datasets, software or services that end up published by the infrastructure
2. support of HSS scholars in using the infrastructure (tutorials, workshops, training …)
3. at least one of the authors has been payed in the years of creating the results or publishing them by LINDAT


## User results
Using the infrastructure (data, software, services) by anybody not being payed by the LRI. That *includes our colleagues, who have not been payed in the years of creating the results or publishing them by LINDAT.*

We gather the results directly in Zotero via it's Shared Library functionality. Each parther gathers their own user results and then adds them to the shared library LINDAT.

## Gathering the results
We use Zotero, a web-based bibliography management system that has a **groups** feature. There is the [LINDAT Group][1] that one person from each partner must join and submit results as defined above for the given year. Zotero [can import bibliography from other bibliography managers][2], so you can internally gather the results as you see fit, just be sure you can then export it to Zotero in one of the supported formats. It is not quite clear in the Zotero documentation, but for importing other bibliography formats you need the [desktop Zotero app][3]. Only there you can do [File → “Import…” and choose “A file”][4]. 

`user` vs. `operator` results shall be distinguished with these labels. Each partner shall also use their acronym as another label, e.g. `UFAL` for their operator results.

### How to represent required information:
- language: 3-letter ISO 639-2b code. When 2 are possible, the (B)-bibliographic variant, i.e. 'slo' for Slovak, not 'slk'.
- DOI (where relevant): do not use the full URL, i.e.: 
    - `10.31577/slovlit.2020.67.6.6` OK, 
    - ~`https://doi.org/10.31577/slovlit.2020.67.6.6`~ WRONG

#### For all additional information we use the field **Extra**. 
All the information required by RIV, which doesn't have specific fields in Zotero, is written into Extra. Each field is written on its own line in the format `key:value` as follows:
- If the publication is in WOS and/or Scopus (we want to report it as `Journal with Impact`):
    - `isbn: ISBN number`
    - `issn: ISSN number`
    - `eid: EID code from Scopus`
    - `wos: WOS code`

All of these are required, if they exist. 

_**WOS Code:**_ The 15-digit number identifying the publication (journal article, paper in proceedings) in the Web of Science (maintained by Clarivate Analytics at [webofknowledge.com](http://apps.webofknowledge.com/WOS_GeneralSearch_input.do?product=WOS&search_mode=GeneralSearch), accessible from university IP adresses only). The code must be filled in for all journal articles and conference papers that have it (required by the administrators of the RIV database). Note that there is a delay between issuing a work and its indexation by WoS, so you may not be able to find your paper there today but you may succeed half a year later. When searching the Web of Science for author names, note that their database uses initials (as opposed to full given names) and that all accents are stripped off. Thus, search for “hajicova e*”, not “Hajičová Eva” or the like. When the publication is found, open its full record, look for the section Document Information and specifically for the field Accession Number. Its value should be “WOS:” and 15 digits. Copy the digits here (without “WOS:”).

_**Scopus EID Code:**_ The code identifying the publication (journal article, paper in proceedings) in the Scopus database (http://www.scopus.com/, accessible from university IP adresses only). The code must be filled in for all journal articles and conference papers that have it (required by the administrators of the RIV database). Note that there is a delay between issuing a work and its indexation by Scopus, so you may not be able to find your paper there today but you may succeed half a year later. When the publication is found, inspect the URL of its full record. There is a parameter in the form “eid=2-s2.0-84942566906”. Copy the part after the equals-to sign and before the next ampersand or the end of the URL.

- If language ≠ English, then English Title and Abstract are required. 
    - `title_EN: English Title` 
    - `abstract_EN: English Abstract`
- Keywords: Each record must have ≥ 1 keyword. 
    - English only
    - `kw: keyword1, keyword two, keyword3`
- Research Area (Obor): must use UK classification, not RIV (TODO add link). We only use one, main area.
    - `field: Field Name`
   

### Import / Export
We transform Biblio-XML (UFAL internal results) and any other formats partners use for their publications into CSL JSON for import. After gathering the partners' results in Zotero this way and adding the user results directly to Zotero from web, we again use CSL JSON for the export from Zotero. Then this exported JSON shall is to the RIV-XML for the official submission of the results.

### Zotero Connector
A [Browser Plugin][3] can be very useful for gathering user results. When installed, it tries to parse web pages and see whether they are publication results. E.g. [ACL Anthology][5] or [CEEL][6] support this perfectly, which means that once you find the publication result here, it takes just one click to have a perfect bibliographic record for it in your library.


## Problems
- `@misc` type from the BibTex, which it seems that biblio produces for both data and software, is converted to the `Book` type in Zotero.
    - For now I have moved software to the `software` type and datasets to `Document`. More info on the [status of datasets in Zotero][7]:  It seems that full support for datasets should be in Zotero 5.1. More interesting information is [in this discussion][8]
- For now we export everything only as 'other' result type.

[1]: https://www.zotero.org/groups/LINDAT
[2]: https://www.zotero.org/support/kb/importing_standardized_formats
[3]: https://www.zotero.org/download/
[4]: https://www.zotero.org/support/moving_to_zotero
[5]: https://www.aclweb.org/anthology/
[6]: https://www.ceeol.com/
[7]: https://www.zotero.org/support/dev/translators/datasets
[8]: https://forums.zotero.org/discussion/63616/new-citation-type-research-data-dataset
[csljson]: https://github.com/citation-style-language/schema