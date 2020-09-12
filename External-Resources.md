# External Resources

External resources are used by NADA for attaching and describing files for a study. The files include documentation, questionnaires, reports, microdata and any other files that are uploaded for a study for users to download.

All external resources can be downloaded without any restrictions and are available on the documentation tab on study info pages. However, for a resource of Microdata type, it depends on the data access type whether a user can download microdata or requires access permissions before downloading it.  

For example, if a study data access type is `Direct` or `Open data` then the microdata files are downloadable without requesting access. However, if the data access type is `Public use` or `Licensed data access` then the user is required to login and fill in a form to request access to download microdata files.


## Document types

For creating external resources, `dctype` is a required parameter and must include a value from this list.

- `doc/adm` - Document, Administrative [doc/adm]
- `doc/anl` - Document, Analytical [doc/anl]
- `doc/oth` - Document, Other [doc/oth]
- `doc/qst` - Document, Questionnaire [doc/qst]
- `doc/ref` - Document, Reference [doc/ref]
- `doc/rep` - Document, Report [doc/rep]
- `doc/tec`- Document, Technical [doc/tec]
- `aud` - Audio [aud]
- `dat` - Database [dat]
- `map` - Map [map]
- `dat/micro` - Microdata File [dat/micro]
- `pic` - Photo [pic]
- `prg` - Program [prg]
- `tbl` - Table [tbl]
- `vid` - Video [vid]
- `web` - Web Site [web]

### Usage

```
#only using the code
dctype='doc/adm'

or 

#label + code
dctype='Document, Administrative [doc/adm]'
```


## Document Formats

For the `dcformat` parameter, valid values are:
	
- `application/x-compressed` - Compressed, Generic
- `application/zip` - Compressed, ZIP
- `application/x-cspro` - Data, CSPro
- `application/dbase` - Data, dBase
- `application/msaccess` - Data, Microsoft Access
- `application/x-sas` - Data, SAS
- `application/x-spss` - Data, SPSS
- `application/x-stata` - Data, Stata
- `text` - Document, Generic
- `text/html` - Document, HTML
- `application/msexcel` - Document, Microsoft Excel
- `application/mspowerpoint` - Document, Microsoft PowerPoint
- `application/msword` - Document, Microsoft Word
- `application/pdf` - Document, PDF
- `application/postscript` - Document, Postscript
- `text/plain` - Document, Plain
- `text/wordperfect` - Document, WordPerfect
- `image/gif` - Image, GIF
- `image/jpeg` - Image, JPEG
- `image/jpg` - Image, JPG
- `image/png` - Image, PNG
- `image/tiff` - Image, TIFF


### Usage

```
dcformat='image/gif'
```