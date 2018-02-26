```javascript
{
    "@context": "http://schema.org/",
    "@type": "DataCatalog",
    "name": "SweFreq",
    "alternateName": [
        "The Swedish Frequency resource for genomics"
    ]
    "description": "The Swedish Frequency resource for genomics (SweFreq) is a website developed to make genomic datasets more findable and accessible in order to promote collaboration, new research and increase public benefit.",
    "url": "https://swefreq.nbis.se/",
    "provider": {
        "@type": "Organization",
        "name": "NBIS - National Bioinformatics Infrastructure Sweden",
        "logo": "http://nbis.se/assets/img/logos/nbislogo-green.svg"
        "url": "https://nbis.se/"
    },
    "datePublished": "2016-12-23",
    "dateModified": "YYYY-MM-DD", //datum för site ändring eller nytt dataset/datasetsversion
    "license": {
        "name": "GNU General Public License v3.0",
        "url": "https://www.gnu.org/licenses/gpl-3.0.en.html"
    }, 
// Vi har ingen SweFreq publikation så det här utgår (ja, jag vet att man inte kan kommentera i json...)
//    "publication": { // Det här är SweGen-publikationen, inte SweFreq
//      "@id": "https://www.nature.com/articles/ejhg2017130",
//      "@type": "PublicationEvent",
//      "name": "SweGen: a whole-genome data resource of genetic variability in a cross-section of the Swedish population",
//      "sameAs": [
//        "https://dx.doi.org/10.1038/ejhg.2017.130"
//      ]
//    }
}

```