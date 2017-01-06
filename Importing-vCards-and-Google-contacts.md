The main references for this  project are 

* [the vCard standard](https://en.wikipedia.org/wiki/VCard). See also XML and JSON formats, [RDF 2006's representations](https://www.w3.org/2006/vcard/ns#tel)...
* ...
* grefine-rdf-extension: a 2014's [site](http://refine.deri.ie/showcases) and [github.com/fadmaa's project](https://github.com/fadmaa/grefine-rdf-extension), today with some thing at an active (2017) project, the [OpenRefine](https://github.com/OpenRefine/OpenRefine)


## socKer vCard import

1. Export your contacts as a vCard file (`file.vcf`) with all your vCards (a file text with each contact in a  blocks of lines `BEGIN:VCARD.. one contact info ...  END:VCARD`)

2. Use the [npmjs.com/vcard-json](https://www.npmjs.com/package/vcard-json) package for convert it in a `file.json` (an array of objects where each object is a vCard in a ps).

 
## Outros recursos de importação
* ver http://ledeprogram.com/data-tools/
* ... usando [Pandas com OpenRefine](http://blogs.worldbank.org/opendata/unpivoting-data-excel-open-refine-and-python)... Lembrando que [OpenRefine não é para limpar ou normalizar](http://alexpetralia.com/posts/2015/12/14/the-problem-with-openrefine-clean-vs-messy-data), é só para reorganizar e dar semântica 
