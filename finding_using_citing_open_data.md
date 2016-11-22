# Finding, citing and using open data

Why open data?
* Transparency
* Fostering collaboration
* New knowledge
* Increase efficiency
* Others?

Some good tips about why and how to make your data openly accessible: [Nine simple ways to make it easier to (re)use your data](http://ojs.library.queensu.ca/index.php/IEE/article/view/4608)

The FAIR principles ([The FAIR Guiding Principles for scientific data management and stewardship](http://www.nature.com/articles/sdata201618)):
* ALL research objects should be:
* Findable
* Accessible
* Interoperable
* Reusable

---

## Finding open data

* There is a dizzying amount of open data available on the internet - so much so that finding it can sometimes be challenging

* For example, have a look at the list of recommended data repositories from the journal Nature: http://www.nature.com/sdata/policies/repositories
	* On 19th of November 2016 there were almosta 90 different data repositories listed on the website!


* Many journals require relevant data related to be archived once a manuscript has been accepted. 
	* For example, all of the journals published by the British Ecological Society require data archiving. 
	* In addition e.g. PLOS journals, Royal Society journals *require* data archiving, whilst other journals such as Oikos *strongly recommend* archiving. 
	* Although some datasets have an embargo period, this is not really all that common.  

	-> This means that there is an ever-increasing amount of data being archived and made freely available.


* So, let's have a look at where we can find open data. 
	* Firstly, there are a number of data repositories that are recommended by journals, which means that you will generally find quite specific data (and sometimes code) related to the article in question. In ecological and evolutionary fields probably the best- known general repository is Dryad:
		* [Dryad](http://datadryad.org): "The Dryad Digital Repository is a curated resource that makes the data underlying scientific publications discoverable, freely reusable, and citable. Dryad provides a general-purpose home for a wide diversity of datatypes"
		* [FigShare](http://figshare.com): "figshare is a repository where users can make all of their research outputs available in a citable, shareable and discoverable manner"
		* [Zenodo](http://zenodo.org): "A repository service that enables researchers, scientists, projects, and institutions to share and showcase multidisciplinary research results (data and publications) that are not part of existing institutional or subject-based repositories"
		* These are in addition to the sequence data sources like [GenBank](http://www.ncbi.nlm.nih.gov/genbank/)

	* As previously stated, there are a dizzying array of available data sources. To help this, there are a number of directories of research data repositories that aim to help people identify and locate online data repositories:
		* [re3data.org](http://www.re3data.org): "re3data is a global registry of research data repositories from different academic disciplines for researchers, funding bodies, publishers, and scholarly institutions"
		* [Open Access Directory](http://oad.simmons.edu/oadwiki/Data_repositories): "A list of repositories and databases for open data"
		* [Force 11 Catalog](http://www.force11.org/catalog): "A dynamic inventory of web-based scholarly resources, a collection of alternative publication systems, databases, organizations and groups, software, services, standards, formats, and training tools"

* Cool, so there's a lot of scientific article- related data available, but what about if you want some more general data? For example, maps, weather data and species distribution data? There are a number of international, EU- level and national repositories:
	* [Datahub](https://datahub.io)
	* [The European Union Open Data Portal](https://data.europa.eu/euodp/en/data)
	* [The European Data Portal](https://www.europeandataportal.eu/)
	* [U.S. Government Open Data Portal](https://www.data.gov/)
	* [UK Government Open Data Portal](https://data.gov.uk/)
	* Climate data:
		* [WordClim](http://www.worldclim.org/)
		* [NOAA Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/)
	* Satellite data:
		* [Earth Explorer](http://earthexplorer.usgs.gov/)
		* [EU Satellite Data Download](http://www.copernicus.eu/main/data-access)
	* For Finnish datasets a good place to start is https://www.avoindata.fi
		* [Paituli](http://avaa.tdata.fi/web/paituli) (**Note!** this links to the open version, by logging in through HAKA you can access more datasets, see here: https://avaa.tdata.fi/web/paituli/metadata)
		* [Paikkatietoikkuna](http://www.paikkatietoikkuna.fi/web/en)
		* [Luomus](https://koivu.luomus.fi/english/about/opendata/index.htm)
		* [LUKE Forest Inventory Data](http://kartta.luke.fi/index-en.html)
		* [Finnish Meteorological Institute](https://en.ilmatieteenlaitos.fi/open-data)

* **A technical note:**
	* Sometimes when accessing open data you might come across data that is only really accessible through web APIs (Application Programming Interfaces)
	* APIs are widely used in computing but in this case they refer to programmatic interfaces that enable users to request subsets of data
	* The data is often delivered in XML or JSON format
		* These data formats are designed to be both human and machine readable
		* These files are usually hierarchical, and can contain multiple "fields" of data
	* For example, to access the Luomus plant atlas data: http://www.luomus.fi/kasviatlas/grid.php?key=668:338&year=2011&format=json
	* Another example, weather data from the Finnish Meteorological Institute: http://data.fmi.fi/fmi-apikey/xxxxxxx/wfs?request=getFeature&storedquery_id=fmi::observations::weather::daily::multipointcoverage&starttime=2005-06-30&endtime=2005-07-31&fmisid=101570
	
		`This might seem daunting but the format of the queries makes is relatively easy to write scripts to access large amounts of data!`

* How do you know if the data is any good? Some pointers:
	* Is there metadata?
	* Does the data have a permanent identifier?
	* Has a data repository been used?
	* Does the data have a license?
	* Is code available?
	* Is the data linked to the publication?
	
	[`Ten Simple Rules for the Care and Feeding of Scientific Data`](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003542)

---

## Citing open data

### Principles:

1. **Importance:** Data should be valued in the same way as other research products, such as publications.
2. **Credit and Attribution:** Data citations should enable the giving of credit and legal attribution to all contributors to the data.
3. **Evidence:** When stating a claim that is back up with data, the corresponding data should be cited.
4. **Unique Identification:** In order to facilitate data citing, data should include a unique, globally used identifier.
5. **Access:** Data citations should enable the access of the data, as well as relevant metadata, documentation, code etc.
6. **Persistence:** Unique identifiers should persist into the future.
7. **Specificity and Verifiability:** Data citations should enable the identification of, access to, and verification of the data.
8. **Interoperability and Flexibility:** Data citation methods should ne interoperable across communities/disciplines, but also flexible enough to accommodate different types of data.

[`Data Citation Synthesis Group: Joint Declaration of Data Citation Principles. Martone M. (ed.) San Diego CA: FORCE11; 2014`](https://www.force11.org/group/joint-declaration-data-citation-principles-final)

In principle, even major publishers like Elsevier support data citations: https://www.elsevier.com/about/open-science/research-data/data-citation

Citing data is straightforward. Each citation must include the basic elements that allow a unique dataset to be identified over time:
* Title
* Author
* Date
* Version
* Persistent identifier (such as the Digital Object Identifier, Uniform Resource Name URN, or Handle System)

### A real-life example

Happonen, K., Maanavilja, L., & Vetterli, A. (2016). LiDAR-derived forest structure data and predictions of the locations of old-growth forests for Central Finland. [Data set]. Zenodo. http://doi.org/10.5281/zenodo.163765

An open map of predicted biodiversity values in central Finland was created based fully on open data from Finnish government data resources. Open source technologies were used, open standards were implemented and all data and code was published openly.

<iframe src="https://gispo.carto.com/viz/8e93c79c-9123-11e6-8e73-0ecd1babdde5/embed_map" width="100%" height="520" frameborder="0" allowfullscreen="allowfullscreen"></iframe>
http://fi.okfn.org/projects/biodiversity-map/


Let's have a look at the citation: 
* The name etc. of the publication
* The name of the data archive
* A link to the data (http://doi.org/10.5281/zenodo.163765)
* Licensed under a CC 0 license (copy, modify, distribute even for commercial purposes, no permission needed)
* DOI identified has been provided: 10.5281/zenodo.163765 For example in Zotero you can import this as a citation
* Metadata is available in the Readme file
* Links to the data and part of the code available. However, not all the code is available there, part of it is on a github page: https://github.com/Koalha/bdm_hackathon

### Another example

Esther Duflo; Rohini Pande, 2006, "Dams, Poverty, Public Goods and Malaria Incidence in India", Murray Research Archive, V2, http://hdl.handle.net/1902.1/IOJHHXOOLZ UNF:5:obNHHq1gtV400a4T+Xrp9g== 

Let's have a look at the citation:
* The name etc. of the publication
* The name of the data archive
* The version of the data
* A link to the data (http://hdl.handle.net/1902.1/IOJHHXOOLZ)
* Licensed under a CC 0 license (copy, modify, distribute even for commercial purposes, no permission needed)
* No DOI, but a different permanent ID is provided (Universal Numerical Fingerprint (UNF))
	* UNF:5:obNHHq1gtV400a4T+Xrp9g==
	* This is a code that uniquely identifies and verifies the data (created through a cryptographic algorithm)
	* Data changes will change the UNF
	* Location or data format changes will NOT change the UNF
	* Compare this with a cryptographic hash that will change if the data format changes
* Good metadata available
* No code available
	
---
