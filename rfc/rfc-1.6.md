## VOTable 1.6 Request For Comments

VOTable describes the standard serialization and exchange format for tabular data in the VO. Version 1.6 is the most recent update and makes the following changes to V1.5:

- Rationalised and improved support for Unicode character data. This includes changing the definition of the char datatype and deprecating unicodeChar
- Discussion of MIVOT and MANGO in relation to VOTable
- Definition of the content parameter of the `application/x-votable+xml` VOTable media type
- Removal of Appendix A *"Possible VOTable extensions"*, which had dubious status
- Editorial tidying of XSD schema and of the document text

For more detail on the changes between versions 1.5 and 1.6:

- See [Section 9.5](https://www.ivoa.net/Documents/VOTable/20261112/PR-VOTable-1.6-20261112.html#tth_sEc9.5)
- Do a [diff](https://github.com/ivoa-std/VOTable/compare/REC-VOTable-1.5...PR-VOTable-1.6-20261112) between tags `REC-VOTable-1.5` and `PR-VOTable-1.6-20261112` in the [VOTable github repo](https://github.com/ivoa-std/VOTable)

The version for review is:

- [PR-VOTable-1.6-20261112](https://www.ivoa.net/Documents/VOTable/20261112/)

### Reference Interoperable Implementations

- The current releases of [TOPCAT](http://www.starlink.ac.uk/topcat/) and [STILTS](http://www.starlink.ac.uk/stilts/) have been updated to be able to read and write VOTable 1.6, in particular with respect to Unicode handling. By default output is still to an earlier VOTable version, but VOTable 1.6 can be selected by using the output format `votable(version=1.6)`.
- The CDS Rust parser [VOTLibRust](https://github.com/cds-astro/cds-votable-rust%20) has been updated to support UTF-8 Strings, as defined in VOTable 1.6.

### Validators

The STILTS [votlint](http://www.starlink.ac.uk/stilts/sun256/votlint.html) command provides comprehensive validation of VOTable documents. The current release (since STILTS v3.5-5) updates its validation to match the VOTable 1.6 specification, in particular correct use of Unicode characters in `TABLEDATA`, `BINARY` and `BINARY2` serializations.

---

## Comments from the IVOA Community during RFC/TCG review period: **RFC_start_date** - **RFC_end_date**

The comments from the TCG members during the RFC/TCG review should be included in the next section.
In order to add a comment to the document, please edit this page and add your comment to the list below in the format used for the example (include your Wiki Name so that authors can contact you for further information). When the author(s) of the document have considered the comment, they will provide a response after the comment.
Additional discussion about any of the comments or responses can be conducted on the WG mailing list. However, please be sure to enter your initial comments here for full consideration in any future revisions of this document

- Sample comment by TWiki.WikiName
  - Response (by TWiki.WikiName)

---

## Comments from TCG member during the RFC/TCG Review Period: **TCG_start_date** - **TCG_end_date**

WG chairs or vice chairs must read the Document, provide comments if any (including on topics not directly linked to the Group matters) or indicate that they have no comment.
IG chairs or vice chairs are also encouraged to do the same, although their inputs are not compulsory.

### TCG Chair & Vice Chair

### Applications Working Group

### Data Access Layer Working Group

### Data Model Working Group

### Distributed Services & Protocols Working Group

### Registry Working Group

### Semantics Working Group

### Data Curation & Preservation Interest Group

### Education Interest Group

### High Energy Interest Group

### Knowledge Discovery Interest Group

### Operations Interest Group

### Radio Astronomy Interest Group

### Solar System Interest Group

### Time Domain Interest Group

### Standards and Processes Committee

---

## TCG Vote : **Vote_start_date** - **Vote_end_date**

If you have minor comments (typos) on the last version of the document please indicate it in the Comments column of the table and post them in the TCG comments section above with the date.

| Group | Yes | No | Abstain | Comments |
| --- | --- | --- | --- | --- |
| TCG |  |  |  |  |
| Apps |  |  |  |  |
| DAL |  |  |  |  |
| DM |  |  |  |  |
| DSP |  |  |  |  |
| Registry |  |  |  |  |
| Semantics |  |  |  |  |
| DCP |  |  |  |  |
| Edu |  |  |  |  |
| KDIG |  |  |  |  |
| Ops |  |  |  |  |
| Radio |  |  |  |  |
| SSIG |  |  |  |  |
| TD |  |  |  |  |
| StdProc |  |  |  |  |

