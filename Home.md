![pipeline](Images/pipeline.png)

Just a quick jot down of the data logistics of the ETCBC.

# BHSA
**Github pages: yes, wiki: no**

This is the flagship *data* repository of the [ETCBC](http://www.etcbc.nl).
It contains the machinery to export the internal ETCBC data to the outside world.
* [repo](https://github.com/ETCBC/bhsa)
  * **programs** *ipython notebooks*
    * data conversion tools
      * transform the data from MQL to TF
      * to add related data from the ETCBC (lexicon, ketiv-qere, paragraphs) to TF
      * add book names in multiple languages
      * add statistical features
      * version mapping generators
  * **tutorial** *ipython notebooks*
    * using text-fabric on the BHSA
    * using text-fabric for search, comparison with MQL
  * **source** *per version*
    * MQL source for the BHSA
    * related files from the ETCBC:
      * lexicon
      * ketiv-qere
      * paragraphs
  * **tf** *per version*
    * [Text-Fabric](https://github.com/annotation/text-fabric) data files,
      as result from converting the source data to Text-Fabric by the programs
  * **shebanq** *per version*
    * MQL file for SHEBANQ, converted from the Text-Fabric data: this powers the query engine on SHEBANQ
    * MYSQL file for SHEBANQ, converted from the Text-Fabric data: this powers the page display on SHEBANQ
  * **docs** Markdown sources for the documentation, see below.
* [pages](https://etcbc.github.io/bhsa/) (from the **docs** folder)
  * **features/hebrew** *per version*
    * `0_home.md`: provenance of the version and overview of the features
    * *feature*`.md`: documentation of *feature*, for all features
    
    **N.B.** Versions 4 and 4b have feature docs in a legacy format and structure.
    They share the same copy.  
  * **includes** Custom code to get a side bar with links to the individual features

# SHEBANQ
**Github pages: no, wiki: yes**

This is the flagship *tool* repository of the [ETCBC](http://www.etcbc.nl).
It powers the website [SHEBANQ](https://shebanq.ancient-data.org).
* [repo](https://github.com/ETCBC/shebanq)
  The structure is dictated by the web framework that we use: [web2py](https://github.com/web2py/web2py).
  Almost all narrative has been moved from the SHEBANQ website to the SHEBANQ wiki.
* [wiki](https://github.com/ETCBC/shebanq/wiki)
  Contains the *About* and *Help* for SHEBANQ, all in Markdown.

# Phono, Parallels, Valence
Research data repositories.
Here data is created/enriched and fed back to Text-Fabric data and/or SHEBANQ annotations.

This data is not fed back into the core database (yet), but in the meanwhile it is fully accessible for
SHEBANQ visitors and Text-Fabric users.
The exact availability of the new data is dependent on the specifics of each repo.

## Phono
**Github pages: no, wiki no**
Phonetic transcription of Hebrew, obtained by a combination of a rule based and corpus driven method.

* [repo](https://github.com/ETCBC/phono)
  * **programs** *ipython notebooks*
    * `phono.ipynb`
  * **tf** *per version* (excluding 3, 4, 4b)
    * [Text-Fabric](https://github.com/annotation/text-fabric) data files, result from running `phono.ipynb`:
      * `phono.tf` phonetic transcription
      * `phono_trailer.tf` interword material for the phonetic transcription
      * `otext@phono.tf` new text representation format, will be picked up by Text-Fabric when this data is loaded as a module.

## Parallels
**Github pages: no, wiki no**
Computing parallel passages by chunking and similarity computations.
Tested for many parameter choices.

* [repo](https://github.com/ETCBC/parallels)
  * **programs** *ipython notebooks*
    * `parallels.ipynb` computes everything
    * `kings_ii.ipynb` a case study by Martijn Naaijer.
  * **source**
    * `1QIsaa_an.txt`
  * **tf** *per version*
    * [Text-Fabric](https://github.com/annotation/text-fabric) data files, result from running `parallels.ipynb`:
      * `crossrefLCS.tf` parallels with the LCS method
      * `crossrefSET.tf` parallels with the SET method
      * `crossref.tf` parallels based on the average similarity of LCS and SET
  * **shebanq** *per version*
    * `crossrefNotes.csv` bulk-uploadable file with the contents of the `crossref` TF feature as manual annotation.

## Valence
**Github pages: no, wiki yes**
Computing verbal valence after enrichment with more semantical features.
Uses a rule-based systems, a.k.a. *flow charts*, by Janet Dyk.

* [repo](https://github.com/ETCBC/valence)
  * **programs** *ipython notebooks*
    * `enrich.ipynb` several new features are being derived from the existing data
    * `flowchart.ipynb` verbal valence computations
    * `sense.ipynb` a quick glance at the results of the flow chart application
  * **source** per version
    * blank and filled-in correction and enrichment sheets 
  * **tf** *per version*
    * [Text-Fabric](https://github.com/annotation/text-fabric) data files, result from running `enrich.ipynb` and `flowchart.ipynb`:
      * `sense.tf` sense assignments for Qal verbs according to the flow chart.
        See flow charts for individual verbs on the wiki.
      * *feature*`.tf` results of correction and enrichment
  * **shebanq** *per version*
    * `valenceNotes.csv` bulk-uploadable file with the contents of the `sense` TF feature as manual annotation.
      These notes are contextualized, they contain a bit more information than the bare `sense` feature.
* [wiki](https://github.com/ETCBC/valence/wiki)
  * Documentation on the data and the methods used.
  * Flow charts for selected individual verbs.

Given a `sense` label on a verb occurrence, these flow charts are a key to get a concrete
meaning for that verb in that context.
The generated annotations link to these flow charts.
For verbs that lack a flow chart here, the annotations point to a generic [legend](https://github.com/ETCBC/valence/wiki/Legend).

# Pipeline
**Github pages: no, wiki: yes**

The logistics between the two flagships.
Makes it possible to refresh the data in SHEBANQ regularly and after updates in 
either the BHSA data or the research data.

* [repo](https://github.com/ETCBC/pipeline)
  * **programs** *ipython notebooks* and *python programs*
    * `tfFromEtcbc.ipynb` Pipe 1: from BHSA data in the ETCBC and research data in GitHub to TF data in GitHub
    * `shebanqFromTf.ipynb` Pipe 2a: from Text-Fabric data in GitHub to MQL data for SHEBANQ
    * `passageFromTf.ipynb` Pipe 2b: from Text-Fabric data in GitHub to MYSQL data for SHEBANQ
* [wiki](https://github.com/ETCBC/valence/pipeline)
  * An overview of the logistics of ETCBC data.
