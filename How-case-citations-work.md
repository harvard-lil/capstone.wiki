Typical citations looks like "100 F.2d 100", which refers to [Volume 100] [of the Federal Reporter, 2nd Series] [Page 100]. Generally all case citations follow the same format: [Vol Num] [Abbreviated name of book series] [Page Num], with [Page Num] referring to the page on which a case starts.

**The same citation can refer to more than one case**

Citations are often unique but not always. Sometimes there are multiple cases published on a page, such as very short cases with one sentence disposition (e.g. “Affirmed for reasons stated below"). Those cases would all have the same citation, and they could be differentiated only by name of the case  (“Jones v. Smith, 100 F.2d 100”, “Johnson v. Sanders, 100 F.2d 100", etc.).

We don't currently know whether two substantial cases ever share the same citation -- that might happen with older, shorter cases and smaller-print books?

**The same case can have more than one citation**

Multiple citations occur when the same case is published in multiple book series, or when a book series is renamed. Multiple cites for a case are referred to as "parallel" citations. This is very common for state cases, which often are published in an “official” state reporter with a state citation (like “Smith v. Jones,” 100 Mass. 100") and a regional compilation of cases (like “Smith v. Jones,” 300 N.E.2d 300).

Cases can have a few kinds of citations:

* Official (1 Mass. 1)
* Regional (1 N.E. 1)
* Nominative (1 Cranch 1)
* Other (1 F.Supp. 1) (1 FRD 1)

_Official_ cites are cites to the book that the court publishing the case considers its official reporter.

_Regional_ cites are cites to a book collecting cases from a region of the country, such as the North East reporter.

_Nominative_ cites are a historical oddity where older books used to be named for the person who worked as court reporter instead of for the state. At some point those books were renamed and could be referred to by their jurisdiction instead. For example [in Massachusetts](https://www.mass.gov/guides/early-mass-reports-citation-conversion), the book “83 Mass.” used to be known as “1 Allen”. Because nominative and official cites share the same page number, two parallel cites like "83 Mass. 123" and "1 Allen 123" will typically be combined in case text as "83 Mass. (1 Allen) 123".

_Other_: Some reporters aren't well categorized yet. F.Supp. is a selective collection of federal district court cases, which may not be considered official? FRD is a subject-matter collection of cases involving the Federal Rules of Civil or Criminal Procedure. TODO: These may want additional categories.

**Representation in CAP**

CAP occasionally knows the regional cite for a case. [E.g.](https://capapi.org/api/v1/cases/8556004/). More often we have only the official cite and not the regional cite.

We report only two categories, "official" and "parallel". [E.g.](https://capapi.org/api/v1/cases/8556004/):

```
    "citations": [
        {
            "type": "parallel",
            "cite": "326 P.2d 1105",
            "normalized_cite": "326-p2d-1105"
        },
        {
            "type": "official",
            "cite": "74 Nev. 219",
            "normalized_cite": "74-nev-219"
        }
    ],
```

Neither of these is perfect yet -- "official" collapses official and nominative with an inconsistent format (though we have plans to separate those out), while "parallel" collapses regional and misc. We also don't capture the nuance that some regional cites _are_ the official cites -- when that occurs, we report the regional cite as "official".

**Digital-first cites**

When courts move to digital-only publishing, volume-series-page doesn't make sense as a format anymore. Instead they use something like “2018 Ill. 10” — [year of case] [public domain citation abbreviation] [sequential id].

We don't currently have digital-only cases in CAP.